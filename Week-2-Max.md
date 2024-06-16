# Week 2
## Statische HTML

We zijn begonnen door met het team samen te bepalen hoe wij onze HTML en CSS zouden indelen. We hebben ervoor gekozen om de titels in camelCase te schrijven en om elk item, zoals de chatbot, resultaten en header, in een apart component te plaatsen. Ook hebben we een apart CSS-bestand voor elke partial gemaakt om de code zo overzichtelijk mogelijk te houden.

Na het opstellen van deze structuur zijn we begonnen met het opzetten van de Node.js-omgeving. We hebben de benodigde packages geïnstalleerd, waaronder Express voor het opzetten van de server en EJS als template engine voor het genereren van HTML. Vervolgens hebben we de routes gedefinieerd om de verschillende componenten van de website te bedienen.

<img width="312" alt="code-1" src="https://github.com/maxstrikkers/OBA/assets/91324635/f5df3327-8fd1-4491-91c1-c336fef85ed6">

## Code Implementatie
Wij wilden voor de tweede meeting een proof of concept laten zien aan de opdrachtgever. Daarom hebben wij op basis van onze schetsen een design gemaakt in HTML en dit vervolgens gevuld met demoresultaten. Op dit moment had ik ervoor gezorgd dat de chats die de gebruiker invulde, getoond werden in de chatbot zelf.

```js
function addChatBubble(text, side) {
    const chat = document.getElementById('chatbotMain');
    const newBubble = document.createElement("div");
    newBubble.className = `bubble ${side}`;
    newBubble.innerHTML = text;
    chat.appendChild(newBubble);
}

document.addEventListener("DOMContentLoaded", function() {
    const buttonGrid = document.querySelector(".chatButtonGrid");
    const buttons = buttonGrid.querySelectorAll("button");
    const chatbotMain = document.getElementById('chatbotMain');

    buttons.forEach(button => {
        button.addEventListener("click", function(event) {
            event.preventDefault();

            const buttonGridHeight = buttonGrid.offsetHeight;
            document.querySelector(".chatButtonGrid").classList.add('hidden');
            
            // Add the height of the buttonGrid to chatbotMain
            chatbotMain.style.height = (chatbotMain.offsetHeight + buttonGridHeight) + 'px';

            console.log(button.value);
            addChatBubble(button.value, "right");
        });
    });

    const searchForm = document.querySelector(".searchForm");
    const searchInput = searchForm.querySelector("input");

    searchForm.addEventListener("submit", function(event) {
        event.preventDefault();
        console.log(searchInput.value);
        addChatBubble(searchInput.value, "right");
        searchInput.value = "";
    });

    searchInput.addEventListener("keydown", function(event) {
        if (event.key === "Enter") {
            event.preventDefault();
            if (searchInput.value) {
                console.log(searchInput.value);
                addChatBubble(searchInput.value, "right");
                searchInput.value = "";
            }
        }
    });
});
```

**addChatBubble:** Deze functie voegt een nieuwe chatbubbel toe aan het chatvenster. Het accepteert tekst en een zijde (links of rechts) als parameters.

**DOMContentLoaded:** Dit evenement zorgt ervoor dat de code pas wordt uitgevoerd nadat de volledige HTML-pagina is geladen.

**Button Click Events:** Voor elke knop in de chatButtonGrid worden click events ingesteld. Wanneer een knop wordt ingedrukt, wordt de waarde van de knop als een chatbubbel weergegeven en wordt de hoogte van het chatvenster aangepast.

**Form Submit Event:** Dit event luistert naar het verzenden van het zoekformulier. Bij het indienen van het formulier wordt de ingevoerde tekst als een chatbubbel weergegeven.

**Enter Key Event:** Dit luistert naar de Enter-toets in het zoekinvoerveld. Wanneer Enter wordt ingedrukt, wordt de ingevoerde tekst als een chatbubbel weergegeven.

![code-2](https://github.com/maxstrikkers/OBA/assets/91324635/4c1412c1-32c0-4363-b2b4-751ea91b4993)

## Tweede Meeting
Tijdens de tweede meeting met de opdrachtgever hebben wij besproken hoe het ophalen van de data eruit zou zien en vooral wat zijn visie was over het design van de chatbot. Hier bleek nog een hoop niet naar wens te zijn. Wij hadden bijvoorbeeld een bot bedacht, genaamd "Bieb Bot", die de gebruiker zou helpen met het zoeken naar boeken. Echter, Mark vond deze te afleidend en wilde toch dat het minder een chat zou worden, maar meer een zoekbalk en chat in één.

Ik ben zelf het meest bezig geweest met het opzetten van de Typesense-verbinding. Mark had een schets gemaakt van hoe de verbinding met Typesense eruit zou zien.
![mark-1](https://github.com/maxstrikkers/OBA/assets/91324635/eec91c25-1ad2-48e5-9e8b-070cfd09d7e5)
