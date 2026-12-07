# Team Task Overview

### Šablona pro nový úkol
* **[Issue #X] Název úkolu**
  * **Řešitelé:** GitHub jméno
  * **Větev / PR:** `typ/nazev-vetve` (PR #X)
  * **Výstup / Ověření:** Stručný výsledek

---

### [Issue #1] OVP-T3-01 Add unit tests for backend
* **Řešitelé:** Novak07
* **Větev / PR:** `feature/unit-tests` (PR #4)
* **Výstup / Ověření:** Všech 20 backend unit testů prošlo (`dotnet test`).

---

### [Issue #2] OVP-T3-02 Add persistent logging of the application activities
* **Řešitelé:** 239060mk
* **Větev / PR:** `feature/persistent-logging` (PR #3)
* **Výstup / Ověření:** Zápis běhu API do rotujících souborů na lokálním disku.

---

### [Issue #5] OVP-T3-03 API Performance & Load Testing
* **Řešitelé:** Martin239412, Novak07
* **Větve / PR:** `feature/api-response-time-profiling` (PR #9), `feature/api-load-testing` (PR #10)
* **Výstup / Ověření:** Všechny odezvy pod limitem 500 ms (max 17,38 ms), sepsána dokumentace.

---

### [Issue #6] OVP-T3-04 OpenAPI 3.x & Swagger UI
* **Řešitelé:** Martin239412, 239060mk
* **Větev / PR:** `feature/openapi-docs-export` (PR #11)
* **Výstup / Ověření:** Funkční Swagger UI na `/`, platné OpenAPI JSON schéma.

---

### [Issue #12] Codebase & Documentation English Localization
* **Řešitelé:** Martin239412
* **Větev / PR:** `fix/translate-code-and-docs-to-english` (PR #13)
* **Výstup / Ověření:** Kód, komentáře a dokumentace přeloženy do angličtiny; všech 46 testů prošlo (`dotnet test`).

---

### [Issue #14] OVP-T3-05 CI/CD Pipeline Setup with GitHub Actions (.NET / C#)
* **Řešitelé:** Martin239412
* **Větev / PR:** `feature/ci-pipeline` (PR #16)
* **Výstup / Ověření:** Automatický build a testy v GitHub Actions při push a pull requestech do `main`, `feature/*` a `fix/*`.

---

### [Issue #15] OVP-T3-06 Add weekly recurring task creation
* **Řešitelé:** Novak07
* **Větev / PR:** `feature/weekly-recurring-tasks` (PR #18)
* **Výstup / Ověření:** Vytváření týdně opakovaných úkolů přes API, pokryto testy a zdokumentováno.

---

### [Issue #17] Code Formatting, File Encoding & CI Modernization
* **Řešitelé:** Novak07
* **Větev / PR:** `fix/code-formatting` (PR #19)
* **Výstup / Ověření:** Sjednocené formátování a kódování souborů, GitHub Actions v5; `dotnet format` bez chyb a všech 72 testů prošlo.

---

### [Issue #20] OVP-T3-07 Add automated security scanning locally and in CI
* **Řešitelé:** Martin239412
* **Větev / PR:** `feature/security-scanning` (PR #25)
* **Výstup / Ověření:** Automatická kontrola zranitelností lokálně i v CI pipeline, zdokumentovaný postup.

---

### [Issue #21] OVP-T3-08 Implement persistent JSON file storage for tasks
* **Řešitelé:** Martin239412
* **Větev / PR:** `feature/json-persistence` (PR #26)
* **Výstup / Ověření:** Úkoly přežijí restart aplikace; chybné a neexistující soubory jsou ošetřeny a pokryty testy.

---

### [Issue #22] OVP-T3-09 Enable multi-instance support and shared storage on localhost
* **Řešitelé:** Novak07
* **Větev / PR:** `feature/multi-instance-storage` (PR #27)
* **Výstup / Ověření:** Souběžný běh více instancí nad sdíleným JSON úložištěm s optimistickou kontrolou souběhu, testy a dokumentací.

---

### [Issue #23] OVP-T3-10 Add user identification to tasks and "My Tasks" filtering
* **Řešitelé:** 239060mk
* **Větev / PR:** `feature/user-identification` (PR #30)
* **Výstup / Ověření:** Úkoly mají `userId` a `GET /api/todos` je lze filtrovat podle uživatele; aktualizovaná dokumentace.

---

### [Issue #24] OVP-T3-11 Containerize application with Docker and Docker Compose
* **Řešitelé:** 239060mk
* **Větev / PR:** `feature/docker-multi-instance` (PR #29)
* **Výstup / Ověření:** Funkční `docker compose up` spouštějící více instancí API se sdíleným svazkem.

---

### [Issue #31] OVP-T3-12 Align API documentation with implemented behavior
* **Řešitelé:** Martin239412
* **Větev / PR:** `fix/t3-12-api-docs` (PR #36)
* **Výstup / Ověření:** Dokumentace a komentáře sjednoceny se skutečným chováním API bez změny runtime logiky.

---

### [Issue #32] OVP-T3-13 Validate and handle invalid API requests consistently
* **Řešitelé:** Martin239412, Novak07
* **Větev / PR:** `fix/t3-13-api-validation` (PR #37)
* **Výstup / Ověření:** Jednotné chybové odpovědi `ProblemDetails` (400, 404, 405, 409, 415) pro neplatné požadavky, pokryto integračními testy.

---

### [Issue #33] OVP-T3-14 Expose read-only ToDo queries through MCP
* **Řešitelé:** Novak07
* **Větev / PR:** `feat/t3-14-mcp-tools` (PR #38)
* **Výstup / Ověření:** MCP endpoint `/mcp` (jen `Development` a `Mcp:Enabled=true`) s read-only nástroji `list_todos` a `get_todo`, zdokumentováno v `docs/MCP.md`.

---

### [Issue #34] OVP-T3-15 Add MCP protocol integration tests
* **Řešitelé:** 239060mk
* **Větev / PR:** `test/t3-15-mcp-integration` (PR #39)
* **Výstup / Ověření:** Automatické integrační testy MCP komunikace nad spuštěným API: objevení nástrojů, filtry, chybové stavy a nedostupnost `/mcp` mimo `Development`.

---

### [Issue #35] OVP-T3-16 Verify MCP tools with Inspector and an AI client
* **Řešitelé:** 239060mk
* **Větev / PR:** `docs/t3-16-mcp-verification` (PR #40)
* **Výstup / Ověření:** Ruční ověření MCP serveru v MCP Inspectoru a klientské aplikaci nad 6 testovacími úkoly; výsledky a důkazy v `docs/MCP.md`.

---

### [Issue #42] OVP-T3-17 Design the agentic pack and implement the /issue-to-pr orchestrator skill
* **Řešitelé:** Martin239412
* **Větev / PR:** `feat/t3-17-issue-to-pr-skill` (PR #49)
* **Výstup / Ověření:** Struktura agentního balíčku v `.claude/` a orchestrátor `/issue-to-pr`, který z čísla issue řídí celý běh až po pull request; podporuje `--dry-run`.

---

### [Issue #43] OVP-T3-18 Add architectural rules and repository grounding for agents
* **Řešitelé:** Martin239412
* **Větev / PR:** `docs/t3-18-agent-rules` (PR #50)
* **Výstup / Ověření:** Pravidla pro agenty – architektura, doména, styl kódu a git konvence – aby agenti znali strukturu repozitáře a své hranice.

---

### [Issue #44] OVP-T3-19 Implement the Planner and C# Implementation agents with their prompts
* **Řešitelé:** Martin239412, 239060mk
* **Větev / PR:** `feat/t3-19-planner-implementer` (PR #51)
* **Výstup / Ověření:** Agent plánovač (jen čte a píše plán) a C# programátor (mění `src/` a `tests/`, nespouští testy) včetně podrobných promptů.

---

### [Issue #45] OVP-T3-20 Implement the QA agent with a self-healing build and test loop
* **Řešitelé:** Martin239412, 239060mk
* **Větev / PR:** `feat/t3-20-qa-agent` (PR #52)
* **Výstup / Ověření:** QA agent sestaví a otestuje řešení a při chybě sám diagnostikuje a opraví příčinu (max. 4 běhy); testy nesmí oslabit.

---

### [Issue #46] OVP-T3-21 Implement the Release & PR agent
* **Řešitelé:** 239060mk, Martin239412
* **Větev / PR:** `feat/t3-21-release-agent` (PR #53)
* **Výstup / Ověření:** Release agent připraví větev, aktualizuje dokumentaci, nahraje jen ohlášené soubory a otevře pull request.

---

### [Issue #47] OVP-T3-22 Run the benchmark: autonomous skill vs. GitHub Copilot in VS Code
* **Řešitelé:** Martin239412
* **Větev / PR:** `docs/t3-22-benchmark` (PR #60)
* **Výstup / Ověření:** Benchmark na úlohách B1 a B2 (benchmark PR #56–#59, nemergované): podobný čas, agent bez zásahů a s více testy (29 vs. 3, 20 vs. 6); data a záznamy v `docs/benchmark/`.

---

### [Issue #48] OVP-T3-23 Write the technical and benchmark report
* **Řešitelé:** Martin239412
* **Větev / PR:** `docs/t3-23-report` (PR #61)
* **Výstup / Ověření:** Technická zpráva `docs/issue-to-pr.md` – návrh workflow, výsledky benchmarku, omezení a závěry.

---

### [PR #62] Final review cleanup
* **Řešitelé:** Martin239412
* **Větev / PR:** `chore/final-review-cleanup` (PR #62)
* **Výstup / Ověření:** Zbylé české komentáře a testovací data přeloženy do angličtiny; všechny testy prošly.

---

### [Issue #?] OVP-T3-24 Add SOUL.md with identity, conventions and review boundaries for project agents
* **Řešitelé:** Martin239412
* **Větev / PR:** `docs/t3-24-soul` (PR #70)
* **Výstup / Ověření:** `SOUL.md` v kořeni repozitáře – jeden soubor pravidel pro lidi i agenty (architektura, doména, styl kódu, testy, git, hranice agentů).

---

### [Issue #?] OVP-T3-25 Implement the C# reviewer agent for pull requests
* **Řešitelé:** Martin239412
* **Větev / PR:** `feat/t3-25-csharp-reviewer` (PR #74)
* **Výstup / Ověření:** Agent `csharp-reviewer` a příkaz `/review-pr`: kontrola PR podle `SOUL.md`, vlastní build a testy, jeden komentář s nálezy; nikdy neschvaluje ani nemerguje.

---

### [Issue #?] OVP-T3-26 Connect the C# reviewer to the /issue-to-pr workflow
* **Řešitelé:** Martin239412
* **Větev / PR:** `feat/t3-26-review-stage` (PR #75)
* **Výstup / Ověření:** C# reviewer jako poslední fáze `/issue-to-pr` – každý vytvořený PR dostane automatické review v nové složce běhu.

---

### [Issue #?] OVP-T3-27 Complete OpenAPI documentation and automated contract validation
* **Řešitelé:** Novak07
* **Větev / PR:** `feat/t3-27-openapi` (PR #71)
* **Výstup / Ověření:** Kompletní popis endpointů a DTO v OpenAPI, uložená specifikace `docs/openapi.json` a kontraktní test, který hlídá shodu s běžící aplikací.

---

### [Issue #?] OVP-T3-28 Complete MCP server and client documentation
* **Řešitelé:** Novak07
* **Větev / PR:** `docs/t3-28-mcp` (PR #76)
* **Výstup / Ověření:** Dokumentace MCP serveru a připojení klienta sjednocena v `docs/mcp.md`, aktualizované odkazy.

---

### [Issue #?] OVP-T3-29 Add an architecture overview and verify project documentation
* **Řešitelé:** Novak07
* **Větev / PR:** `docs/t3-29-architecture` (PR #79)
* **Výstup / Ověření:** Přehled architektury `docs/architecture.md` a ověřené instrukce pro spuštění a nasazení.

---

### [Issue #?] OVP-T3-30 Evaluate /issue-to-pr and the C# reviewer on demo issues
* **Řešitelé:** Martin239412
* **Větev / PR:** `docs/t3-30-demo-evaluation` (PR #84)
* **Výstup / Ověření:** Ukázkové běhy na issue #80 a #81 (demo PR #82, #83, nemergované): D1 za 9 min 40 s bez zásahu, D2 se správně zastavil u změny REST kontraktu; vyhodnocení a záznamy v `docs/issue-to-pr.md`.

---

### [Issue #?] OVP-T3-31 Review and adopt standard .NET interfaces and abstractions
* **Řešitelé:** Martin239412
* **Větev / PR:** `refactor/t3-31-dotnet-abstractions` (PR #85)
* **Výstup / Ověření:** Vlastní řešení nahrazena standardními prostředky .NET (`IComparer`, `Lock`, `Dictionary`); audit v `docs/dotnet-abstractions.md`.

---

### [Issue #?] OVP-T3-32 Comprehensive code audit and corrective refactoring
* **Řešitelé:** Martin239412
* **Větev / PR:** `fix/t3-32-code-audit` (PR #86)
* **Výstup / Ověření:** Audit kódu (18 nálezů, žádný kritický ani vysoký) v `docs/code-audit.md`, opravy menších nálezů; všech 172 testů prošlo.

---

### [Issue #87] OVP-T3-33 Application corrective hardening
* **Řešitelé:** Novak07
* **Větev / PR:** `fix/t3-33-application-hardening` (PR #88)
* **Výstup / Ověření:** Asynchronní JSON úložiště bez blokování, chyby jako `application/problem+json`, povinné `userId`, společná validace obou úložišť; 189 testů, ověření více procesů (7/7) a Dockeru.

---

### [Issue #89] OVP-T3-35 Remove the benchmark baseline branches
* **Řešitelé:** Martin239412
* **Větev / PR:** `docs/t3-35-remove-benchmark-branches` (PR #90)
* **Výstup / Ověření:** Smazány větve `benchmark/base-t3-10` a `benchmark/base-current`; dokumentace uvádí commity pro jejich obnovení.

---

### [Issue #91] OVP-T3-34 Harden agent workflow, CI and security
* **Řešitelé:** Novak07
* **Větev / PR:** `fix/t3-34-workflow-hardening` (PR #92)
* **Výstup / Ověření:** Workflow `/issue-to-pr` v 9 fázích s kontrolní bránou `scripts/workflow_gate.py`, kontrola proti kritériím z issue a nezávislé review před zveřejněním; rozšířené CI; 191 testů a 18 testů brány prošlo.

---

### [Issue #93] OVP-T3-36 Filter todos by priority in GET /api/todos
* **Řešitelé:** Martin239412 (ostrý běh agenta `/issue-to-pr`)
* **Větev / PR:** `feat/t3-36-filter-todos-priority` (PR #94, zavřen bez merge)
* **Výstup / Ověření:** Ověření nového 9fázového workflow: 22 min 58 s bez zásahu, QA napoprvé, 204/204 testů, všech 5 kritérií splněno, obě review bez blokujících nálezů.

---