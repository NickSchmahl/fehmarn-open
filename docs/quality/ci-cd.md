# CI/CD – Pipeline & Härtung

Die CI ist die **Build-Wahrheit**: Was hier grün ist, gilt. Deployment muss an
diese Wahrheit gekoppelt sein. Dieses Dokument beschreibt Ist-Zustand, Lücken und
Zielbild.

## Ist-Zustand

### `.github/workflows/ci.yml` — **eine Pipeline** (Push/PR/manuell auf `main`)
Zwei Test-Jobs parallel, danach die Deploy-Stufe (`needs`):
- **backend:** Java 25 → `./mvnw spotless:check` → `./mvnw verify` (Tests).
- **frontend:** Node 22 → `npm ci` → `format:check` (Prettier) → `lint` (ESLint)
  → `npm test` (headless) → `npm run build`.
- **deploy:** `needs: [backend, frontend]` → läuft **nur nach grünen Tests**. Baut
  (`mvnw clean package`, inkl. Frontend), SCP der JAR auf den Server,
  `systemctl restart fehmarnopen-<env>`, Healthcheck auf `/api/teilnehmer`.
  Auf einen Blick im Graphen sichtbar, woran der Deploy hängt. ✅ (L1, #52)
  - **Push auf `main`** → Deploy Test (Port 8081); **`workflow_dispatch`** →
    Deploy test/prod (prod = Port 8080), Tests laufen auch hier zuerst;
    **Pull Request** → nur Tests, Deploy-Stufe wird übersprungen.
  - `concurrency`-Group (Job-Ebene) verhindert parallele Deploys derselben
    Umgebung, ohne die Test-Jobs zu drosseln. ✅

## Lücken (Risiken)

| # | Lücke | Risiko |
|---|-------|--------|
| ~~L1~~ | ~~**Deploy hängt nicht an grüner CI.**~~ **Behoben (#52):** Deploy ist eine `needs`-Stufe in `ci.yml` und läuft nur nach grünen `backend`+`frontend`-Jobs. | — |
| L2 | **Frontend-CI ohne Lint/Prettier/Coverage-Gate.** | Formatabweichungen & Lint-Fehler kommen durch (aktuell gibt es gar kein ESLint). |
| L3 | **Doppelter Build.** CI baut, Deploy baut erneut. | Verschwendete Zeit; Deploy-Artefakt ≠ getestetes Artefakt. |
| L4 | **Keine statische Analyse / Architekturtests** im `verify` (noch nicht eingeführt). | Struktur-/Bug-Regressionen unentdeckt. |
| ~~L5~~ | ~~**Branch Protection unklar.**~~ **Behoben (#54):** Repository-Ruleset „Main Branch protection" aktiv — Required checks `backend`+`frontend`, Deletion + Non-fast-forward blockiert; Direktpush funktional getestet abgelehnt. | — |
| ~~L6~~ | ~~**Kein Dependency-/Security-Scan.**~~ **Behoben (#53):** Dependabot (Maven/npm/Actions, wöchentlich) + CodeQL (Java/TypeScript) eingerichtet. | — |
| L7 | **Deploy ohne echten Rauch-Test** über den Healthcheck hinaus. | Kaputte Kernflows (Anmeldung/Login) fallen erst im Betrieb auf. |

## Zielbild

### Deploy an CI koppeln (L1) — höchste Priorität
> ✅ **Umgesetzt in #52** als **eine Pipeline** (`ci.yml`) mit `needs`-Stufe.

Deploy erst starten, wenn die Tests grün sind. Es gab zwei Wege — gewählt wurde der
zweite, weil die Abhängigkeit so im Graphen sichtbar ist:

- **`workflow_run`-Trigger** (verworfen): getrennte `deploy.yml`, die auf den
  Abschluss von „CI" lauscht. Nachteil: Deploy läuft als separater Run, die
  Kopplung ist nicht auf einen Blick sichtbar und erscheint nicht in den PR-Checks.
- **Ein Workflow, `needs`-Stufe** (gewählt): Test-Jobs `backend`/`frontend` und
  Deploy-Job in **einer** `ci.yml`; `deploy` mit `needs: [backend, frontend]` und
  `if` (nur Push auf `main` bzw. manueller Start, nicht bei PRs). Ein Ergebnis pro
  Push, ein Graph — das Äquivalent zu GitLab-Stages `test → deploy`.

### Frontend-Gates ergänzen (L2)
CI-`frontend`-Job erweitern:
```yaml
- run: npm ci
- run: npm run format:check      # Prettier
- run: npm run lint              # ESLint (neu)
- run: npm test -- --coverage --watch=false --browsers=ChromeHeadless
- run: npm run build
```

### Ein Build, ein Artefakt (L3)
CI baut die JAR und lädt sie als **Artifact** hoch; Deploy **lädt genau dieses
Artefakt** herunter und deployt es. So wird exakt das getestete Binary ausgeliefert.

### Backend-Gates (L4)
Ergänzt sich automatisch: SpotBugs/PMD/JaCoCo/ArchUnit hängen an `verify` – der
CI-Job ändert sich nicht (führt weiter `./mvnw verify` aus), wird aber strenger.

### Branch Protection (L5, #54) — ✅ umgesetzt (via UI-Ruleset)
`main` ist über ein **Repository-Ruleset** „Main Branch protection" (enforcement=active)
geschützt:
- **Required status checks:** `backend`, `frontend` müssen grün sein.
- **Deletion** und **Non-fast-forward** (Force-Push) blockiert.
- Gilt auch für Admins/Agenten (Ruleset ohne Bypass-Liste).

**Funktional verifiziert:** Ein Direktpush auf `main` wird abgelehnt mit
`GH013: Repository rule violations found … 2 of 2 required status checks are expected`.
Damit ist der in [workflow.md](../workflow.md) beschriebene Ablauf technisch erzwungen.

> Hinweis: Das Ruleset erzwingt keine formale *PR-Review-Anzahl* (Solo-Betrieb), aber
> durch die Required-Checks ist ein naiver Direktpush ohne grüne CI praktisch
> ausgeschlossen — der übliche Weg ist Branch → PR → grüne CI → Merge.

Gesetzt wurde es **per UI** (Settings → Rules), weil das genutzte Token keinen
Administration-Scope hat (siehe unten). Der äquivalente API-Weg zur Dokumentation:

**Konkrete Settings** (Check-Kontexte heißen exakt `backend` und `frontend` — die
Test-Jobs aus `ci.yml`; ein falscher Name blockiert Merges dauerhaft):

```bash
gh api --method PUT repos/NickSchmahl/fehmarn-open/branches/main/protection --input - <<'JSON'
{
  "required_status_checks": { "strict": false, "contexts": ["backend", "frontend"] },
  "enforce_admins": true,
  "required_pull_request_reviews": { "required_approving_review_count": 0 },
  "restrictions": null
}
JSON
```

- `enforce_admins: true` → auch Admins müssen über PRs (kein Direktpush auf `main`).
- `required_approving_review_count: 0` → PR ist Pflicht, aber ohne fremdes Review
  (Solo-Betrieb; bei `1` könnte man den eigenen PR nicht mergen).
- `strict: false` → Branch muss nicht zwingend up-to-date sein (weniger Rebase-Reibung).

**Voraussetzung:** Das genutzte GitHub-Token braucht die Repo-Berechtigung
**Administration: Read and write** (das Standard-Token aus [setup-github.md](../setup-github.md)
hat sie nicht → `403 Resource not accessible`). Alternativ per UI:
**Settings → Branches → Add rule** für `main` mit denselben Optionen.

### Security-/Dependency-Scan (L6) — ✅ umgesetzt in #53
- **Dependabot** (`.github/dependabot.yml`) für Maven + npm + GitHub Actions:
  wöchentliche Update-PRs (minor/patch gruppiert).
- **CodeQL** (`.github/workflows/codeql.yml`, GitHub-nativ) für Java + TypeScript
  auf Push/PR gegen `main` + wöchentlicher Zeitplan → findet Sicherheitslücken
  statisch. `build-mode: none`, damit der Java-Extractor nicht an Java 25 hängt.

> **Wartung – Actions-Versionen aktuell halten.** GitHub deprecatet regelmäßig
> die Node-Laufzeit der Runner (Node 16 → 18 → 20 → 24). Actions, die eine alte
> Runtime targeten, erzeugen dann Deprecation-Warnings in den Checks, bis die
> Action auf eine neuere Major-Version gehoben wird. Beispiele bisher:
> `github/codeql-action/{init,analyze}` von `@v3` → `@v4` (fixt Node-20-Warning
> **und** die v3-Action-Deprecation in einem Schritt). Faustregel: Bei einer
> solchen Warning schlicht die **Major-Version der genannten Action anheben** –
> das behebt Runtime- und Action-Deprecation meist gemeinsam. Dependabot
> (`package-ecosystem: github-actions`) meldet neue Majors ebenfalls, aber die
> Node-Runtime-Warnings tauchen oft schon vorher in den PR-Checks auf.

## Dependabot-Merge-Policy

Dependabot öffnet nur Versions-Bumps – es kann **keine Migrationsschritte**
anwenden. Deshalb hängt die Behandlung von der Update-Art ab. Grundregel: Was die
CI grün lässt, darf gemergt werden; alles andere braucht Handarbeit.

| Update-Art | PR-Beispiel | Vorgehen |
|-----------|-------------|----------|
| **minor/patch (gruppiert)** | `backend-minor-und-patch`, `frontend-minor-und-patch` | Nach **grüner CI** direkt mergen. Kurz auf verhaltensnahe Bibliotheken schauen (z. B. jjwt = JWT/Login, sqlite-jdbc). |
| **Analyse-/Format-Werkzeuge** | `backend-analyse` (PMD, SpotBugs, Spotless), `frontend-lint-und-format` (ESLint, typescript-eslint, Prettier) | Grün → mergen. Rot heißt hier fast immer: **neue Regel bzw. neue Formatierung** in einer Minor-Version. Code anpassen oder die Regel bewusst konfigurieren (mit Begründung), siehe unten. |
| **Angular minor/patch** | `angular` | Grün → mergen. Rot → siehe „Rote Gruppen-PR" unten. |
| **Einzelner Major, unkritisch** | jsdom, ein Maven-Build-Plugin | Changelog überfliegen, **einzeln** mergen, CI beobachten. Spotless-Major kann Formatregeln ändern → ggf. `./mvnw spotless:apply` nötig. |
| **Framework-Major** | Angular, Spring Boot | **Nicht per Merge.** Dependabot ändert nur die Versionsnummer, nicht den Code. Lokal mit dem Upgrade-Werkzeug des Frameworks machen (siehe unten), dann als **eigener PR**. Die Dependabot-PR danach **schließen**, nicht mergen. |

Warum Framework-Majors von Hand? Sie bringen Breaking Changes, die **kompilieren,
aber zur Laufzeit brechen** (umbenannte Configs/Properties, geänderte Defaults,
angehobene Baseline). Ein grünes „es baut" reicht nicht – man braucht den
Migrationsguide + volle Testsuite.

### Angular-Major lokal durchführen (`ng update`)

Dependabot liefert den Angular-Major als **eine** PR (Gruppe `angular` in
`dependabot.yml`, umfasst `@angular/*`, `angular-eslint`, `jest-preset-angular`,
`typescript`). Diese PR ist nur das **Signal**, dass eine neue Major da ist –
das eigentliche Upgrade macht `ng update`, weil es alle Framework-Pakete
gemeinsam hebt, die Migrations-Skripte ausführt und die passende TypeScript-
Version selbst wählt. Ein Beispiel für den Sprung auf Angular 22:

```bash
git checkout main && git pull
git checkout -b chore/angular-22

cd frontend
npx ng update                      # zeigt an, was aktualisiert werden kann
npx ng update @angular/core@22 @angular/cli@22   # Framework + Migrationen
# Dritt-Pakete, die der Angular-Major folgen, separat nachziehen:
npm install -D angular-eslint@latest jest-preset-angular@latest

npm ci                             # sauberer Lockfile-Stand
npm run lint && npm test && npm run build   # muss grün sein
```

Danach committen, pushen, **eigenen PR** aufmachen. Erst wenn dieser grün ist und
gemergt wurde, die ursprüngliche Dependabot-`angular`-PR schließen.

- **Nie** die einzelnen `@angular/*`-Bumps einzeln mergen: alle `@angular/*`
  müssen auf derselben Major stehen (peer-dependencies), sonst bricht schon
  `npm ci`.
- **TypeScript** nicht unabhängig anheben – Angular akzeptiert nur einen
  bestimmten TS-Bereich; `ng update` setzt die passende Version.
- **Security-Updates** (Dependabot-Alert auf ein `@angular/*`-Paket) laufen
  über die eigene Gruppe `angular-security` (`applies-to: security-updates`),
  weil Dependabot-Gruppen sonst nur für Versions-Updates gelten. Tauchen
  trotzdem Einzel-PRs auf, die an `npm ci` (ERESOLVE) scheitern: nicht
  reparieren, sondern lokal alle `@angular/*` gemeinsam auf die gepatchte
  Minor heben (`npx ng update @angular/core@22.1 @angular/cli@22.1`) und als
  eigenen PR mergen – Dependabot schließt die Einzel-PRs dann selbst.

### Rote Gruppen-PR: reparieren statt liegen lassen

Dependabot repariert eine rote Gruppen-PR **nicht** selbst. Es ersetzt sie jede Woche
durch eine neue mit demselben Fehler, und alle Updates der Gruppe bleiben so lange
liegen (#338 → #341 → #343 → #345: vier Wochen, 19 Updates blockiert). Deshalb rote
Gruppen-PRs zeitnah direkt auf dem Dependabot-Branch reparieren. Die beiden
bisher aufgetretenen Ursachen:

- **Lockfile nicht synchron** (`npm ci` → „Missing: <paket>@<version> from lock file"):
  Dependabot hat verschachtelte Abhängigkeiten nicht nachgezogen (bei uns `chokidar`
  unter `@angular-devkit/*`/`@angular/cli` nach einem Angular-Minor). Reparatur:
  ```bash
  B=origin/dependabot/npm_and_yarn/frontend/<gruppe>
  git checkout -b fix "$B"
  git merge origin/main            # Konflikt in package.json von Hand lösen
  git show "$B":frontend/package-lock.json > frontend/package-lock.json
  cd frontend && npm install       # ergänzt fehlende Einträge + package.json-Updates von main
  npm update <paket> …             # nur Lockfile-Updates von main (transitive Pakete) nachziehen
  npm ci --dry-run                 # muss jetzt durchlaufen
  ```
  Das Lockfile **des Dependabot-Branches** als Basis nehmen, nicht das von `main`:
  Auf dem `main`-Lockfile scheitert `npm install` an den exakten Peer-Dependencies
  der `@angular/*`-Pakete (ERESOLVE). Danach `/quality-gate`, als neuer Commit auf
  den Dependabot-Branch pushen, CI abwarten, mergen.
- **Neue Lint-Regel / neue Formatierung** (z. B. typescript-eslint 8.75 mit
  `no-unsafe-class-instance-assignment`, Prettier 3.10): im Produktivcode beheben.
  Für Tests ist eine Abschaltung im `*.spec.ts`-Block von `eslint.config.js`
  vertretbar, wenn das Muster dort gewollt ist (z. B. Mocks per Objektliteral).

Nach dem Merge der reparierten PR die übrigen Dependabot-PRs prüfen: Alle
Lockfile-PRs konkurrieren um `package-lock.json` und sind danach meist veraltet.
Dependabot baut sie selbst neu auf.

### Spring-Boot-Major lokal durchführen

Analog, nur ohne Auto-Migrations-Tool: Version im Parent-POM anheben,
[Spring-Boot-Migrationsguide](https://github.com/spring-projects/spring-boot/wiki)
der Zielversion durcharbeiten, ggf. `spring-boot-properties-migrator` als
Test-Dependency einhängen (meldet geänderte Properties beim Start), dann
`./mvnw verify`. Als eigener PR, Dependabot-PR danach schließen.
(Minor-Bumps wie 4.0 → 4.1 laufen normal über die Backend-Gruppe.)

### Smoke-Test nach Deploy (L7)
Über den `/api/teilnehmer`-Healthcheck hinaus: minimaler Anmelde-/Login-Rauchtest
gegen die frisch deployte Test-Umgebung (später via Playwright, siehe
[teststrategie.md](teststrategie.md)).

## Reihenfolge der Umsetzung
1. **L1** (Deploy-Gate) + **L5** (Branch Protection) – sofort, risikoarm, größter Vertrauensgewinn.
2. **L2** (Frontend Prettier/Lint-Gate) zusammen mit ESLint-Einführung.
3. **L6** (Dependabot/CodeQL) – schnell, unabhängig.
4. **L3** (ein Artefakt), **L4** (Backend-Gates via verify), **L7** (Smoke-Test) danach.

Tickets: **GitHub #52** (Deploy-Gate), **#53** (Dependabot/CodeQL), **#54** (Branch Protection). Übersicht: [quality-roadmap.md](../tickets/quality-roadmap.md).
