# Team Task Overview

### Šablona pro nový úkol
* **[Issue #X] Název úkolu**
  * **Řešitelé:** Jméno (Autor)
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
* **Větve / PR:** `feature/api-response-time-profiling` (#9), `feature/api-load-testing` (#10)
* **Výstup / Ověření:** Všechny odezvy pod limitem 500 ms (max 17,38 ms), sepsána dokumentace.

---

### [Issue #6] OVP-T3-04 OpenAPI 3.x & Swagger UI
* **Řešitelé:** Martin239412, 239060mk
* **Větev / PR:** `feature/openapi-docs-export` (#11)
* **Výstup / Ověření:** Funkční Swagger UI na `/`, platné OpenAPI JSON schéma.

---

### [Issue #12] Codebase & Documentation English Localization
* **Řešitel:** Martin239412
* **Větev / PR:** `fix/translate-code-and-docs-to-english` (PR #13)
* **Výstup / Ověření:** Všech 46 testů úspěšně prošlo (`dotnet test`).

---

### [Issue #14] OVP-T3-05 CI/CD Pipeline Setup with GitHub Actions (.NET / C#)
* **Assignees:** Martin239412
* **Branch / PR:** `feature/ci-pipeline` (PR #TBD)
* **Deliverable / Verification:** Automated build and test pipeline running on pushes and pull requests across `main`, `feature/*`, and `fix/*` branches.

---

### [Issue #17] Code Formatting, File Encoding & CI Modernization
* **Řešitelé:** Novak07 (Autor)
* **Větev / PR:** `fix/code-formatting` (PR #17)
* **Výstup / Ověření:** Úspěšný běh CI pipeline, `dotnet format` bez chyb, sestavení Release a všech 72 testů prošlo.

---

### [Issue #20] OVP-T3-07 Add automated security scanning locally and in CI
* **Prerekvizity / Závislosti:** Žádné (lze začít ihned)
* **Řešitelé:** Martin239412
* **Větev / PR:** `feature/security-scanning`
* **Výstup / Ověření:** Zelený security scan krok v CI pipeline.

---

### [Issue #21] OVP-T3-08 Implement persistent JSON file storage for tasks
* **Prerekvizity / Závislosti:** Žádné (základ pro #22 a kontejnerizaci)
* **Řešitelé:** Martin239412
* **Větev / PR:** `feature/json-persistence`
* **Výstup / Ověření:** Úkoly přežijí restart aplikace; chybné a neexistující soubory jsou korektně ošetřeny a pokryty testy.

---

### [Issue #22] OVP-T3-09 Enable multi-instance support and shared storage on localhost
* **Prerekvizity / Závislosti:** Vyžaduje dokončení #21 (persistentní JSON úložiště)
* **Řešitelé:** Novak07
* **Větev / PR:** `feature/multi-instance-localhost`
* **Výstup / Ověření:** Souběžný běh alespoň dvou instancí bez konfliktů, bezpečný souběžný zápis/čtení a sepsaná dokumentace k lokálnímu spuštění.

---

### [Issue #23] OVP-T3-10 Add user identification to tasks and "My Tasks" filtering
* **Prerekvizity / Závislosti:** Nezávislé (doporučeno navázat po OVP-T3-08)
* **Řešitelé:** 239060mk
* **Větev / PR:** `feature/user-tasks-filtering`
* **Výstup / Ověření:** Možnost filtrovat úkoly podle `userId` a aktualizovaná dokumentace `OpenAPI.md`.

---

### [Issue #24] OVP-T3-11 Containerize application with Docker and Docker Compose
* **Prerekvizity / Závislosti:** Vyžaduje dokončení OVP-T3-08 a OVP-T3-09
* **Řešitelé:** 239060mk
* **Větev / PR:** `feature/docker-compose-setup`
* **Výstup / Ověření:** Funkční `docker-compose up` spouštějící více instancí se sdíleným svazkem.

---

### [Issue #31] OVP-T3-12 Align API documentation with implemented behavior
* **Řešitelé:** x
* **Větev / PR:** `fix/t3-12-api-docs` (PR #TBD)
* **Výstup / Ověření:** Sjednocení dokumentace a komentářů se skutečným chováním API bez zásahu do runtime logiky. V `docs/OpenAPI.md` zdokumentovány odpovědi 409 Conflict, parametr `version` u PUT, přesný formát `/api/info`, opraven popis perzistence (JSON vs. in-memory v LoadTest) a aktualizovány příklady DTO (`userId`, `version`). Odstraněna neplatná tvrzení o Dockerfile HEALTHCHECK a nahrazen fixní počet testů v README návodem na spuštění. Ověřeno pomocí `dotnet build`, `dotnet test` a `git diff --check`.

---

### [Issue #32] OVP-T3-13 Validate and handle invalid API requests consistently
* **Řešitelé:** x
* **Větev / PR:** `fix/t3-13-api-validation` (PR #TBD)
* **Výstup / Ověření:** Zavedení předvídatelného a konzistentního zpracování neplatných požadavků pomocí standardních RFC 9457 `ProblemDetails` / `ValidationProblemDetails`. Ošetřeny stavy: neznámá cesta (404), nepodporovaná HTTP metoda s hlavičkou `Allow` (405), nevalidní JSON / prázdné tělo / selhání validace DTO (400), nepodporovaný Content-Type (415), neexistující ID úkolu (404) a zastaralá verze (409 Conflict). Pokryto novými integračními testy ověřujícími návratové kódy a neměnnost dat/verzí při odmítnutí zápisu.

---

### [Issue #33] OVP-T3-14 Expose read-only ToDo queries through MCP
* **Řešitelé:** x
* **Větev / PR:** `feat/t3-14-mcp-tools` (PR #TBD)
* **Výstup / Ověření:** Implementace MCP (Model Context Protocol) endpointu na cestě `/mcp` přes oficiální .NET MCP SDK v konfiguraci `Development` při `Mcp:Enabled=true`. Vystaveny dva pouze pro čtení (read-only) nástroje: `list_todos` (s volitelnou filtrací podle `isCompleted` a `userId`) a `get_todo` (vyhledání podle ID s chybou `TODO_NOT_FOUND` při neexistenci). Obě funkce přistupují výhradně přes stávající `ITodoRepository` a nemění data ani verze. Sepsána dokumentace pro lokální spuštění a připojení klienta.

---

### [Issue #34] OVP-T3-15 Add MCP protocol integration tests
* **Řešitelé:** x
* **Větev / PR:** `test/t3-15-mcp-integration` (PR #TBD)
* **Výstup / Ověření:** Zavedení automatizovaných integračních testů ověřujících reálnou MCP komunikaci nad spuštěným API přes HTTP za použití oficiálního .NET MCP klientského SDK. Testy běží v izolovaném prostředí (`Development`, `Mcp:Enabled=true`) nad 100 deterministickými úkoly (rozdělenými mezi `user-a`, `user-b` a nepřiřazené, s poměrem dokončených a nedokončených). Ověřeno objevování nástrojů (`list_todos`, `get_todo`), filtrace podle `isCompleted` a `userId`, chybové stavy (`TODO_NOT_FOUND`, odmítnutí nevalidních argumentů bez úniku vnitřních detailů) a nedostupnost endpointu `/mcp` při vypnutí či mimo `Development` (očekáváno 404). Zaručen čistý úklid procesů a dočasných dat.

---

### [Issue #35] OVP-T3-16 Verify MCP tools with Inspector and an AI client
* **Řešitelé:** x
* **Větev / PR:** `docs/t3-16-mcp-verification` (PR #TBD)
* **Výstup / Ověření:** Manuální ověření funkčnosti MCP serveru pomocí nástroje MCP Inspector a kompatibilního AI klienta (podporujícího lokální MCP přes HTTP) nad testovací sadou 6 úkolů. Otestováno vyvolání nástrojů `list_todos` a `get_todo`, filtrace uživatelů, detail existujícího i neexistujícího úkolu a ověřena neměnnost dat při volání nástrojů. Zpracována dokumentace v `docs/MCP.md` obsahující přesnou konfiguraci bez tajných údajů, tabulku výsledků scénářů, důkazy volání nástrojů (sanitizované logy / screenshoty) a propojení z `README.md`.

---

