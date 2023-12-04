# bouw fase

In de bouwfase wordt daadwerkelijk gewerkt aan de codering. Ik heb het grafisch ontwerp vertaald en de wireframes naar code (HTML, CSS, JavaScript). Dit is wat gebruikers zullen zien en ervaren bij het bezoeken van de website of app. Ik heb speciale aandacht besteed aan de interactiviteit in de code, gebaseerd op het delen en toevoegen van mappen . 

## Wat heb ik gebouwd?

Tijdens deze sprint heb ik me gericht op het implementeren van de collaboratieve functie voor het delen van bewaarde huizen. Dit omvat de mogelijkheid voor gebruikers om lijsten van huizen te maken en te delen met anderen, waarbij ze samen (asynchroon) huizen kunnen selecteren die in de smaak vallen. Het centrale element was het creëren van een interface die logisch en vriendelijk is. Hiermee kunnen gebruikers moeiteloos hun eigen lijsten van huizen maken en deze delen met anderen.

![](https://i.imgur.com/0xkATRF.png)
![](https://i.imgur.com/Hs6cJEh.png)

```java.script
function addFolder() {
    var folderName = prompt("Enter folder name:");
    if (folderName) {
        var foldersContainer = document.getElementById('folders');
        var newFolder = document.createElement('div');
        newFolder.className = 'folder';
        newFolder.textContent = folderName;
        foldersContainer.appendChild(newFolder);
    }
}
```
Dit is de code die ik heb geschreven om de ''voeg toe'' knop te maken , ik heb hier gebruik gemaakt van java.script wat een hele uitdaging was. Hoewel de opmaak van de knop nog niet helemaal binnen de huisstijl past werkt de functionaliteit van de knop wel goed en daar ben ik heel trots op. 

![](https://i.imgur.com/jjqzLdh.png)
```java.script
function shareFolders() {
    var folders = document.querySelectorAll('.folder');
    var folderNames = [];
    
    folders.forEach(function(folder) {
        folderNames.push(folder.textContent);
    });

    var email = prompt("Enter email address to share folders:");
    
    
    
    console.log("Email sent to: " + email);
    console.log("Folders: " + folderNames.join(', '));
}
```
Dit is de code voor de ''delen'' knop. Omdat ik geen backend heb met api voor de emails is de functionaliteit van de knop nog best beperkt dus is deze knop nog eigenlijk een voorbeeld van hoe het uiteindelijke resultaat er uit gaat zien.

## Conventies

Conventies zijn cruciaal om een helder beeld te hebben van de verwachtingen en methoden binnen het project. Hierdoor wordt tijd bespaard die anders zou worden besteed aan het aanpassen van elkaars code of teksten. Ik heb zowel codeconventies als conventies voor taalgebruik in de wiki toegepast, om consistentie te waarborgen.

### Codeconventies

Tijdens deze sprint heb ik bestaande codeconventies gebruikt en deze aangevuld met enkele nieuwe regels.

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
    body {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: flex-start;
    height: 100vh;
    margin: 0;
}
    ```

    **Onjuist:**
    ```css
    body {
    display: Flex;
    flex-direction: Column;
    align-items: Center;
    justify-content: Flex-start;
    height: 100vh;
    margin: 0;
}
    ```

5. Geef logische namen aan alle id's en classes.

### Conventies voor de Wiki

- Gebruik hoofdletters aan het begin van zinnen en voor titels. Dit geldt ook voor organisaties zoals 'Funda'.
- Let op goede interpunctie voor leesbaarheid.
- Gebruik voor grote koppen twee hekjes (##), voor subkoppen drie hekjes en voor minder belangrijke koppen vier hekjes.