# Implementatiefase

In de bouwfase wordt daadwerkelijk gewerkt aan de codering. Front-end ontwikkelaars vertalen het grafisch ontwerp en de wireframes naar code (HTML, CSS, JavaScript). Dit is wat gebruikers zullen zien en ervaren bij het bezoeken van de website of app. Wij hebben speciale aandacht besteed aan toegankelijkheid in de code, gebaseerd op kleurcontrasttests die we op onze vorige site hebben uitgevoerd. Uit deze tests kwam naar voren dat oranje wellicht geen optimale kleur is vanwege het contrast. We hebben ervoor gekozen deze kleur te vervangen door een andere, maar wel binnen het Funda-kleurenpalet te blijven. Daarom hebben we een donkerbruine kleur geïmplementeerd in de header.

## Wat hebben we gebouwd?

Tijdens deze sprint hebben we ons gericht op het implementeren van de collaboratieve functie voor het delen van bewaarde huizen. Dit omvat de mogelijkheid voor gebruikers om lijsten van huizen te maken en te delen met anderen, waarbij ze samen (asynchroon) huizen kunnen selecteren die in de smaak vallen. Het centrale element was het creëren van een interface die logisch en vriendelijk is. Hiermee kunnen gebruikers moeiteloos hun eigen lijsten van huizen maken en deze delen met anderen.

## Conventies

Conventies zijn cruciaal om een helder beeld te hebben van de verwachtingen en methoden binnen het project. Hierdoor wordt tijd bespaard die anders zou worden besteed aan het aanpassen van elkaars code of teksten. We hebben zowel codeconventies als conventies voor taalgebruik in de wiki toegepast, om consistentie te waarborgen.

### Codeconventies

Tijdens deze sprint hebben we bestaande codeconventies gebruikt en deze aangevuld met enkele nieuwe regels.

1. Elementen moeten correct worden afgesloten. Het vermijden van onnodige spaties is essentieel voor leesbare code.

    **Correct:**
    ```html
    <h1></h1>
    ```

    **Onjuist:**
    ```html
    <h1 />
    ```

2. HTML moet worden gebruikt voor het beoogde doel. Bijvoorbeeld, kop-elementen voor kopteksten, p-elementen voor alinea's, a-elementen voor ankers, etc. Dit verbetert de toegankelijkheid, herbruikbaarheid en efficiëntie van de code.

3. Zorg voor consistente inspringing en opmaak in de lay-out. Netjes gestructureerde HTML- en CSS-code verbetert de leesbaarheid.

4. Vermijd hoofdletters in code.

    **Correct:**
    ```css
    #selector-1 {
        background: #fff;
        display: block;
        margin: 0;
        margin-left: 20px;
    }
    ```

    **Onjuist:**
    ```css
    #selector-1 {
        background:#FFFFFF;
        display: BLOCK;
        margin-left: 20PX;
        margin: 0;
    ```

5. Geef logische namen aan alle id's en classes.

### Conventies voor de Wiki

- Gebruik hoofdletters aan het begin van zinnen en voor titels. Dit geldt ook voor organisaties zoals 'Funda'.
- Let op goede interpunctie voor leesbaarheid.
- Vermeng hoofd- en bijzinnen niet onnodig. Voeg indien nodig een voegwoord toe.
- Gebruik voor grote koppen twee hekjes (##), voor subkoppen drie hekjes en voor minder belangrijke koppen vier hekjes.