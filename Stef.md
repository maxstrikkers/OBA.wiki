# Product Biografie Stef Keuken


<details> 
<summary>Week 1</summary>

### Intro

Dit project begon met een vragenlijst opstellen voor de opdrachtgeven. (Zie [vragenlijst](https://github.com/maxstrikkers/OBA/wiki/Vragenlijst)). Onze opdrachtgever was nogal druk dus ons schema was iets anders dan wat de school had aangegeven. We hadden onze eerste meeting op 14 mei in het gebouw van de OBA.

Toen we aankwamen op de OBA werden we naar boven gebracht waar we met de opdrachtgever hebben gepraat over dit project. Hier kregen we ook een kleine uitleg over de API's en over ChatGPT. Het schema waar we uit kwamen voor de gesprekken was elke week op een woensdagmiddag rond 1 uur.

### Onze opdracht

Een omgeving waar mensen zelfstandig in natuurlijke taal opdrachten kunnen geven aan de zoekmachine. Relevante data wordt dan teruggegeven aan de gebruiker. Dit kan door middel van conversatie en klassiek filteren. Het is belangrijk dat het zoeken zowel met AI als met filteren kan. Tip: Sta niet stil bij alleen het zoeken; het moet een hele beleving zijn. Dat is ook belangrijk.

### Designen

Hierna zijn we vrijwel meteen begonnen met designen. We zijn begonnen met een aantal schetsen maken waar iedereen zijn eigen ideeën kon laten zien. hieronder zie je mijn schetsen:

<img src="./media/eersteSchetsen2.jpg" width="500px" alt="Schets">

### Versie 1
Wanneer deze schetsen klaar waren zijn we begonnen met het lo-fi design op figma. Dit is mijn* lo-fi Design uitgewerkt:
*(we hebben allemaal samen wat meegeholpen met elk design)

<img src="./media/v1-1.png" width="500px" alt="V1">

### Versie 2
We hebben verder nagedacht over de ideeën en besloten een robot toe te voegen aan het ontwerp. Deze robot moet de gebruiker helpen door een meer persoonlijke interactie te bieden. We hebben zowel een desktop- als een mobiele versie van dit ontwerp gemaakt.

<img src="./media/v2-1.png" width="500px" alt="V1">
<img src="./media/v2-2.png" width="500px" alt="V1">

### Planning voor Week 2

In week 1 was de planning nog een beetje aanvoelen aangezien het project net was begonnen en we nog even de goeie manier moesten vinden om te beginnen. Dus hebben we vooral samen het design gemaakt voor week 2.

</details>
<details>
<summary>Week 2</summary>

### Intro 
In het begin van week 2 zijn we verder gegaan met het designen. Omdat deze week de eerste product meeting was met onze opdrachtgever hebben we hier een code prototype gebouwd voor hem. We begonnen met het bepalen van wat coding standards en zijn toen samen op het grote scherm gaan coderen. Hier kwam een leuk prototype uit en het was beter dan we verwacht hadden in 3 dagen.

Dit was het prototype in code wat we aan onze opdrachtgever hebben laten zien:

<img src="./media/code-2.png" width="700px" alt="Code 2">


### 1e product meeting
Elke woensdag hebben we een meeting met de opdrachtgever. Deze week bespraken we de vragenlijst en ons prototype. Daaruit kwamen een aantal punten:
* de chat moet blijven bestaan wanneer je de pagina ververst. 
* Het design moest aangepast worden omdat het niet een geheel voelde.
* De robot leidt teveel af.

Mark had ook een schets gemaakt van hoe de AI en de data te werk gaan:

<img src="./media/mark-1.jpg" width="700px" alt="Mark 1">

Het hele gesprek is uitgetypt en te vinden [op deze link](https://github.com/maxstrikkers/OBA/wiki/22%E2%80%905%E2%80%9024).

Met de opdrachtgever hebben we een to-dolijst gemaakt voor de komende week:

### Planning voor Week 3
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
Met de opdrachtgever hebben we gesproken over het design. Hij vond de versie van maandag, die voor de tweede keer werd gestuurd, nog niet helemaal naar wens. Hij legde duidelijker uit wat hij wilde in het design. Op dat moment hadden we een apart filtermenu. Hij wil graag dat het filtermenu in de chat wordt getoond. Nu we dat duidelijk begrijpen, heeft Stef een design gemaakt voor de opdrachtgever, waarop we meteen feedback hebben ontvangen. Hij vond het design goed en gaan hierop verder.

Op woensdag hadden we weer een meeting met Mark. Hieruit kwam dat de designs die we hadden doorgestuurd nogsteeds niet helemaal naar wens waren. Hij ging hier wat dieper in op wat zijn visie was. Al kreeg ik het idee dat hij het zelf ook niet zo goed wist. Hij wilde het design niet in 2 blokken opgedeelt hebben maar het moest voelen alsof het een geheel was. Ik ben daar meteen begonnen met het design aanpassen op zijn wensen en hierop heb ik meteen feedback gekregen. dit is het design waar hij wel blij mee was:

<img src="./media/v5-1.png" width="700px" alt="V 5">

## Type sense
We zijn begonnen met het koppelen van typesense. Eerst moest dit lokaal, en na veel proberen heeft max dit voor elkaar gekregen. zelf heb ik de basis wel voor elkaar gekregen maar niet goed genoeg om het te gebruiken in onze omgeving. 


### Planning voor Week 4
De planning voor week 4 was gewoon verder gaan met designen en de chatbot connectie goed maken.

</details>

<details>
<summary>Week 4</summary>

## Intro
In week 4 zijn we vooral verder gegaan met de laatste loodjes van het design en ben ik bezig geweest met designen en extra functies toevoegen aan de chatbot.

### Planning voor Week 5
* Maandag | 
* Woensdag | 
</details>

<details>
<summary>Week 5</summary>

### Planning voor Week 6
* Maandag | prototype / design doorsturen
* Woensdag | Prompting / Werkende prototype in typesense / lokale installatie.
</details>

<details>
<summary>Week 6</summary>


</details>

