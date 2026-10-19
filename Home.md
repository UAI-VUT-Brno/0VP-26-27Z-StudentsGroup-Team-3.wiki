# Team Task Overview

### Šablona pro nový úkol
* **[Issue #X] Název úkolu**
  * **Řešitelé:** Jméno (Autor), Martin239412 (Reviewer)
  * **Větev / PR:** `typ/nazev-vetve` (PR #X)
  * **Rozdělení práce:**
    * Autor: popis implementace
    * Reviewer: kontrola kódu, schválení a merge
  * **Výstup / Ověření:** Stručný výsledek

---

### [Issue #1] OVP-T3-01 Add unit tests for backend
* **Řešitelé:** Novak07
* **Větev / PR:** `feature/unit-tests` (PR #4)
* **Rozdělení práce:**
  * Novak07: Implementace 20 xUnit testů pro repozitář, mapování entit a kontrolery.
  * Martin239412: Kontrola testovacích scénářů, schválení a merge do `main`.
* **Výstup / Ověření:** Všech 20 backend unit testů prošlo (`dotnet test`).

---

### [Issue #2] OVP-T3-02 Add persistent logging of the application activities
* **Řešitelé:** 239060mk
* **Větev / PR:** `feature/persistent-logging` (PR #3)
* **Rozdělení práce:**
  * 239060mk: Konfigurace knihovny Serilog, zápis strukturovaných logů do souborů s denní rotací v adresáři `logs/`.
  * Martin239412: Kontrola implementace a formátu logů, schválení a merge do `main`.
* **Výstup / Ověření:** Zápis běhu API do rotujících souborů na lokálním disku.

---

### [Issue #5] OVP-T3-03 API Performance & Load Testing
* **Řešitelé:** Martin239412, Novak07
* **Větve / PR:** `feature/api-response-time-profiling` (#9), `feature/api-load-testing` (#10)
* **Rozdělení práce:**
  * Martin239412: Měření odezvy kontroleru, HTTP integrační testy a výpočet percentilů (P50/P95).
  * Novak07: Zátěžové testy (10–100 požadavků) a přesun logování na lokální úložiště.
* **Výstup / Ověření:** Všechny odezvy pod limitem 500 ms (max 17,38 ms), sepsána dokumentace.

---

### [Issue #6] OVP-T3-04 OpenAPI 3.x & Swagger UI
* **Řešitelé:** Martin239412, 239060mk
* **Větev / PR:** `feature/openapi-docs-export` (#11)
* **Rozdělení práce:**
  * Martin239412: Dokumentace endpointů a návratových stavů (`docs/OpenAPI.md`).
  * 239060mk: Integrace balíčku Swashbuckle, konfigurace Swagger UI na kořenové adrese a typované modely ProblemDetails.
* **Výstup / Ověření:** Funkční Swagger UI na `/`, platné OpenAPI JSON schéma.

---

### [Issue #12] Codebase & Documentation English Localization
* **Řešitel:** Martin239412
* **Větev / PR:** `fix/translate-code-and-docs-to-english` (PR #13)
* **Rozdělení práce:**
  * Martin239412: Překlad XML komentářů, chybových hlášek ProblemDetails, logování Serilogu, `.http` souboru a `docs/OpenAPI.md`.
* **Výstup / Ověření:** Všech 46 testů úspěšně prošlo (`dotnet test`).

---

### [Issue #14] OVP-T3-05 CI/CD Pipeline Setup with GitHub Actions (.NET / C#)
* **Assignees:** Martin239412
* **Branch / PR:** `feature/ci-pipeline` (PR #TBD)
* **Work Breakdown:**
  * Martin239412: GitHub Actions CI workflow configuration (`.github/workflows/ci.yml`) targeting .NET 10, PR creation.
* **Deliverable / Verification:** Automated build and test pipeline running on pushes and pull requests across `main`, `feature/*`, and `fix/*` branches.

---

