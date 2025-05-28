## Målbeskrivning

Målet med detta dokument är att skapa överblick över testningen i projektet och sedan dokumentera de enskilda testerna.

## Vad kommer testas och hur?

Systemet kommer primärt att testas genom manuella tester (minst ett test per krav), och eventuellt några automatiska tester längre fram i projektet. Jag kommer att använda mig av user stories och risklistan för att ta fram olika testfall. Postman är ett verktyg jag planerar använda, Jest är något jag vill prova på, och fler kan tillkomma.  
Levererad produkt kommer även att testas med hjälp av kurskamrater och familj/vänner, där de kommer att få följa på förhand uppsatta scenarion.  

**Testgrupper:**
| ID     | Namn                                    | Krav-ID     |
|--------|-----------------------------------------|-------------|
| TC-1   | Visa krisinformation                    | FR-1, FR-2  |
| TC-2   | Lagra checklistor i databas             | FR-3        |
| TC-3   | Användargränssnitt                      | FR-4        |
| TC-4   | Hantering av checklistor                | FR-5        |
| TC-5   | Navigation                              | NFR-1       |
| TC-6   | Responsiv design                        | NFR-3       |
| TC-7   | Offline-funktion                        | NFR-5       |
| TC-8   | Utseende och tillgänglighet             | NFR-2, NFR-4|
| TC-9   | Stabilitet i funktion                   | NFR-6       |
| TC-10  | Korrekt information                     | NFR-7       |
| TC-11  | Säker hantering av användaruppgifter    | NFR-8       |


Länk till [kravdetaljer](Kravspecifikation).  

## Manuell testning

<!-- ❌✅ -->
Matris för att visa resultat av de manuella testerna (uppdateras kontinuerligt):
| Testfall | Krav                    | Resultat | Kommentar |
| ---------|-------------------------|----------|-----------|
| TC-1.1.1 | FR-1.1, FR-1.2, FR-1.3  | ✅      |           |
| TC-1.1.2 | FR-1.1, FR-1.2, FR-1.3  | ✅      |           |
| TC-1.2   | FR-2.1, FR-2.2          | ✅      |           |
| TC-2.1   | FR-3                    | ✅      |           |
| TC-2.2   | FR-3.1                  | ✅      |           |
| TC-2.3   | FR-3.2                  | ✅      |           |
| TC-3.1   | FR-4                    | ✅      |           |
| TC-3.2   | FR-4.1                  | ✅      |           |
| TC-4     | FR-5.1, FR-5.2          | ✅      |           |
| TC-5.1.1 | NFR-1                   | ✅      |           |
| TC-5.1.2 | NFR-1                   | ✅      |           |
| TC-5.1.3 | NFR-1                   | ✅      |           |
| TC-5.1.4 | NFR-1                   | ✅      |           |
| TC-5.2   | NFR-1                   | ✅      |           |
| TC-6     | NFR-3                   |         |           |
| TC-7     | NFR-5                   |         |           |
| TC-8.1   | NFR-2                   | ✅      |           |
| TC-8.2   | NFR-4                   | ✅      |           |
| TC-9     | NFR-6                   | ✅      |           |
| TC-10    | NFR-7                   | ✅      |           |
| TC-11    | FR-4.2                  | ✅      |           |


## Automatisk testning

Matris för att visa resultat av de automatiska testerna (uppdateras kontinuerligt):

| Testfall | Resultat | Kommentar |
| ---------|----------|-----------|
| TC-3.2   |  ✅     |          |


## Testdetaljer

### TC-1 Visa krisinformation
#### TC-1.1 Visa förberedande och akut krisinformation
**Syfte:** Säkerställa att en besökare kan se krisinformation i kategorierna *Förbered dig* och *AKUT LÄGE*.  
**Förutsättningar:** Användaren befinner sig på Krisguidens startsida.

**1.1.1 Utförande:**
1. Klicka på *Förbered dig*, antingen via knapparna eller huvudmenyn  
2. Klicka på en av underkategorierna: *Brand, Storm, Strömavbrott,* eller *Översvämning*  

**1.1.2 Utförande:**
1. Klicka på *AKUT LÄGE*, antingen via knapparna eller huvudmenyn  
2. Klicka på en av underkategorierna: *Brand, Storm, Strömavbrott,* eller *Översvämning* 

**Förväntat resultat för 1.1.1 och 1.1.2:**
- Sidan visar information kopplat till respektive kategori
- Ingen inloggning krävs
- Ingen teknisk felmeddelande visas
- Layout och innehåll är begripliga

**Ytterligare förväntat resultat för 1.1.2:**
- Information om kontakt till 112 visas längst upp på sidan.

---

#### TC-1.2 Visa källor för krisinformation
**Syfte:** Kontrollera att Krisguiden redovisar sina källor.  
**Förutsättningar:** Användaren befinner sig på en av Krisguidens sidor.  

**Utförande:**
1. Klicka på *HÄR* i meningen "Källor till delar av sidans innehåll finner du HÄR." i sidfoten.  

**Förväntat resultat:**
- En sida med listor av källor visas.

---

### TC-2 Lagra checklistor i databas
#### TC-2.1: Verifiera att checklistornas tillstånd sparas i databasen
**Syfte:** Kontrollera att checklistorna sparas korrekt i databasen även om användaren loggat ut.  
**Förutsättningar:** Användaren har registrerat ett konto och loggat in, samt befinner sig på sin *Konto*-sida.  

**2.1.1 Utförande:**
1. Klicka på checkrutan som tillhör fältet *Brandvarnare* i checklistan *Brand*.  
2. Klicka på knappen *Spara* längst ner i checklistan *Brand*.  

**Förväntat resultat:**
- Sidan laddas om och checkrutan för *Brandvarnare* i checklistan *Brand* är fortfarande ibockad.  

**2.1.2 Utförande:**
1. Klicka på checkrutan som tillhör fältet *Brandvarnare* i checklistan *Brand*.  
2. Klicka på knappen *Spara* längst ner i checklistan *Brand*.  

**Förväntat resultat:**
- Sidan laddas om och checkrutan för *Brandvarnare* i checklistan *Brand* är nu tom.  

---

#### TC-2.2: Checklistorna innehåller ett flertal poster relaterade till respektive kriskategori
**Syfte:** Checklistorna ska innehålla på förhand inlagda poster relaterade till var och en av kriskategorierna på sidan.  
**Förutsättningar:** Användaren är inloggad och befinner sig på sin dashboard.  

**2.2 Utförande:**
1. Kontrollera att följande poster finns under checklistan *Brand*:  
  - Brandsläckare
  - Brandfilt
  - Brandvarnare
  - Första hjälpen kit

2. Kontrollera att följande poster finns under checklistan *Översvämning*:  
  - Vattentät förvaring för småelektronik
  - Dricksvatten
  - Gummistövlar och regnkläder
  - Sandsäckar eller vattenbarriärer om möjligt och nödvändigt

3. Kontrollera att följande poster finns under checklistan *Strömavbrott*:  
  - Ficklampa
  - Radio med batteri eller vev
  - Ljus och säkra behållare
  - Tändstickor eller tändare

4. Kontrollera att följande poster finns under checklistan *Storm*:  
  - Säkra lösa föremål utomhus
  - Vatten för dryck och hygien
  - Filtar eller varma kläder
  - Kunskap om hur du bryter strömmen hemma

**Förväntat resultat:**
- Alla poster finns med under respektive lista.  

---

#### TC-2.3: Alla användare har 1 checklista per kriskategori kopplade till sitt konto.
**Syfte:** Kontrollera att inloggade användare har 1 checklista per kriskategori på sin sida.  
**Förutsättningar:** Användaren har ett konto och har loggat in.  

**2.3 Utförande:**
1. Kontrollera att det på sidan visas 4 checklistor med namnen:  
  - *Brand*
  - *Översvämning*
  - *Strömavbrott*
  - *Storm*

**Förväntat resultat:**
- Checklistorna visas på sidan.  

---

### TC-3 Användargränssnitt
#### TC-3.1 Kontosida för användare
**Syfte:** Kontrollera att det finns ett registrerings- och inloggningsgränssnitt för användare.  
**Förutsättningar:** Användaren befinner sig på Krisguidens startsida.  

**Utförande:**
1. Klicka på länken *Konto* i huvudmenyn.  

**Förväntat resultat:**
- En sida med ett registreringsformulär och ett inloggningsformulär visas.  

---

#### TC-3.2 Registrering och inloggning (*Automatiskt test*)
**Syfte:**  Kontrollera att användare kan registrera sig och logga med giltiga uppgifter. Testar även inloggning med felaktigt lösenord.  
**Förutsättningar:** De automatiska testerna i *User.test.js* finns i mappen *Test* och *jest* är installerat i VSCode, och applikationen är inte igång.  

**Utförande:**
1. Öppna terminalen i VSCode *(ctrl + Ö)* och skriv in *npm test*.  
2. Klicka på *enter*.  

**Förväntat resultat:**
- Följande resultat visas i terminalen (*angivna tider kan variera*):  
>PASS src/test/User.test.js (5.598 s)  
>Användarflöde  
>√ Registrering med giltiga uppgifter (229 ms)  
>√ Inloggning med rätt uppgifter (181 ms)  
>√ Inloggning med fel lösenord (202 ms)  
>Test Suites: 1 passed, 1 total  
>Tests: 3 passed, 3 total  

---

### TC-4 Hantering av checklistor
**Syfte:** Kontrollera att inloggad användare kan bocka i och ur sina checklistor.  
**Förutsättningar:** Användaren har registrerat ett konto och loggat in, samt befinner sig på sin *Konto*-sida.  

**Utförande:**
1. Bocka i alla checkrutor i alla checklistor (*Brand, Översvämning, Strömavbrott, Storm*).  
2. Bocka ur alla checkrutor i alla checklistor (*Brand, Översvämning, Strömavbrott, Storm*).  

**Förväntat resultat:**
- Alla rutor går att både bocka i och ur utan problem.  

---

### TC-5 Navigering
#### TC-5.1 Navigera via huvudmeny
**Syfte:** Kontrollera att huvudmenylänkar fungerar korrekt.  
**Förutsättningar:** Användaren befinner sig på Krisguidens startsida.  

**5.1.1 Utförande:**  
  1. Klicka på länken *Förbered dig* i huvudmenyn.

**5.1.1 Förväntat resultat:**  
  - Rätt sida laddas (krisguiden/redo).
  - 4 olika kriskategorier visas (*Brand, Storm, Översvämning, Strömavbrott*).

**5.1.2 Utförande:**  
  1. Klicka på länken *AKUT LÄGE* i huvudmenyn.

**5.1.2 Förväntat resultat:**
  - Rätt sida laddas (krisguiden/akut).
  - 4 olika kriskategorier visas (*Brand, Storm, Översvämning, Strömavbrott*), samt information om kontakt till 112 SOS Alarm.

**5.1.3 Utförande:**
  1. Klicka på länken *Om sidan* i huvudmenyn.

**5.1.3 Förväntat resultat:**
  - Rätt sida laddas (krisguiden/om).
  - Information om sidan visas.

**5.1.4 Utförande:**
  1. Klicka på länken *Konto* i huvudmenyn.

**5.1.4 Förväntat resultat:**
  - Rätt sida laddas (krisguiden/konto).
  - En sida med ett inloggningsformulär visas.

---

#### TC-5.2: Navigera via logotyp
**Syfte:** Kontrollera att logotypen leder till startsidan.  
**Förutsättningar:** Användaren är på en av Krisguidens sidor, förutom startsidan.

**Utförande:**
  1. Klicka på webbplatsens logotyp "Krisguiden".

**Förväntat resultat:**
  - Startsidan laddas.
  - Innehållet på startsidan visas korrekt.

--- 

### TC-6 Responsiv design
**Syfte:** Kontrollera att designen fungerar på olika skärmstorlekar.  
**Förutsättningar:** Applikationen är tillgänglig i webbläsare.  

**Utförande:**
1. Öppna sidan på en dator, surfplatta och mobil.  
2. Navigera till startsidan och en krissida.

**Förväntat resultat:**
- Layouten anpassar sig korrekt utan horisontell scroll eller trasig visning.

---

### TC-7 Offline-funktion
**Syfte:** Kontrollera att viktig information är tillgänglig offline.  
**Förutsättningar:** Sidan är förladdad i webbläsaren.  

**Utförande:**
1. Ladda sidan "Strömavbrott" online.
2. Gå offline (stäng av Wi-Fi).
3. Försök gå till sidan igen.

**Förväntat resultat:**
- Innehållet visas trots att internet saknas.  

---

### TC-8 Utseende och tillgänglighet
#### TC-8.1: Visuellt tilltalande och lugnande design
**Syfte:** Få användarens subjektiva upplevelse av det visuella uttrycket.  
**Förutsättningar:** Användaren är på en krissida (t.ex. "Brand").  

**Utförande:**
1. Be användaren titta igenom sidan under 30 sek.  
2. Be personen betygsätta hur lugn eller stressad hen kände sig på en skala 1–5.  

**Förväntat resultat:**
- Användaren anger att sidan kändes lugn (t.ex. betyg ≥ 4).  

---

#### TC-8.2: Tillgängligt språk och presentation
**Syfte:** Verifiera begriplighet hos innehållet för bred målgrupp.  
**Förutsättningar:** Användare med olika bakgrund deltar i test.  

**Utförande:**
1. Låt användaren läsa informationen på sidan "Storm".
2. Be användaren sammanfatta vad hen just läst.

**Förväntat resultat:**
- Användaren kan återge innehållet korrekt och uppger att språket var lätt att förstå.

---

### TC-9 Stabilitet i funktion
**Syfte:** Verifiera att applikationen fungerar utan fel.  
**Förutsättningar:** Användaren har tillgång till hela applikationen.  

**Utförande:**
1. Navigera genom alla sidor.  
2. Logga in, bocka i checklistor, logga ut.  
3. Upprepa testet flera gånger.  

**Förväntat resultat:**
- Inga krascher, felmeddelanden eller onormalt lång laddningstid uppstår.  

---

### TC-10 Korrekt information
**Syfte:** Kontrollera att texten överensstämmer med officiella källor (t.ex. Krisinformation.se).  
**Förutsättningar:** Har tillgång till aktuell Krisinformation.se-information.  

**Utförande:**
1. Läs sidan *Förbered dig - Översvämning*.  
2. Jämför innehållet med motsvarande information på krisinformation.se.  

**Förväntat resultat:**
- Innehållet är korrekt och aktuellt jämfört med krisinformation.  

---

### TC-11 Säker hantering av användaruppgifter
**Syfte:** Kontrollera att lösenord lagras säkert och JWT används.  
**Förutsättningar:** Tillgång till serverkod och databas (testmiljö).  

**Utförande:**
1. Registrera en ny användare med lösenordet "Test12345678".  
2. Kontrollera databasen – lösenordet ska **INTE** lagras i klartext.  
3. Logga in och kontrollera i webbläsarens inspektörsläge att JWT lagras som cookie med namnet *access-token*. I Chrome finns dessa under *Application*-fliken.  

**Förväntat resultat:**
- Hash + salt används för lösenord; JWT-token genereras vid inloggning.  