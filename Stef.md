# Product Biografie Stef Keuken

Mijn deel in dit project was een beetje een all rounder. Ik deed vanalles en hielp iedereen een beetje bij hun taken. Van Designen naar code schrijven tot user testing.

<details> 
<summary>Week 1</summary>

## Intro

Dit project begon met een vragenlijst opstellen voor de opdrachtgeven. (Zie [vragenlijst](https://github.com/maxstrikkers/OBA/wiki/Vragenlijst)). Onze opdrachtgever was nogal druk dus ons schema was iets anders dan wat de school had aangegeven. We hadden onze eerste meeting op 14 mei in het gebouw van de OBA.

Toen we aankwamen op de OBA werden we naar boven gebracht waar we met de opdrachtgever hebben gepraat over dit project. Hier kregen we ook een kleine uitleg over de API's en over ChatGPT. Het schema waar we uit kwamen voor de gesprekken was elke week op een woensdagmiddag rond 1 uur.

## Onze opdracht

Een omgeving waar mensen zelfstandig in natuurlijke taal opdrachten kunnen geven aan de zoekmachine. Relevante data wordt dan teruggegeven aan de gebruiker. Dit kan door middel van conversatie en klassiek filteren. Het is belangrijk dat het zoeken zowel met AI als met filteren kan. Tip: Sta niet stil bij alleen het zoeken; het moet een hele beleving zijn. Dat is ook belangrijk.

## Designen

Hierna zijn we vrijwel meteen begonnen met designen. We zijn begonnen met een aantal schetsen maken waar iedereen zijn eigen ideeën kon laten zien. hieronder zie je mijn schetsen:

<img src="./media/eersteSchetsen2.jpg" width="500px" alt="Schets">

## Versie 1
Wanneer deze schetsen klaar waren zijn we begonnen met het lo-fi design op figma. Dit is mijn* lo-fi Design uitgewerkt:
*(we hebben allemaal samen wat meegeholpen met elk design)

<img src="./media/v1-1.png" width="500px" alt="V1">

## Versie 2
We hebben verder nagedacht over de ideeën en besloten een robot toe te voegen aan het ontwerp. Deze robot moet de gebruiker helpen door een meer persoonlijke interactie te bieden. We hebben zowel een desktop- als een mobiele versie van dit ontwerp gemaakt.

<img src="./media/v2-1.png" width="500px" alt="V1">
<img src="./media/v2-2.png" width="500px" alt="V1">

## Planning Week 1

In week 1 was de planning nog een beetje aanvoelen aangezien het project net was begonnen en we nog even de goeie manier moesten vinden om te beginnen. Dus hebben we vooral samen het design gemaakt voor week 2.

</details>
<details>
<summary>Week 2</summary>

## Intro 
In het begin van week 2 zijn we verder gegaan met het designen. Omdat deze week de eerste product meeting was met onze opdrachtgever hebben we hier een code prototype gebouwd voor hem. We begonnen met het bepalen van wat coding standards en zijn toen samen op het grote scherm gaan coderen. Hier kwam een leuk prototype uit en het was beter dan we verwacht hadden in 3 dagen.

Dit was het prototype in code wat we aan onze opdrachtgever hebben laten zien:

<img src="./media/code-2.png" width="700px" alt="Code 2">


## 1e product meeting
Elke woensdag hebben we een meeting met de opdrachtgever. Deze week bespraken we de vragenlijst en ons prototype. Daaruit kwamen een aantal punten:
* de chat moet blijven bestaan wanneer je de pagina ververst. 
* Het design moest aangepast worden omdat het niet een geheel voelde.
* De robot leidt teveel af.

Mark had ook een schets gemaakt van hoe de AI en de data te werk gaan:

<img src="./media/mark-1.jpg" width="700px" alt="Mark 1">

Het hele gesprek is uitgetypt en te vinden [op deze link](https://github.com/maxstrikkers/OBA/wiki/22%E2%80%905%E2%80%9024).

Met de opdrachtgever hebben we een to-dolijst gemaakt voor de komende week:

## Planning Week 2
* Maandag | prototype / design doorsturen
* Woensdag | Prompting / Werkende prototype in typesense / lokale installatie.

</details>
<details>
<summary>Week 3</summary>

## Intro
Op maandag hebben we een nieuw ontwerp opgeleverd. Hierbij zijn de chat en de zoekresultaten horizontaal gerangschikt op de desktop.
Voor mobiel hadden we twee versies. In de eerste versie zijn de chat en de zoekresultaten gescheiden, terwijl in de tweede versie de resultaten onder de chat staan.

<img src="./media/v3-1.png" width="450px" alt="V 3">
<img src="./media/v3-2.png" width="400px" alt="V 3">


Deze designs kwamen voort uit het inspiratie opdoen door middel van chatgpt images. Door de toegang tot max zijn chatgpt 4o was dit een stuk beter te doen.

## Nieuw design
We hebben op deze designs zowel meteen feedback gekregen en daar zijn we meteen mee aan de slag gegaan.
Met de nieuwe feedback hadden we dit design gemaakt en gestuurd. Hierbij is de zoekbalk bovenaan geplaatst, terwijl de chat links en de resultaten rechts staan. Door de zoekbalk bovenaan te plaatsen, vormt het geheel meer een samenhangend geheel.

<img src="./media/v4-1.png" width="700px" alt="V 4">



## Liquid
We hebben besloten om op liquid over te stappen om op deze manier makkelijker met data te werken. Uiteindelijk heb ik alles over gezet naar liquid en hebben we het alleen gebruikt om de asset link goed te krijgen voor elke image en om partials te gebruiken.

## Chatbot JS
We zijn ook begonnen met de code schrijven voor de chatbot. We zijn tot nu toe zo ver gekomen met de javascript:
<details><summary>Code!</summary>

```js
document.querySelectorAll('form.suggested-form, form.search-form').forEach(form => {
    form.addEventListener('submit', function(event) {
        event.preventDefault();

        const bubbles = document.querySelectorAll('.bubble');
        let bubbleData = [];
        bubbles.forEach(bubble => {
            const isRight = bubble.classList.contains('right');
            const isLeft = bubble.classList.contains('left');
            // Voeg de bubble data toe met de juiste class
            if (isRight || isLeft) {
                bubbleData.push({
                    content: bubble.innerText,
                    class: isRight ? 'right' : 'left'
                });
            }
        });

        const formData = new FormData(this);
        const url = this.action;

        const data = {};
        formData.forEach((value, key) => {
            data[key] = value;
        });

        data.bubbles = bubbleData;

        fetch(url, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify(data)
        })
        .then(response => response.text())
        .then(html => {
            document.getElementById('chatbot-main').innerHTML = html;
        })
        .catch(error => console.error('Error:', error));
    });
});
```
</details>

Deze code doet het volgende:

- Het onderschept de verzending van specifieke formulieren (suggested-form en search-form).
- Het voorkomt de standaard submit-actie om aangepaste verwerking mogelijk te maken.
- Het verzamelt extra gegevens van elementen met de klasse bubble op de pagina.
- Het verzamelt de formuliergegevens en voegt de extra gegevens toe.
- Het stuurt deze gecombineerde gegevens via een POST-request naar de server.
- Het gebruikt de respons van de server om de chatbot bij te werken zonder de hele pagina te herladen.

# 3e meeting

Op woensdag hadden we weer een meeting met Mark. Hieruit kwam dat de designs die we hadden doorgestuurd nogsteeds niet helemaal naar wens waren. Hij ging hier wat dieper in op wat zijn visie was. Al kreeg ik het idee dat hij het zelf ook niet zo goed wist. Hij wilde het design niet in 2 blokken opgedeelt hebben maar het moest voelen alsof het een geheel was. Ik ben daar meteen begonnen met het design aanpassen op zijn wensen en hierop heb ik meteen feedback gekregen. dit is het design waar hij wel blij mee was:

<img src="./media/v5-1.png" width="700px" alt="V 5">

## Type sense
We zijn begonnen met het koppelen van typesense. Eerst moest dit lokaal, en na veel proberen heeft max dit voor elkaar gekregen. zelf heb ik de basis wel voor elkaar gekregen maar niet goed genoeg om het te gebruiken in onze omgeving. 


### Planning Week 3
De planning voor week 4 was gewoon verder gaan met designen en de chatbot connectie goed maken.

</details>

<details>
<summary>Week 4</summary>

## Intro
In week 4 zijn we vooral verder gegaan met de laatste loodjes van het design en ben ik bezig geweest met designen en extra functies toevoegen aan de chatbot.

Op de eerste dag hadden we een gesprek met onze coach, Tamara, om te bespreken waar we staan en wat onze volgende stappen zijn. Hoewel de interface klaar is, is het design nog niet 100% goedgekeurd. Een van de vragen waar we nog over moeten beslissen is of we apart gaan filteren of dat we het filteren via de chatbot laten verlopen. Hoewel de opdrachtgever dit graag wil, zijn wij van mening dat dit geen goede oplossing is. Tamara heeft voorgesteld om een A/B-test uit te voeren met de gebruikers om te zien welke aanpak het beste werkt.

## Testen

Later deze week ben ik zelf bij mijn familie testen gaan uitvoeren op het huidige prototype. Ik heb in totaal 4 tests uitgevoerd en daar kwam dit uit:

### Vragenlijst
Hier heb je de vragenlijst die ik heb gebruikt om user tests uit te voeren:
[Vragenlijst](https://github.com/maxstrikkers/OBA/wiki/User-test-vragenlijst). 


### Resultaten

Uit de testen is gebleken dat de filterknop niet handig en onduidelijk is en de filters standaard na het zoeken aan moeten springen in het scherm als blok. Mensen missen de filterknop en gebruiken vooral het zoekgedeelte om te filteren wanneer nodig. Ze gaven wel aan dat als de filters er meteen hadden gestaan ze deze wel zouden hebben gebruikt.

Ook moet de zoekbalk naar de bovenkant van het scherm. Dit is omdat mensen van de navigatie aankomen en de pagina van boven naar beneden lezen. Zo is het dus duidelijker waar je mee moet beginnen.

De nieuwe chat knop moet ook veel duidelijker aangegeven worden en moet een nieuwe plek krijgen. Mensen moeten meteen zien dat dat de manier is om een nieuwe chat te starten al voordat dit nodig is.

### Planning Week 4
De planning aan het begin van week 4 was vooral het testen en coderen van de chatbot. Na het gesprek met onze opdrachtgever zijn we aan de slag gegaan met het redesignen en bouwen van de aanpassingen die uit de user tests kwamen.
</details>

<details>
<summary>Week 5</summary>

## Intro
Week 5 begon voor mij met het bouwen en verbeteren van de detail pagina en de filter.

<img src="https://github.com/maxstrikkers/OBA/assets/91873549/96f90c92-997e-4ca5-abf0-1e482bcb187d" width="150px" alt="details1">
<img src="https://github.com/maxstrikkers/OBA/assets/91873549/687e830b-c566-467e-b6aa-393db7468dcd" width="700px" alt="filter1">


## 5e Meeting
De 5e meeting zou op woensdag 12 juni in de OBA plaatsvinden om 11 uur, maar iets voor 11 kregen we een mail dat het toch niet ging lukken. Onze opdrachtgever heeft aan de hand van het prototype wat we [live](https://oba-8foi.onrender.com/) hebben gezet toch wat feedback kunnen sturen.

<img src="./media/feedback-1.png" width="450px" alt="Feedback 1">
<img src="./media/feedback-2.png" width="450px" alt="Feedback 2">

## Verdeling

Toen we deze feedback hadden gekregen zijn we vrijwel meteen een verdeling gaan maken voor wie wat allemaal gaat doen. Hierin heb ik zelf een groot aantal kleine taken genomen zodat ik andere kan ondersteunen nadat ik hiermee klaar was, dus in essentie de finetuning.

<img src="./media/todo.jpeg" width="700px" alt="To do">

### Planning Week 5
De planning van week 5 was een echte sprint. Het waren de laatste loodjes leggen. Toch hebben we niet alles gedaan wat in de feedback mail stond. Sommige dingen waren toch net even te groot om in 1 week af te krijgen. Maar we hebben dit ook goed aangegeven bij onze opdrachtgever.
</details>

<details>
<summary>Week 6</summary>

## Intro
Week 6 is vooral de aller laatste loodjes fixen en het voorbereiden van de presentatie. We moeten deze week een presentatie geven voor de opdrachtgever. deze vind 20 juni plaats om 14:00.

Dit waren de taken die we deze week hebben opgezet voor onszelf:

![todo](https://github.com/maxstrikkers/OBA/assets/91873549/62065048-a2f5-401f-9351-73d8b90b2313)

Ik had mijn taken al behoorlijk snel af dus heb ik het logging van hidde overgenomen.

Mijn taak deze week was dus het fixen van een aantal kleine dingen en het toevoegen van het logging systeem. 

## Logging

Het toevoegen van het logging systeem was een stuk lastiger dan ik initieel dacht. Het idee was dat ik een rating text bubble zou laten zien met een aantal sterren erin die je kon aanklikken om een rating te geven, Deze rating werd dan verstuurd als je op versturen drukte. Wanneer je deze rating gaf zou de alle data die relevant is naar de server worde gestuurd om vervolgens ergens gebruikt te worden. Dit bleek niet zo simpel te zijn. Sinds alle data niet globaal was heb ik de hele structuur om moeten gooien van ons javascript bestand. Maar uiteindelijk en met wat kleine aanpassingen hebben we het toch voor elkaar gekregen.

Nu wordt wanneer je op een ster klikt de rating weggehaald en meteen doorgestuurd naar de server. De onderstaande data wordt hier meegegeven

* Conversation ID
* Conversation history ( Alle chats in dit gesprek )
* Results ( Alle titels en bijbehorende dingen )
* Datum
* Tijd
* Rating ( van 1 tot 5 sterren )

Als je wilt kun je dit filteren en doorsturen naar een database of een dashboard waar je alleen de slechte ratings laat zien met de prompts en resultaten. Dit kan handig zijn voor problem solving. Dit wordt gedaan in de /log Route in server.js zoals hieronder:

``` javascript
app.post('/log', (req, res) => {
  const logData = req.body;
  console.log('Received log:', logData);
  // Process and store logData as needed (e.g., save to a database)
  res.sendStatus(200);
});
```

## Andere taken

Andere taken waar ik aan heb gewerkt deze week zijn onder andere:

* Comments aan de code toevoegen zodat het duidelijker is.
* Zoekbalk default text aanpassen
* Zoekkknop icoon aanpassen
* Filter menu UI aanpassen
* Auteur weghalen

Dit waren een aantal kleine dingen die gedaan moesten worden, Een beetje finishing touches maken.

## Readme

Hiernaast heb ik ook de readme geschreven met een aantal dingen erin over hoe de applicatie werkt en hoe je hem installeerd.

## Oplever presentatie

Donderdag 20 Juni hadden we de presentatie op de OBA voor mark....

</details>

