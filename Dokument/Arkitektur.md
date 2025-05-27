## Översikt
Mjukvaruarkitekturen för Krisguiden bygger på en lagerbaserad klient–server-arkitektur med en modulär struktur. Projektet använder Node.js, Express och EJS på serversidan, samt HTML/CSS och JavaScript på klientsidan. Arkitekturen syftar till att ge en stabil, säker och utbyggbar grund för både den offentliga delen (krisinformation) och den inloggade delen (privat lagring av användardata).

## Arkitekturstil
- **Lagerarkitektur**

  - **Presentation Layer**: Användargränssnitt via EJS och statiska resurser.

  - **Application Layer**: Rutter, affärslogik och autentisering.

  - **Data Layer**: Sequelize ORM och MariaDB-databas.

- Följer delvis **MVC-mönster**: med `Model` (databastabeller via Sequelize), `View` (EJS-mallar), `Controller` (Express-rutter).

## Designmönster
- **Klient–server**: Webbläsare skickar HTTP-förfrågningar till Express-servern.

- **MVC (Model-View-Controller)**: Används för att separera logik, data och presentation.

- **JWT (JSON Web Tokens)**: Används för autentisering i den inloggade delen.

- **Modulär kodstruktur**: Funktioner är separerade i moduler/mappar för underhållbarhet.

## Flödesdiagram

![Flowchart](../images/flowchart.png)