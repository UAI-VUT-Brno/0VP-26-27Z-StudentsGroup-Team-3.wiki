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
