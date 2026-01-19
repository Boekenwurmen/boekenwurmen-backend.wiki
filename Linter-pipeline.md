## 2.2 Linter toegevoegd en aangepast aan teamstandaard

Er is een linter toegevoegd aan de pipeline en aangepast zodat deze aansluit bij de coding standards van het team. De configuratie is bijgewerkt met specifieke afspraken over de opmaak en kwaliteit van de code:

- **Opmaakregels aangepast:** bijvoorbeeld spaties in arrays, maximaal aantal karakters per regel, geen onnodige lege regels, altijd enkele quotes en verplichte indentering van 2 spaties.
- **Naamgevingsconventies vastgelegd:** variabelen in camelCase of UPPER_CASE, typenamen in PascalCase, en toegestane leading underscores voor private properties/parameters.
- **TypeScript-specifieke regels toegevoegd:** gebruik van expliciete types, expliciete toegankelijkheid van leden, geen `any` types, en typedef verplicht voor variabelen en parameters.
- **Documentatie en import:** jsdoc-documentatie niet verplicht voor constructors en methoden, plugin voor imports toegevoegd, bestandsnamen plugin toegevoegd.
- **Uitzonderingen en ignores ingesteld:** node_modules, build, dist, en type declaration files worden uitgesloten van linting.

Deze instellingen zorgen ervoor dat de codebase consistent blijft, en dat de lint-controle zowel lokaal als in de CI wordt uitgevoerd volgens de teamafspraken.