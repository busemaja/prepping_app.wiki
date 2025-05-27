<!-- >Risklistan har till syfte att säkerställa ett lyckat projekt genom att synliggöra och lyfta fram risker i projektet samt arbeta fram en plan för hur dessa skall hanteras. Risker är således en viktig input till iterationsplaneringen.
>
>Risklistan bör innehålla:
>
>* Topplista med risker i prioritetsordning
>* Riskspecifikationer
>   * Risknamn
>   * Beskrivning
>   * Sannolikhet (1-5), Konsekvens (1-5), Prioritet: Sannolikhet 
>   * Konsekvens
>   * Bevakningsstrategi, hur kan vi bevaka denna risk, vem är ansvarig?
>   * Konsekvensstrategi, Kan vi på något sätt minska konsekvensen av risken?
>   * Sannolikhetsstrategi, Kan vi på något sätt minska sannolikheten att risken inträffar?
>
>Risklistan skall kontinuerligt betas av och uppdateras. Gamla omhändertagna risker skall prioriteras ned, nya risker skall föras in. När man går in i Constructionfasen får inga allvarliga risker finnas ohanterade.

Denna risklista används för att identifiera, prioritera och hantera projektets risker. Den ska uppdateras kontinuerligt under projektets gång.

--- -->

Observera att nedan inte är uppdaterat efter projektkursens slut, det kommer så snart jag kan dock!

## Topplista: Risker i prioritetsordning

| Rank | Risknamn                                 | Prioritet (S × K) |
|------|------------------------------------------|-------------------|
| 1    | Tekniska problem vid offline-stöd        | 20                |
| 2    | Hög belastning vid krissituation         | 10                |
| 3    | Dålig användarupplevelse under stress    | 4                 |
| 4    | Felaktigt eller ofullständigt innehåll   | 3                 |
| 5    | Tidsbrist                                | 0                 |
| 6    | Databasproblem                           | 0                 |
| 7    | Inloggningsfunktion försenad             | 0                 |
| 8    | Felkonfigurerad produktionsmiljö         | 0                 |

---

## Riskspecifikationer

### Risknamn: Tekniska problem vid offline-stöd
- **Beskrivning:** Offlinefunktionalitet med service workers och caching kan vara svår att få rätt, särskilt utan tidigare erfarenhet.  
- **Sannolikhet:** 4  
- **Konsekvens:** 5  
- **Prioritet:** 20  
- **Bevakningsstrategi:** Bevaka via testning i tidiga iterationer.  
- **Konsekvensstrategi:** Minimera beroendet till offline genom fallback-sidor och enkel cachehantering.  
- **Sannolikhetsstrategi:** Utforska tutorials och exempel tidigt, be om hjälp i tid vid problem.

---

### Risknamn: Tidsbrist
- **Beskrivning:** Tidsplanen är tajt och flera uppgifter ska göras parallellt.  
- **Sannolikhet:** 0  
- **Konsekvens:** 4  
- **Prioritet:** 0  
- **Bevakningsstrategi:** Följ upp veckovis, använd en tydlig todo-lista.  
- **Konsekvensstrategi:** Prioritera MVP (minimum viable product), skala bort nice-to-have-funktioner.  
- **Sannolikhetsstrategi:** Dela upp arbete i mindre steg, undvik prokrastinering.

---

### Risknamn: Databasproblem
- **Beskrivning:** Modellering, relationer och integration med Sequelize kan skapa oväntade fel.  
- **Sannolikhet:** 0  
- **Konsekvens:** 3  
- **Prioritet:** 0  
- **Bevakningsstrategi:** Regelbundet testa databasfunktioner och backa upp data.  
- **Konsekvensstrategi:** Ha datamodellen tydlig från början.  
- **Sannolikhetsstrategi:** Starta med enkel struktur, iterera vid behov.

---

### Risknamn: Inloggningsfunktion försenad
- **Beskrivning:** Inloggning kräver säker hantering, och funktionens färdigställande kan bli försenad.  
- **Sannolikhet:** 0  
- **Konsekvens:** 3  
- **Prioritet:** 0  
- **Bevakningsstrategi:** Planera in inloggningen tidigt i utvecklingen.  
- **Konsekvensstrategi:** Prioritera grundläggande funktion (t.ex. hårdkodat konto) vid behov.  
- **Sannolikhetsstrategi:** Använd välkända verktyg som bcrypt och middleware från start.

---

### Risknamn: Hög belastning vid krissituation
- **Beskrivning:** Om webbplatsen blir populär eller används under en verklig kris kan många samtidiga användare orsaka överbelastning.  
- **Sannolikhet:** 2  
- **Konsekvens:** 5  
- **Prioritet:** 10  
- **Bevakningsstrategi:** Testa med flera användare lokalt. Logga laddtider och serverprestanda.  
- **Konsekvensstrategi:** Ha fallback-version (statiska sidor), visa enkel info även om resten kraschar.  
- **Sannolikhetsstrategi:** Använd cache, minimera externa beroenden och optimera bilder samt script.

---

### Risknamn: Felkonfigurerad produktionsmiljö
- **Beskrivning:** Fel i t.ex. Nginx-konfiguration eller databasanslutning kan göra sidan otillgänglig vid lansering.  
- **Sannolikhet:** 0  
- **Konsekvens:** 3  
- **Prioritet:** 0  
- **Bevakningsstrategi:** Testa deployment i god tid före deadline.  
- **Konsekvensstrategi:** Dokumentera installations- och driftsinstruktioner.  
- **Sannolikhetsstrategi:** Följ en checklista vid varje produktionssättning.

---

### Risknamn: Felaktigt eller ofullständigt innehåll
- **Beskrivning:** Det kan saknas viktig krisinformation eller finnas faktafel.  
- **Sannolikhet:** 1  
- **Konsekvens:** 3  
- **Prioritet:** 3  
- **Bevakningsstrategi:** Testa sidorna mot checklista. Granska innehåll med referensmaterial (t.ex. MSB).  
- **Konsekvensstrategi:** Ange källa och datum för uppdatering på varje sida.  
- **Sannolikhetsstrategi:** Använd existerande, tillförlitliga källor vid inmatning.

---

### Risknamn: Dålig användarupplevelse under stress
- **Beskrivning:** Design eller navigation kan upplevas otydlig eller rörig i stressade situationer.  
- **Sannolikhet:** 1  
- **Konsekvens:** 4  
- **Prioritet:** 4  
- **Bevakningsstrategi:** Låt användare prova sidan i simulerat stressiga testsituationer.  
- **Konsekvensstrategi:** Förenkla sidstruktur och använd tydliga knappar.  
- **Sannolikhetsstrategi:** Utgå från WCAG och andra UX-riktlinjer för tydlighet.

---

