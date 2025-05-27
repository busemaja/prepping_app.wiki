## Testrapport 3, Iteration 5

**Datum:** 2025-05-08  
**Appversion:** 0.3.0  
**Miljö:** Windows 11, Google Chrome Version 136.0.7103.49  
**Testdetaljer:** [Testspecifikation](https://gitlab.lnu.se/1dv613/student/mj225er/project/-/wikis/Testning/Testspecifikation)  
**Kravdetaljer:** [Kravspecifikation](https://gitlab.lnu.se/1dv613/student/mj225er/project/-/wikis/Dokument/Kravspecifikation)  

### Manuella testfall:

| Testfall                     | Krav                    | Resultat | Kommentar |
| -----------------------------|-------------------------|----------|-----------|
| TC-1.1.2 Visa info AKUT LÄGE | FR-1.1, FR-1.2, FR-1.3  | ✅      |           |
| TC-1.2 Visa källor           | FR-2.1, FR-2.2          | ✅      |           |
| TC-3.1 Inlogg.sida för admin | FR-4                    | ✅      |           |
| TC-5.1.2 Nav AKUT LÄGE       | NFR-1                   | ✅      |           |
| TC-5.1.3 Nav Om sidan        | NFR-1                   | ✅      |           |
| TC-5.1.4 Nav admin           | NFR-1                   | ✅      | Testar samma som TC-3.1, men i annat syfte |

<!-- 
**Automatiska testfall:**
| Testfall | Krav                     | Resultat | Kommentar |
|----------|--------------------------|:--------:|-----------|
| TC-X.X.X | [FR-X](LÄNK)- Kort beskr. |          |           |
| TC-X.X.X | [NFR-X](LÄNK)- Kort beskr.|          |           | -->

<!-- ❌ ✅ -->

### Kommentar

Alla tester gick bra. Sidan känns stabil och svarar snabbt.  
TC-3.1 testar om inloggningsformulär kommer upp, men inte om det fungerar.  
TC-3.1 och TC-5.1.4 testar samma funktion, men i olika syften (kontroll av existerande formulär vs kontroll av navigation till sidan).
