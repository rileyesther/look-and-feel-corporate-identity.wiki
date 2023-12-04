## Bespreking van Sprint Review

In lijn met de evaluaties van sprint 2 en 3, werd opnieuw een sprint review georganiseerd om te reflecteren op de voortgang. Aangezien we als studenten nog in de beginfase van frontend en design staan, is feedback cruciaal. Het fungeert als zowel een integratie in onze website als een reflectie op onze vorderingen als beginnende frontenders. Tijdens deze sprint review werden verschillende onderwerpen besproken, waarbij de nadruk lag op toegankelijkheid en het testen van de website.

### Terugkoppeling
#### Feedback van de Opdrachtgever

**Toegankelijkheid**:
Lars, onze opdrachtgever van Funda, deelde enkele positieve feedbackpunten. Hij waardeerde vooral de aandacht die we besteedden aan toegankelijkheid. Het aanpassen van kleuren op basis van kleurcontrasttests op de client-website toonde onze toewijding. Bijvoorbeeld, de heroverweging van oranje vanwege ontoereikend contrast met wit en het vervangen ervan door een secundaire kleur binnen het Funda-kleurenpalet. Tijdens de presentatie kwam het onderwerp 'ouderen' ter sprake, en we opperden het idee van een simplistisch design voor brede bruikbaarheid. Lars onderstreepte het belang van kwalitatief onderzoek, waarbij echte mensen de site testen om mogelijke problemen te ontdekken.

**Code**: Lars deelde algemene tips over code, waarbij hij de voorkeur gaf aan beknopte en gestructureerde code (dry code). Hij benadrukte het belang van 'clean code' voor leesbaarheid en efficiëntie.

**Algemene Feedback**: Lars waardeerde het integreren van feedback uit eerdere sprints in de site. Hij prees onze creatieve interpretatie en differentiatie van de Funda-site. Een kritiekpunt betrof een logo dat niet overeenkwam met de huisstijlkleuren, en Lars zou dit onderzoeken. We kregen ook de kans om een kritisch punt aan te kaarten, namelijk waarom we begonnen met het schrijven van volledig nieuwe code. Ons antwoord benadrukte het belang van continu leren en updaten van code op basis van nieuwe inzichten.

#### Feedback van Medestudenten
Een medestudent stelde de vraag: 'Is er een specifiek stuk code waar je trots op bent?' Deze vraag zet aan tot positieve reflectie op eigen code, waardoor je gemotiveerd raakt om verder te verbeteren. Hieronder volgt per persoon wat als sterk werd beschouwd in hun geschreven code.

### Riley
Ik heb mijn eigen versie van de client website gemaakt , waarbij ik mijn eigen beeld even tot leven kon brengen. Hiervoor heb ik mezelf ook een uitdaging gegeven namelijk met javascript beginnen te werken. Hoewel ik nu al merk dat ik nog veel te leren heb ben ik wel trots op wat ik heb kunnen maken met de kennis die ik heb. Ik heb namelijk mijn eigen ''voeg toe'' en ''deel'' knop kunnen maken, wat ook een grote vraag was van onze opdrachtgever. Hier laat ik de code zien van de "voeg toe" knop:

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
```


## Wat is onze persoonlijke ervaring van de sprint review? Wat haal je eruit voor jezelf (misschien feedback naar jezelf toe)?

We ontvingen positieve feedback, waarbij opviel dat de keuze voor het Bruin Blauw kleurcontrast in plaats van het standaard oranje wit goed ontvangen is. Het is prettig te constateren dat we voor een ander design zijn gegaan. 

Desondanks kwamen ik en Jasper tot de ontdekking dat het blauw in het logo niet consistent wordt toegepast op de rest van de website. Er lijkt een verschil te zijn in de gebruikte blauwtinten. 

We zullen dit nog met onze opdrachtgevers bespreken om te verifiëren of mijn observatie klopt. Hoewel de informatie in de living styleguide overeenkomt met die van funda, valt er nog te overwegen of het design nog verder verfijnd kan worden.

