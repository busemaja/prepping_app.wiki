# Kravspecifikation – Krisguiden

## 1. Funktionella krav

- Användare ska kunna läsa tydlig och kategoriserad krisinformation via publika sidor.
- Informationen ska främst hämtas från myndigheter och andra trovärdiga källor.
- Källorna ska framgå tydligt.
- Användare ska kunna skapa konton och logga in.
- Inloggade användare ska kunna se och redigera personliga checklistor, kategoriserade efter kriser (brand, storm etc).
- Checklistor ska lagras i en SQL-databas och kopplas till respektive användare.

## 2. Icke-funktionella krav

- Applikationen ska vara lätt och tydlig i navigationen.
- Applikationen ska vara visuellt tilltalande, lugnande, inge trygghet och minska stress.
- Applikationen bör fungera och se bra ut på olika enheter och skärmstorlekar.
- Informationen ska vara lätt att förstå och ta till sig för personer med olika bakgrund och förutsättningar.
- Applikationen ska fungera utan internetuppkoppling genom cachelagring av kritiskt innehåll.
- Applikationen ska vara tillförlitlig och stabil.
- Informationen ska vara korrekt och aktuell.

## 3. Organisationskrav (non-functional organizational requirements)

- Applikationen ska byggas med JavaScript, Node.js, Express, EJS, MariaDB och Sequelize.
- CSS skrivs för hand utan ramverk.
- Applikationen ska kunna köras bakom Nginx och Docker.

### 3.1 Versionshantering

Git och GitHub används för versionshantering.
Jag följer ett enkelt Git-flow-inspirerat arbetssätt:
- `main` innehåller stabil kod
- `dev` används för löpande utveckling
- Features utvecklas i separata brancher och mergas till dev

### 3.2 Kodstandard

Kod skrivs enligt communitystandard för Node.js/Express och JavaScript (ESLint-baserad).

### 3.3 Koddokumentation

Kommentering sker i koden där logik kan vara svår att följa. Ingen extern API-dokumentation genereras då systemet inte exponerar externa API:er. Interna funktioner dokumenteras där det behövs. Säkerhetsrelaterad kod (exempelvis autentisering och validering) dokumenteras med extra kommentarer för ökad tydlighet.

## 4. Externa krav (non-functional external requirements)

### 4.1 Etiska krav

Syftet är att tillhandahålla viktig och riktig information om kriser. Inget innehåll ska orsaka panik, stress eller vilseleda användaren.
Applikationen innehåller inga personuppgifter i grundutförandet.
Om systemet utökas i framtiden (t.ex. med lagring av favoriter eller anteckningar), ska dessa sparas lokalt eller krypteras.

### 4.2 Lagar & Standarder

Ingen hantering av personuppgifter sker i nuläget.
Gällande användardata så kommer lösenord lagras hashat och säkert. Inloggning kommer hanteras med skydd mot vanliga attacker (t.ex. brute force, session hijacking).
Information om dataskydd och kontakt ska finnas tillgänglig på webbplatsen enligt GDPR om det blir aktuellt.  

Alla krav i detta dokument är formulerade så att de ska vara möjliga att verifiera genom manuell eller automatiserad testning.

## 5. Detaljerade kravspecifikationer
#### Funktionella krav:

### FR-1: Visa krisinformation
• **Typ:** Funktionellt krav  
• **Prioritet:** Hög  
• **Beroenden:** –    
• **Beskrivning:** Användaren ska kunna se information om olika typer av kriser, presenterad på ett strukturerat och lättförståeligt sätt via publika webbsidor.  

#### Delkrav:
**FR-1.1:** Användaren ska kunna se ett val av olika huvudkategorier (t.ex. Förbered dig, AKUT LÄGE).    
**FR-1.2:** Användaren ska kunna klicka på en huvudkategori och få upp en lista över olika kriskategorier (t.ex. elavbrott, översvämning).  
**FR-1.3:** Användaren ska kunna klicka på en kategori och få upp detaljerad information.  
**FR-1.4:** Informationen ska innehålla text, och vid behov, bilder eller länkar.  

--------------------------------
### FR-2: Visa källor för krisinformation
• **Typ:** Funktionellt krav  
• **Prioritet:** Låg  
• **Beroenden:** FR-1  
•	**Beskrivning:** Det ska tydligt framgå vilka källor som ligger till grund för sidans innehåll, med fokus på myndigheter och andra trovärdiga aktörer vad gäller krisinformationen.  

#### Delkrav:
**FR-2.1:** Källor ska listas på en särskild sida.  
**FR-2.2:** Varje källa ska innehålla namn och (om möjligt) länk till originalmaterialet.  

--------------------------------
### FR-3: Lagra checklistor i SQL-databas
• **Typ:** Funktionellt krav  
• **Prioritet:** Medel  
• **Beroenden:**  –  
•	**Beskrivning:** Alla personliga checklistor ska lagras i en SQL-databas och kunna hämtas via backend-API.  

#### Delkrav:
**FR-3.1:** Checklistor ska innehålla på förhand inlagda poster relaterade till var och en av kriskategorierna på sidan.  
**FR-3.2:** Databasen ska vara strukturerad så att alla användare har 1 checklista per kriskategori kopplade till sitt konto.  

--------------------------------
### FR-4: Inloggning för användare
• **Typ:** Funktionellt krav  
• **Prioritet:** Medel  
• **Beroenden:** –  
•	**Beskrivning:** Användare måste logga in för att få tillgång till sina individuella checklistor.  

#### Delkrav:
**FR-4.1:** Inloggning sker via användarnamn och lösenord.  
**FR-4.2:** Systemet ska använda säkra metoder som hashning och saltning av lösenord, samt JWT.  

--------------------------------
### FR-5: Hantera checklistor
• **Typ:** Funktionellt krav  
• **Prioritet:** Medel  
• **Beroenden:** FR-3, FR-4  
•	**Beskrivning:** En inloggad användare ska kunna se och delvis redigera sina checklistor (bocka i och ur poster).  

#### Delkrav:
**FR-5.1:** Se en checklista per kriskategori.  
**FR-5.2:** Bocka i och ur en checkmarkering per post i checklistorna.    

--------------------------------
#### Icke-funktionella krav:

### NFR-1: Enkel och tydlig navigation
•	**Typ:** Icke-funktionellt krav (Användbarhet – U)  
•	**Prioritet:** Hög  
•	**Beroenden:** –  
•	**Beskrivning:** Applikationen ska ha en intuitiv och enkel navigationsstruktur som gör det lätt för användare att hitta relevant information.  
•	**Testbarhet:** Kan verifieras genom användartester.  

--------------------------------
### NFR-2: Visuellt tilltalande och lugnande design
•	**Typ:** Icke-funktionellt krav (Användbarhet – U)  
•	**Prioritet:** Medel   
•	**Beroenden:** –  
•	**Beskrivning:** Applikationen ska ha ett lugnande och tryggt visuellt uttryck som minskar stress, särskilt vid krissituationer.    
•	**Testbarhet:** Kan verifieras genom användartester och feedback från målgruppen.  

--------------------------------
### NFR-3: Responsiv design
•	**Typ:** Icke-funktionellt krav (Portabilitet – P)  
•	**Prioritet:** Låg  
•	**Beroenden:** –  
•	**Beskrivning:** Applikationen ska fungera och se bra ut på olika enheter och skärmstorlekar (mobil, surfplatta, dator).  
•	**Testbarhet:** Kan verifieras genom visuell kontroll och testning på flera enheter.  

--------------------------------
### NFR-4: Tillgängligt språk och presentation
•	**Typ:** Icke-funktionellt krav (Användbarhet – U)  
•	**Prioritet:** Hög  
•	**Beroenden:** –  
•	**Beskrivning:** Informationen ska vara skriven på ett sätt som är lätt att förstå för personer med olika bakgrund, utbildning och förutsättningar.  
•	**Testbarhet:** Kan verifieras genom användartester med olika målgrupper.  

--------------------------------
### NFR-5: Offline-funktionalitet
•	**Typ:** Icke-funktionellt krav (Funktionalitet – F)  
•	**Prioritet:** Låg   
•	**Beroenden:** FR-1  
•	**Beskrivning:** Applikationen ska fungera utan internetuppkoppling genom cachelagring av kritiskt innehåll.  
•	**Testbarhet:** Kan verifieras genom att testa åtkomst till information i offline-läge.  

--------------------------------
### NFR-6: Stabilitet och tillförlitlighet i funktion
•	**Typ:** Icke-funktionellt krav (Tillförlitlighet – R)  
•	**Prioritet:** Hög  
•	**Beroenden:** FR-2, FR-3    
•	**Beskrivning:** Applikationen ska vara stabil och tillförlitlig i sin funktion. Den ska kunna användas utan krascher, oväntade fel eller prestandaproblem.  
•	**Testbarhet:** Kan verifieras genom testning med olika belastningar och manuella tester för att upptäcka fel.  

--------------------------------
### NFR-7: Korrekt och aktuell information
•	**Typ:** Icke-funktionellt krav (Tillförlitlighet – R)  
•	**Prioritet:** Hög  
•	**Beroenden:** FR-1, FR-2   
•	**Beskrivning:** Den information som presenteras i applikationen ska vara korrekt, uppdaterad och hämtad från verifierade, trovärdiga källor.  
•	**Testbarhet:** Kan verifieras genom manuell granskning och kontroll mot originalkällor.  

--------------------------------
### NFR-8: Säker hantering av användaruppgifter
• **Typ:** Icke-funktionellt krav (Tillförlitlighet – R)  
• **Prioritet:** Hög  
•	**Beroenden:** FR-4  
• **Beskrivning:** Användares lösenord ska lagras säkert (hash + salt) och systemet ska använda JWT för sessionshantering.  
• **Testbarhet:** Kan verifieras genom kodgranskning och penetrationstester.  


<!-- ## 6. Testfall

Här finns en länk till projektets [Testspecifikation](https://gitlab.lnu.se/1dv613/student/mj225er/project/-/wikis/Testning/Testspecifikation). -->