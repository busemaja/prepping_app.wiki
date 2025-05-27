<!-- Här finns kravdetaljer: [Kravspecifikation](https://gitlab.lnu.se/1dv613/student/mj225er/project/-/wikis/Dokument/Kravspecifikation) -->

| Krav-ID| Namn                                                                                                                           |Prio | Status        |Beroenden |
|--------|--------------------------------------------------------------------------------------------------------------------------------|-----|---------------|---|
| FR-1   | Visa krisinformation                                                                                                           | Hög | ✅            | - |
| FR-1.1 | Användaren ska kunna se ett val av olika huvudkategorier (t.ex. Förbered dig, AKUT LÄGE).                                      | Hög | ✅            | - |
| FR-1.2 | Användaren ska kunna klicka på en huvudkategori och få upp en lista över olika kriskategorier (t.ex. elavbrott, översvämning). | Hög | ✅            | - |
| FR-1.3 | Användaren ska kunna klicka på en kategori och få upp detaljerad information.                                                  | Hög | ✅            | - |
| FR-1.4 | Informationen ska innehålla text, och vid behov, bilder eller länkar.                                                          | Hög | ✅            | - |
| NFR-1  | Enkel och tydlig navigation                                                                                                    | Hög | ✅            | - |
| NFR-4  | Tillgängligt språk och presentation                                                                                            | Hög | ✅            | - |
| NFR-6  | Stabilitet och tillförlitlighet i funktion                                                                                     | Hög | Pågående      | - |
| NFR-7  | Korrekt och aktuell information                                                                                                | Hög | ✅            | - |
| NFR-8  | Säker hantering av användaruppgifter                                                                                           | Hög | ✅            | - |
| FR-3   | Lagra checklistor i SQL-databas                                                                                                | Medel | ✅          | - |
| FR-3.1 | Checklistor ska innehålla på förhand inlagda poster relaterade till var och en av kriskategorierna på sidan.                   | Medel | ✅          | - |
| FR-3.2 | Databasen ska vara strukturerad så att alla användare har 1 checklista per kriskategori kopplade till sitt konto.              | Medel | ✅          | - |
| FR-4   | Inloggning för användare                                                                                                       | Medel | ✅          | - |
| FR-4.1 | Inloggning sker via användarnamn och lösenord.                                                                                 | Medel | ✅          | - |
| FR-4.2 | Systemet ska använda säkra metoder som hashning och saltning av lösenord, samt JWT.                                            | Medel | ✅          | - |
| FR-5   | Hantera checklistor                                                                                                            | Medel | ✅          | FR-3, FR-4 |
| FR-5.1 | Se en checklista per kriskategori.                                                                                             | Medel | ✅          |  |
| FR-5.2 | Bocka i och ur en checkmarkering per post i checklistorna.                                                                     | Medel | ✅          |  |
| NFR-2  | Visuellt tilltalande och lugnande design                                                                                       | Medel | ✅          | - |
| FR-2   | Visa källor för krisinformation                                                                                                | Låg | ✅            | FR-1 |
| FR-2.1 | Källor ska listas på en särskild sida.                                                                                         | Låg | ✅            |  |
| FR-2.2 | Varje källa ska innehålla namn och (om möjligt) länk till originalmaterialet.                                                  | Låg | ✅            |  |
| NFR-3  | Responsiv design                                                                                                               | Låg | Ej påbörjat   | - |
| NFR-5  | Offline-funktionalitet                                                                                                         | Låg | Ej påbörjat   | - |



<!-- ## Buggar

- **BUG-1:** Detta är ett exempel på hur man kan skriva ner detaljer om buggarna i product backlog. -->