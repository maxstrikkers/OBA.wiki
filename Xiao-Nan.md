# Inleiding
Met mijn team: Max, Stef en Hidde gaan wij tijdens de meesterproef samen aan de OBA opdracht werken.

Onze opdracht: "OBA Laagdrempelig zoeken". In het kort gaat het over het bouwen van een zoekmachine voor alle informatie die de OBA in het bezit heeft, en dat is een hoop. Waar de OBA tegenaan loopt is dat veel van de gebruikers niet erg digitaal vaardig zijn, ze weten bijvoorbeeld niet zo goed hoe je een zoekmachine goed aanstuurt. Ook hebben zij vaak te maken met verouderde devices.

Onze uitdaging is dus het bouwen van een zoekmachine die toegankelijk is voor alle gebruikers van de OBA.

Om te zien wie wat doet, hebben wij een [Trello](https://trello.com/b/wH97QJ5V/oba-laagdrempelig-zoeken) board aangemaakt.

# Inhoudsopgave
- [Week 1](#week-1)
- [Week 2](#week-2)
- [Week 3](#week-3)
- [Week 4](#week-4)
- [Week 5](#week-5)
- [Week 6](#week-6)

## Week 1
### Intro
Op de eerste dag hebben wij een vragenlijst opgesteld voor de opdrachtgever. Zie [vragenlijst](https://github.com/maxstrikkers/OBA/wiki/Vragenlijst). We hadden met de opdrachtgever (Mark Vos) afgesproken om op 14-5-24 te ontmoeten in het OBA-gebouw vlak bij het station.

Daar nam hij ons mee naar de 8e verdieping om te praten over de opdracht. Hij gaf meer informatie over wat precies de bedoeling is, welke API's we moeten gebruiken, en we stelden een schema op om elke week met elkaar af te spreken.

Van het gesprek is er een opname en een [genoteerde versie](https://github.com/maxstrikkers/OBA/wiki/14%E2%80%905%E2%80%9024).

**Dit wordt van ons verwacht:**

Een omgeving waar mensen zelfstandig in natuurlijke taal opdrachten kunnen geven aan de zoekmachine. Relevante data wordt dan teruggegeven aan de gebruiker. Dit kan door middel van conversatie en klassiek filteren. Het is belangrijk dat het zoeken zowel met AI als met filteren kan. Tip: Sta niet stil bij alleen het zoeken; het moet een hele beleving zijn. Dat is ook belangrijk.

### Schetsen
We hebben de volgende dag samen gebrainstormd over ideeën voor het design en er zijn een aantal schetsen gemaakt.

<img src="./media/eersteSchetsen.jpg" width="500px" alt="Schets">

<img src="./media/eersteSchetsen2.jpg" width="500px" alt="Schets">

Het idee is nu dat we deze week gaan werken aan het verder uitwerken van de schetsen. Volgende week willen we een aantal net uitgewerkte concepten in Figma aan Mark laten zien, zodat we samen kunnen bekijken wat zou werken en wat niet.

### Design
Van de schetsen zijn we begonnen met het maken van een wireframe. We hebben hiervoor twee versies gemaakt.

**V1**

De eerste (Xiao Nan) is een split scherm met de chat en resultaten apart. 2e (Hidde) is dat de chat is als een pop-up.

<img src="./media/v1-1.png" width="500px" alt="V1">
<img src="./media/v1-2.png" width="500px" alt="V1">

**V2**

We hebben verder nagedacht over de ideeën en kwamen op het idee om een robot toe te voegen aan het design. Hierbij hadden wij een moodboard van hoe het er ongeveer uit kan zien.

<img src="./media/moodboard.png" width="500px" alt="Moodboard">

De robot moet de gebruiker helpen door een meer persoonlijke interactie aan te bieden. We hebben zowel een desktop- als een mobiele versie van dit design gemaakt.

Het design is samen gemaakt. We gaan met elkaar zitten, we sparre met elkaar en dan doet de 1 iets aan het design en dan zo op die manier komen wij er uit. 

<img src="./media/v2-1.png" width="500px" alt="V1">
<img src="./media/v2-2.png" width="500px" alt="V1">

## Week 2
### Regels
Deze week zijn we begonnen met het bouwen van het design. We begonnen met het maken van afspraken over de structuur. We hebben afgesproken om onze titels in camelCase te schrijven. Daarnaast hebben we ervoor gekozen om voor elke partial een apart CSS-bestand te maken om het overzichtelijk te houden.

<img src="./media/code-1.png" width="200px" alt="Code 1">

### Bouwen
Wanneer wij naar de opdrachtgever gaan hebben wij het volgende al gebouwd:

<img src="./media/code-2.png" width="700px" alt="Code 2">

Je kunt op de knoppen klikken om snel keuzes te maken, en je kunt al typen in het invoerveld. De tekst wordt vervolgens getoond in een tekstballon aan de rechterkant.

Wij gingen met z'n 4e bij elkaar zitten met 2 grote schermen. Op 1 scherm hadden we Figma open en op het ander scherm hadden wij VSC open om te programmeren. Max ging programmeren, wij met zijn alle gingen zeggen wat hij moest doen. Zo konden wij met elkaar sparren. 

### 2e meeting
Elke woensdag hebben we een meeting met de opdrachtgever. Deze week bespraken we de vragenlijst. Daaruit bleek onder andere dat de chat moet blijven bestaan wanneer je de pagina ververst. Mark had ook een schets gemaakt van hoe de AI en de data te werk gaan.

<img src="./media/mark-1.jpg" width="700px" alt="Mark 1">

Nadat we de vragen hadden beantwoord, hebben we het ontwerp en de code laten zien. Ze vonden het een leuk ontwerp, maar vroegen zich af of de robot niet te veel afleidt. Ook wilden ze weten hoe de AI zich zal gedragen. Wordt de AI vriendelijk of sarcastisch? Dat is ook iets waar we naar moeten kijken. Het hele gesprek is uitgetypt en te vinden [op deze link](https://github.com/maxstrikkers/OBA/wiki/22%E2%80%905%E2%80%9024).

Met de opdrachtgever hebben we een to-dolijst gemaakt voor de komende week:

**Todo**

* Maandag prototype / design doorsturen
* Woensdag Prompting / Werkende prototype type sense / lokale installatie.

## Week 3
### Design
Op maandag hebben we (Xiao Nan) een nieuw ontwerp opgeleverd. Hierbij zijn de chat en de zoekresultaten horizontaal gerangschikt op de desktop.

<img src="./media/v3-1.png" width="700px" alt="V 3">

Voor mobiel hadden we twee versies. In de eerste versie zijn de chat en de zoekresultaten gescheiden, terwijl in de tweede versie de resultaten onder de chat staan.

<img src="./media/v3-2.png" width="700px" alt="V 3">

Deze designs hadden wij via de mail gestuurd en kregen wij feedback met: 

Dank voor jullie werk! Het ziet er al heel goed vormgegeven uit. Nog wel de volgende kanttekening: ik vind de functies nu nog heel gescheiden in de designkeuzes, er is een 'vlak' chat en een 'vlak' resultaten. Hoe kunnen jullie die laten versmelten? En hoe laat je de resultaten dan ook een rol spelen in de beleving van de pagina? Dit design werkt en is klassiek in de basis, maar probeer nog dat out of the box, naar die integratie tussen conversatie, filter en resultaat te krijgen. Zie ook een van die gegenereerde voorbeelden van jullie waarbij er niet echt een chatbox is maar eerder losse fragmenten.

Met de nieuwe feedback hadden we dit design opnieuw gestuurd:

<img src="./media/v4-1.png" width="700px" alt="V 4">

Hierbij is de zoekbalk bovenaan geplaatst, terwijl de chat links en de resultaten rechts staan. Door de zoekbalk bovenaan te plaatsen, vormt het geheel meer een samenhangend geheel.

Hierbij heb ik veel gewerkt in Figma. Ik heb gelet op pixel perfect en een cleanere vormgeving. Ik had meerdere versies gemaakt waaruit wij als team konden kiezen om naar Mark te sturen. 

Zie [Figma file](https://www.figma.com/design/ZVejF4r3RXHE5GC991h7GQ/Oba?node-id=0%3A1&t=y0rKJeG9YPvybKWo-1)

<img src="./media/designs-versions.png" width="700px" alt="Design versions">

### Chtatbot JS
In de vorige week en deze week begon Max met het bouwen van de chatbot om data mee te geven van de gebruiker. 

### 3e meeting
Met de opdrachtgever hebben we gesproken over het design. Hij vond de versie van maandag, die voor de tweede keer werd gestuurd, nog niet helemaal naar wens. Hij legde duidelijker uit wat hij wilde in het design. Op dat moment hadden we een apart filtermenu. Hij wil graag dat het filtermenu in de chat wordt getoond. Nu we dat duidelijk begrijpen, heeft Stef een design gemaakt voor de opdrachtgever, waarop we meteen feedback hebben ontvangen. Hij vond het design goed en gaan hierop verder.

Wat wij als team irritant vinden aan de afgelopen weken is dat wij 3 verschillende designs hebben gemaakt, daarna gebouwd. Wij vinden dat we te lang bezig zijn met het design op deze manier. Eerste versie is niet goed, 2e versie is niet goed 3e versie is niet goed maar wat blijkt, het wordt het tweede design maar dan eventjes anders. Dan denk ik ook van bruh.

<img src="./media/v5-1.png" width="700px" alt="V 5">

**Type sense**

Met de opdrachtgever hebben we de verbinding tussen onze website en hun Type Sense-cloud tot stand gebracht. We hebben van Mark de Type Sense-key gekregen, samen met het Chat GPT-model-ID en hun Type Sense-URL. De endpoints zijn operationeel en we kunnen gegevens ophalen uit hun Type Sense-database. Bovendien ontvangen we een door ChatGPT gegenereerd antwoord terug.

## Week 4
### Testen
Op de eerste dag hadden we een gesprek met onze coach, Tamara, om te bespreken waar we staan en wat onze volgende stappen zijn. Hoewel de interface klaar is, is het design nog niet 100% goedgekeurd. Een van de vragen waar we nog over moeten beslissen is of we apart gaan filteren of dat we het filteren via de chatbot laten verlopen. Hoewel de opdrachtgever dit graag wil, zijn wij van mening dat dit geen goede oplossing is. Tamara heeft voorgesteld om een A/B-test uit te voeren met de gebruikers om te zien welke aanpak het beste werkt. Hiervoor hebben we een vragenlijst opgesteld voor het testen. We moeten nog beslissen wanneer we deze test gaan uitvoeren.

Vragen lijst voor de gebruiker om te testen:

- Intro praatje
- Hoe zou je beginnen als je een boek zou moeten zoeken? (Ga je gelijk typen of iets anders?)
- Wat zou je in de search bar intypen?
- Als je op de filter knop klikt, wat denk je dat er dan gebeurt? 
- Klik maar op de filter knop. 
- Als je de search bar hebt gebruikt denk je dat je verder gaat typen met de chat bot om het perfecte boek te vinden of denk je, ik ga zelfstandig filteren?
- De interface denk je dat dit duidelijk genoeg is of heb je meer input nodig? Zijn er dingen wat je mist of zijn er dingen overbodig?

### Werkende zoekfunctie
We hebben er voor gezorgd dat alle data die we terugkrijgen van AI ingeladen wordt in de chatbot op de pagina. Tot nu toe hebben wij dit: 

<img src="./media/result-1.png" width="700px" alt="Result 1">

Je kan titel intypen, je krijgt reactie terug van Chat gpt en de boeken worden getoond. Nut nog alleen met title. 

### Resultaten animatie
Als je voor het eerst op de pagina komt, zijn er nog geen resultaten beschikbaar. Daarom heb ik met Max een leegstaatstekst toegevoegd aan de pagina. Ook hebben we een animatie toegevoegd aan de boekenplaceholders voor het geval de gebruiker iets typt en moet wachten op de resultaten.

<img src="./media/result-2.png" width="700px" alt="Result 2">
<img src="./media/result-3.png" width="700px" alt="Result 3">

De 3 puntjes waren eerst zwart en klein. Ik had die verandert naar kleur rood en groter gemaakt. 

```js
function placeholderResults() {
    document.querySelector(".empty-state").classList.add("hidden");

    document.getElementById("results-section").innerHTML = `
        <article class="placeholder-loading-img"></article>
        <article class="placeholder-loading-img"></article>
        <article class="placeholder-loading-img"></article>
        <article class="placeholder-loading-img"></article>
        <article class="placeholder-loading-img"></article>
        <p class="placeholder-loading-p">Ik ben bezig met zoeken. Een momentje alsjeblieft...</p>
    `;
}
```
Wanneer de gebruiker iets gaat typen in de search dan wordt de empty state verborgen en komt result-section tevoorschijn met placeholder images met een animatie er op. 

```js
chatbot.searchForm.addEventListener("submit", function (event) {
    event.preventDefault();
    const data = {};

    createTempBubbles(chatbot.searchForm, data);
    showTypingBubble();

    placeholderResults()

    // Verzamelen van bestaande chatbubbels
    const bubbles = document.querySelectorAll(".bubble");
    let bubbleData = [];
    bubbles.forEach((bubble) => {
        const isRight = bubble.classList.contains("right");
        const isLeft = bubble.classList.contains("left");
        if (isRight || isLeft) {
            bubbleData.push({
                content: bubble.innerText,
                class: isRight ? "right" : "left",
            });
        }
    });

    data.bubbles = bubbleData;
    const url = this.action;

    submitFormData(url, data);
});
```
Functie wordt onder showTypingBubble weergegeven omdat het gene wat je in de search typt moet worden getoond op het scherm. De data wordt dan opgehaald en dan moet de animatie afspelen totdat er data is en dan wordt de animatie uit gezet. 

Max heeft mij geholpen om dit werkend te krijgen. Hij legde uitgebreid de code uit van wat het nou doet en legde uit waar de functie nou precies geplaatst moet worden. placeholderResults hadden wij eerst op een andere plek gezet waardoor het niet werkte. Maar door puzzelen kwamen we er wel uit. 

### 4e meeting
Tijdens de meeting deze week bespraken we hoe we de prompt voor de AI kunnen verbeteren. Een collega van Marc gaf aan dat het beter is om meerdere AI's met specifieke taken te gebruiken dan één AI met prompts.

Marc heeft ons een nieuwe model-ID gegeven waarmee onze AI beter presteert en andere instellingen heeft dan het vorige model.

Verder hebben we het gehad over het design, waarbij Stef conclusies deelde uit een gebruikerstest, zoals:

- Gebruikers willen een uitgeklapte Filter menu
- Search bar moet boven
- Nieuwe chat knop is niet duidelijk genoeg. 

We hadden ook andere designs laten zien voor een detail page. Nu hebben wij nieuwe designs gemaakt om mee verder te gaan.

Van het gesprek zijn er [notities](https://github.com/maxstrikkers/OBA/wiki/06%E2%80%906%E2%80%9024) gemaakt. 

## Week 5
### Responsive
Deze week was ik bezig met er voor zorgen dat het prototype ook responsive is. 

<img src="./media/result-4.png" width="300px" alt="Result 4">

Ik heb in de CSS file een nieuwe file aangemaakt: breakpoints waarbij ik alles daar in doe. 

<img src="./media/breakpoints.png" width="300px" alt="Breakpoints">

### Toegankelijkheid
Ook ben ik bezig geweest met het toevoegen van toegankelijkheid. Ik heb titels toegevoegd bij alle sections. Titels die niet moeten worden laten zien heb ik een visually-hidden class gegeven. Ook zijn er op alle buttons en nodige plaatjes aria-labels toegevoegd. Je kan het prototype gebruiken met tab. 

<img src="./media/toegankelijkheid.png" width="700px" alt="Toegankelijkheid">

### 5e meeting
Op woensdag zouden wij een 5e meeting hebben maar dat ging niet door. Dat wordt verplaatst naar vrijdag. Mark had feedback gegeven van de live omgeving op [OnRender](https://oba-8foi.onrender.com/).

Deze feedback is feedback aan de code. Dit soort dingen bijvoorbeeld het loggen hebben wij de afgelopen weken helemaal niet gehoord en nu opeens komt hij hier mee. Dit zijn soort dingen wat goed was als we niet zo lang op het design hebben gezeten. 

Tijdens de meeting op vrijdag hebben we ervoor gezorgd dat de link naar de boekdetails correct functioneert. We hebben ook besproken hoe we kunnen voorkomen dat dubbele boeken worden getoond. Max zal ervoor zorgen dat boeken met dezelfde PPNS niet in de resultaten worden weergegeven. Daarnaast zijn er enkele stijlpunten besproken, zoals het aanpassen van de header en het wijzigen van de kleur rood naar paars.

<img src="./media/feedback-1.png" width="700px" alt="Feedback 1">
<img src="./media/feedback-2.png" width="700px" alt="Feedback 2">

Nu hebben wij een lijstje gemaakt van de dingen die wij gaan doen:

<img src="./media/todo.jpeg" width="700px" alt="To do">

### Leesniveau
<img src="./media/filters.png" width="300px" alt="Filters">

Max kwam met feedback: In het filteren hebben wij nu leesniveau's: A, B, C etc. Maar wat betekend dat nu eigenlijk? 

Ik ging googlen om te kijken naar die vraag. Ik kwam er op uit dat het leesnivau's zijn op leeftijden:

- A: Tot 9 jaar.
- B: Van 9 tot 12 jaar.
- C: Voor 12 jaar en ouder.
- D: Voor 15 jaar en ouder.

Maar onze filters hebben ook: Leeftijden met:

- 12 +
- 16 +
- 18 +

Al deze filters zijn filters die de opdrachtgever in het prototype wilt hebben. Wij als team gingen met elkaar sparren: Is dit nu niet dubbel? 

## Week 6
In week 6 hebben we de laatste aanpassingen toegevoegd van vorige week.

<img src="./media/v6.png" width="700px" alt="V6">

- Kleur rood > paars
- Feedback moment
- Chat history fixen
- (Filters werkend krijgen)

