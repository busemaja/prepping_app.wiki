
## Bakgrund och problembeskrivning

I dessa tider av oro och desinformation, och en allmän brist på kunskap när det gäller hemberedskap, saknas det en central, simpel och tydlig informationskälla för privatpersoner inför och under olika sorters kriser.  
Må det vara översvämning, längre strömavbrott, annalkande storm eller brand, så står idag alltför många handfallna eller med utdaterad/felaktig kunskap och riskerar att göra en allvarlig situation värre.  

## Användar/mål-grupper

Målgruppen till webbplatsen är personer i Sverige som är intresserade av eller har behov av lättillgänglig information och råd om allehanda kriser och hemberedskap.  

## Marknad

Det finns redan ett antal aktörer på marknaden som tillhandahåller den här typen av information, främst i ledet står myndighetssidorna MSB.se och krisinformation.se.  
Sidornas stora problem är dock att de är svårnavigerade och upplevs röriga, det är otroligt mycket information om både högt och lågt, och det kan vara krångligt och tidsödande att leta sig fram till precis den informationen man söker. I en krissituation är det otroligt svårt att hitta den hjälp man behöver, vilket kan leda till att personer istället kontaktar tex SOS alarm eller polisen per telefon.  
Det finns ytterligare webbplatser som försökt erbjuda det jag tänker, men de jag tittat på upplevs som för avskalade och inte tillräckligt informativa, i vissa fall var även de svårnavigerade.  

Det jag tar med mig i mitt projekt är viss struktur som finns på flera av sidorna jag nämnt ovan. När man väl har lyckats hitta rätt information är den i flera fall tydlig och informativ med bra bildmaterial.  

## Baskrav/Egenskaper/Features/Unique Selling Points

- **Lättnavigerad:** vare sig man är nyfiken och vill lära sig mer, eller befinner sig i ett högspänningsläge för att den lokala forsen knackar på dörren så ska webbplatsen vara lätt att navigera runt på.
- **Informativ och tydlig:** informationen som finns ska vara lätt att förstå och ta till sig, gärna med bra bilder så att det blir lätt att lägga på minnet. 
- **Responsiv design:** sidan bör optimeras för att kunna ses tydligt på olika typer av enheter och skärmstorlekar.
- **God och lugnande användarupplevelse:** visuellt ska sidan kännas trygg och tydlig, användare ska inte behöva uppleva en ökad panik för att de inte hittar vad de behöver i en krissituation.
- **Alltid nåbar:** sidan ska gå att nå även offline för de situationer där användarna inte har nätverk. 
- **Checklistor bakom inlogg:** användare kan efter registering och inloggning se och underhålla egna färdiga checklistor som listar saker som är bra att ha hemma vid olika typer av kriser.

## Teknik

Teknikmässigt tänker jag dels hålla mig till det vi arbetat med hittills, en grund av JavaScript, Node.js, Express, CSS/HTML, EJS, Nginx, och dels ta in lite nytt i form av en SQL-databas och ett ORM-verktyg för att underlätta kommunikationen med databasen.  
Planen är att arbeta med views, dvs serverside rendering av webbsidan, men lägga på CSS som vanligt utan något ramverk.

## Projektinformation

|              |                                          |
|--------------|------------------------------------------|
| Namn         | Maria Jansson                            |
<!-- | Användarnamn | mj225er                                  |
| Studieform   | Distans                                  |
| Projektnamn  | Krisguiden                               | -->
| Tekniker     | Node.js, Express, EJS, MariaDB, Sequalize, HTML/CSS, JavaScript, Nginx |
