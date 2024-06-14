# Productbiografie Hidde

<details>
<summary>Week 1</summary>

Deze week ging vooral om het bekend worden met de opdracht. Daarom hebben we een [vragenlijst](https://github.com/maxstrikkers/OBA/wiki/Vragen-1) voor de opdrachtgever opgesteld om zo een duidelijke debrief te kunnen maken. Helaas kon ik door werk niet bij het gesprek zijn maar er is een opname gemaakt en een 
[genoteerde versie](https://github.com/maxstrikkers/OBA/wiki/14%E2%80%905%E2%80%9024) zodat ik die later terug kon luisteren/lezen.

[Dit](https://github.com/maxstrikkers/OBA/wiki/Debrief) was de debrief die we toen hebben opgesteld.

## Opdracht in het kort:

Een zoekmachine waar mensen met natuurlijke taal kunnen zoeken binnen de oba. Dit gaat werken doormiddel van conversatie maar ook door klassiek te filteren. Tip: Sta niet alleen stil bij het zoeken, het moet een hele beleving zijn.

## Schetsen

We zijn samen aan de slag gegaan door te brainstormen over hoe het product eruit moet gaan zien.
<p align="center">
<img src="./media/eersteSchetsen.jpg" width="500px" alt="Schets">
</p>
<p align="center">
<img src="./media/eersteSchetsen2.jpg" width="500px" alt="Schets">
</p>

We hebben een aantal verschillende ideeen uitgewerkt. Eerst een aantal schetsen gemaakt en daarna wat gedetaileerder in figma:
<p align="center">
<img src="./media/v1-1.png" width="500px" alt="V1">
<img src="./media/v1-2.png" width="500px" alt="V1">
</p>

Ook kwamen we op het idee om een character toe te voegen zodat de gebruiker het gevoel heeft tegen iets te praten. Hier is de B1EB-B0T ontstaan.
<p align="center">
<img src="./media/v2-1.png" width="500px" alt="V1">
<img src="./media/v2-2.png" width="500px" alt="V1">
</p>

</details>

<details>
<summary>Week 2</summary>
In week 2 hebben we samen gewerkt aan een begin van de code. Doordat we dit samen op een groot scherm deden hadden we allemaal heel duidelijk hoe de structuur was van ons project. We maken bijvoorbeeld gebruik van camelCase. Ook hebben we gekozen om te werken met liquid met partials en voor elke partial een aparte css file.

<p align="center">
<img src="./media/code-1.png" width="250px" alt="Code 1">
</p>

Voor het gesprek op woensdag hadden we al een deel gebouwd:

<p align="center">
<img src="./media/code-2.png" width="700px" alt="Code 2">
</p>


Er zaten ook al wat functionaliteiten in. Zo kon je op de suggesties in de chat drukken en werden die dan als tekstballonnetje in de tekst gezet.

## Meeting 2

We hadden afgesproken met Mark (de opdrachtgever) om elke woensdag een meeting te hebben op locatie in de OBA.
We hadden wat vragen opgesteld en hebben veel gepraat over de opdracht. Mark heeft voor ons een schets gemaakt hoe de verschillende databases en api werken. 
<p align="center">
<img src="./media/mark-1.jpg" width="700px" alt="Code 2">
</p>
Na de vragen hebben we ons ontwerp laten zien. De robot werd leuk gevonden maar ook werd er gevraagd om na te denken of de robot niet te veel afleidt. Zelf vonden we dat de robot misschien een beetje kinderachtig was.


[Hier](https://github.com/maxstrikkers/OBA/wiki/22%E2%80%905%E2%80%9024) is het volledige gesprek te vinden.


Aan het einde van het gesprek hebben we een to-do lijstje gemaakt voor de komende week:

### To-do

- Maandag prototype / design doorsturen
- Woensdag prompt / werkend prototype in typesense / lokale installatie
</details>


<details>
<summary>Week 3</summary>
Aan het eind van week 2 hebben we samen gewerkt aan een nieuw design en die is op maandag afgemaakt en verstuurd. Hier hebben we de chat en de resultaten naast elkaar gezet zodat de chat altijd in beeld kan zijn.

<p align="center">
<img src="./media/v3-1.png" width="700px" alt="V 3">
</p>

Voor mobiel wisten we het nog niet helemaal zeker dus hebben we twee versies uitgewerkt. Bij de een kan je de chat weghalen en omhoog halen met een knop. De ander heeft de resultaten onder de chat.

<p align="center">
<img src="./media/v3-2.png" width="700px" alt="V 3">
</p>

Daar kregen we deze feedback op:

Dank voor jullie werk! Het ziet er al heel goed vormgegeven uit. Nog wel de volgende kanttekening: ik vind de functies nu nog heel gescheiden in de designkeuzes, er is een 'vlak' chat en een 'vlak' resultaten. Hoe kunnen jullie die laten versmelten? En hoe laat je de resultaten dan ook een rol spelen in de beleving van de pagina? Dit design werkt en is klassiek in de basis, maar probeer nog dat out of the box, naar die integratie tussen conversatie, filter en resultaat te krijgen. Zie ook een van die gegenereerde voorbeelden van jullie waarbij er niet echt een chatbox is maar eerder losse fragmenten.

Toen hebben we dit ontwerp gemaakt:

<p align="center">
<img src="./media/v4-1.png" width="700px" alt="V 4">
</p>

Hier is het zoeken boven gezet. Verder is deze week liquid geimplementeerd en is er een begin gemaakt van javascript om data mee te geven van de gebruiker uit de chat.

## Meeting 3

We hebben nog een meeding gehad en mark was nog niet helemaal tevreden over het design. we hebben ter plekke met hem gekeken naar een beter design en zijn er samen tijdens de meeting uitgekomen. Dit was na de meeting het design:

<p align="center"
<img src="./media/v5-1.png" width="700px" alt="V 5">
</p>

Ook hebben we tijdens de meeting gepraat over het installeren en gebruiken van typesense en hebben we het voor elkaar gekregen een verbinding te maken tussen onze website en de typesense cloud.
</details>

<details>
<summary>Week 4</summary>
Deze week hebben we gewerkt aan het ophalen van boeken uit de oba database. Dat is uiteindelijk gelukt. 

## Meeting 4

We hadden deze week weer een meeting met Mark. We waren het niet helemaal eens met hem over hoe we het filteren gingen doen. Mark wilde nameijk dat dit via de conversation gaat met de chatbot. Wij vonden dat dit ook aangeboden moet worden via een filter form in de pagina. De tip die Tamara gaf was dat we moesten gaan testen zodat we in het gesprek met Mark bewijs hadden waarom onze oplossing beter is. Stef heeft wat tests gedaan met een [vragenlijst](https://github.com/maxstrikkers/OBA/wiki/User-test-vragenlijst).Tijdens de meeting hebben we Mark kunnen overtuigen. De dingen die we uit de test kwamen:

- Liever een uitgeklapt filter menu
- search bar boven is duidelijker
- Nieuwe chat knop wordt vaak niet begrepen

Ook heeft Mark ons een nieuwe model-ID gegeven waarmee onze ai beter werkt.

Van het hele gesprek zijn [notities](https://github.com/maxstrikkers/OBA/wiki/06%E2%80%906%E2%80%9024) gemaakt.

## Covers
Het ophalen van de covers van de boeken moet gebeuren met een andere api omdat de oba database geen covers bevat. Ik had de taak gekregen om hieraan te werken en heb er lang mee gestoeid. Uiteindelijk is het samen met hulp van max gelukt dit voor elkaar te krijgen:

```javascript
async function addCoverImageToDocuments(searchResults) {
  let finalResults = searchResults;

  // Maak een array van fetch promises
  const fetchPromises = finalResults.map((item) =>
    fetch(
      `https://cover.biblion.nl/coverlist.dll/?doctype=morebutton&bibliotheek=oba&style=0&ppn=${item.document.ppn}&isbn=&lid=&aut=&ti=&size=150`
    )
      .then((response) => {
        if (!response.ok) throw new Error("Netwerk respons was niet ok.");
        item.document.coverUrl = response.url;
      })
      .catch((error) => {
        console.error("Er is een fout opgetreden:", error);
      })
  );

  // Wacht tot alle fetch promises zijn voltooid
  await Promise.all(fetchPromises);

  // Return de resultaten
  return finalResults;
}
```
Er wordt in deze functie voor elk object dat een boek voorsteld een extra parameter toegevoegd die de bron van de cover van dat boek bevat. Uiteindelijk wordt dan de array met boeken eerst door deze functie gehaald voordat ze geladen worden op de pagina.

</details>
<details>
<summary>Week 5</summary>
Deze week zijn we verder gegaan met de feedback en is er gewerkt aan dingen die nog niet goed waren. Zo werkte de mobiele versie nog niet helemaal goed.

## Meeting 5

We hadden een meeting gepland met Mark op woensdag maar op het laatste moment werd dat door hem gecanceld. Wel stuurde hij een mail met feedback op ons project die nu op [OnRender](https://oba-8foi.onrender.com/) staat.

Dit was de feedback die hij gaf:

"Hi Team,

ik vind de live omgeving er goed uitzien en duidelijk! De functies zijn goed doordacht en dit kunnen we voor test gebruiken


pointers:



design:

lijn tussen navigatie en functies: verwijderen
uitlijning navigatie en logo

zoekbalk: default tekst meer duidelijk?: bv beschrijf wat je zoeket
zoekknop: meer material design,
filter:
sorteren: kan niet, verwijderen
filteren: boeken, dvd, blu-ray, cd, activiteiten, over oba
leesniveau:

leren lezen

alles (default)

a
b
c
d
fictie volwassenen

info tot 9 jaar
info ouder dan 9 jaar
info volwassenen  

er zijn meerdere filters mogelijk deze tonen als horizontale resultaat carroussels?
als een filter wordt aangeklikt wordt de huidige zoekopdracht opnieuw uitgevoerd met de filter(s) actief

resultaten:

ontdubbelen, ik zorg nog voor een voorbeeld van api aanroep met dedup (ontdubbeling)
wat kunnen we doen aan geen plaatjes? als er geen plaat je is dan wordt het resultaat nie tgetoond?

conversatie:
probeer de tekst zo te formateren dat de titels meer duidelijk worden, en linken naar de detailpagina?
misschien zijn de auteurs niet nodig?
de conversatie lijkt nu niet de voorgaande conversatie te relateren aan de zoekopdracht?

Hebben jullie nog een geupdate conversational prompt?

logging:
voor het testen willen we loggen, we willen dat de gesprekken worden opgeslagen zodat we deze kunnen analyseren. Daarnaast willen we graag weten of het resultaat naar tevredenheid is. PRobeer een controlevraag in het prompt te forceren
bv door na iedere zoekopdracht te vragen of dit het gewenste resultaat heeft opgeleverd.

Als jullie vragen hebben dan kan ik morgenochtend vroeg ook nog wat beantwoorden (8:30-9 uur). Dit is dan telefonisch, want ik ben onderweg.

Groet en fijne dag!"

Wij vonden dit nogal veel voor de laatste week dus hebben we samen een lijstje gemaakt van al zijn punten en gekeken naar een verdeling en naar punten die we niet meer gaan doen:

<p align="center">
<img src="./media/todo.jpeg" width="700px" alt="To do">
</p>

We hebben dit in een mail naar hem teruggestuurt.

Vrijdag hebben we met Mark de meeting gehad en hij gaf aan dat hij het prima vond dat we een aantal dingen lieten liggen. We hebben het gehad over het filteren en hij heeft wat aanwijzingen gegeven over hoe hij dat zelf heeft aangepakt. Ook hebben we wat tests gedaan in ons project met betrekking tot de ai prompt. Die werkt namelijk nog niet zoals zou moeten. 

## Filteren

Ik heb deze week gewerkt aan het filter. Het is mij gelukt om een parameter toe te voegen aan de boek objecten om zo daarop te kunnen filteren. Het is mij alleen niet gelukt het te gebruiken met de code die gezochte boeken weergeven. Omdat we allemaal druk waren hebben we ervoor gekozen hier maandag op terug te komen. Ook vond ik dat de filteropties de Mark wilde niet allemaal te vinden waren in de database. Mark zijn hulp van vrijdag zou dat moeten oplossen.
</details>



