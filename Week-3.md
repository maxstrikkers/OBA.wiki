# Design
Op maandag hebben wij een nieuw design opgeleverd. Hierbij is de chat en de resultaten horizontaal op de desktop. 

<img src="./media/v3-1.png" width="700px" alt="V 3">

Voor mobiel hadden wij 2 versies. Chat en resultaten zijn gescheiden en een versie waarbij de resultaten onder de chat komt.

<img src="./media/v3-2.png" width="700px" alt="V 3">

Deze designs hadden wij via de mail gestuurd en kregen wij feedback met: 

Dank voor jullie werk! Het ziet er al heel goed vormgegeven uit. Nog wel de volgende kanttekening: ik vind de functies nu nog heel gescheiden in de designkeuzes er is een 'vlak' chat en een 'vlak' resultaten. Hoe kunnen jullie die laten versmelten? En hoe laat je de resultaten dan ook een rol spelen in de beleving van de pagina? Dit design werkt en is klassiek in de basis, maar probeer nog dat out of the box, naar die integratie tussen conversatie, filter en resultaat te krijgen. zie ook een van die gegenereerde voorbeelden van jullie waarbij er niet echt een chatbox is maar eerder losse fragmenenten.

Met de nieuwe feedback hadden we dit design opnieuw gestuurd:

<img src="./media/v4-1.png" width="700px" alt="V 4">

Hierbij is de zoekbalk bovenaan, de chat staat links en resultaten rechts. Aan de top is de zoekbalk om het meer 1 geheel te maken.

# Liquid
In onze template enging gebruikten wij eerst EJS. Wij hadden besloten om over te stappen naar Liquid omdat EJS veroudert is en er worden niet meer updates uitgevoerd. 

# Chatbot JS
In de vorige week en deze week begonnen we met het bouwen van de chatbot om data mee te geven van de gebruiker. Tot nu toe hebben wij dit:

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

Deze code doet het volgende:

- Het onderschept de verzending van specifieke formulieren (suggested-form en search-form).
- Het voorkomt de standaard submit-actie om aangepaste verwerking mogelijk te maken.
- Het verzamelt extra gegevens van elementen met de klasse bubble op de pagina.
- Het verzamelt de formuliergegevens en voegt de extra gegevens toe.
- Het stuurt deze gecombineerde gegevens via een POST-request naar de server.
- Het gebruikt de respons van de server om de chatbot bij te werken zonder de hele pagina te herladen.

# 3e meeting
Met de opdrachtgever hadden wij gepraat over het design. Hij vond de versie van maandag die voor de 2e keer werd gestuurd nog niet helemaal. Hij legde duidelijker uit wat hij wilde in het design. Op dit moment hadden wij een apart filter menu. Hij wilt graag dat het filter menu in de chat wordt getoond. Nu dat wij dat duidelijk begrijpen had Stef een design gemaakt bij de opdrachtgever waardoor wij meteen feedback konden ontvangen. Hij vond het design goed en gaan hierop verder.

<img src="./media/v5-1.png" width="700px" alt="V 5">

## Type sense
Met de opdrachtgever hebben wij verbinding tussen onze website en hun Type Sense cloud gelegd. Wij hebben van Mark de Type Sense key gekregen. Samen met de Chat GPT-model id. en hun Type Sense url. De end points zijn werkend. En we kunnen data ophalen van uit hun type sense database. Ook krijgen wij een door ChatGPT gegenereerd antwoord terug. 

