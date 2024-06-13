# Week 1

## Introductie

Op de eerste dag hebben we gezamenlijk een vragenlijst samengesteld voor onze opdrachtgever. We hadden met Mark Vos, onze contactpersoon, afgesproken om op 14 mei 2024 in het OBA-gebouw naast Amsterdam Centraal te ontmoeten.

Tijdens deze ontmoeting besprak hij de opdracht in detail. Er is zowel een opname als een uitgeschreven versie van dit gesprek beschikbaar.

## Verwachtingen:

Onze opdracht bestaat uit het ontwikkelen van een omgeving waarin gebruikers in natuurlijke taal zoekopdrachten kunnen invoeren. De zoekmachine moet relevante gegevens teruggeven via conversatie en traditionele filtermethoden. Het is belangrijk dat de zoekfunctionaliteit zowel AI-gestuurd als filter gebaseerd is. Daarnaast moet de zoekervaring als geheel aantrekkelijk en meeslepend zijn.

## Schetsen

De volgende dag hebben wij met het team gebrainstormd over verschillende ontwerpideeën en meerdere schetsen gemaakt.

We hebben afgesproken om deze week verder te werken aan de uitwerking van deze schetsen. Volgende week willen we verschillende uitgewerkte concepten in Figma aan Mark presenteren om te evalueren welke het beste werkt.
![eersteSchetsen](https://github.com/maxstrikkers/OBA/assets/91324635/d34f2395-b0d5-4543-bf55-e3f6fbc19d0f)
![eersteSchetsen2](https://github.com/maxstrikkers/OBA/assets/91324635/207bef78-1e37-4ce7-8963-ce6d95e33bd2)


## Ontwerp

Op basis van de schetsen zijn we begonnen met het maken van wireframes. Twee verschillende versies zijn ontwikkeld.

## Versie 1:

De eerste versie heeft een gesplitst scherm waarbij de chat en de zoekresultaten apart worden weergegeven. De tweede versie heeft de chat als een pop-up venster.
![v1-1](https://github.com/maxstrikkers/OBA/assets/91324635/718e3f52-9c11-4f81-bb54-679f17a33f44)
![v1-1](https://github.com/maxstrikkers/OBA/assets/91324635/2cb65c94-417e-4b3a-b9e0-b7bac2520874)

Versie 2:

Bij het verder ontwikkelen van onze ideeën, hebben we besloten een robot aan het design toe te voegen. Deze robot is bedoeld om de gebruiker een persoonlijkere interactie te bieden. We hebben zowel een desktop- als een mobiele versie van dit ontwerp gemaakt.
<img width="889" alt="v2-2" src="https://github.com/maxstrikkers/OBA/assets/91324635/654d3cb4-84b9-4205-8d6c-ab107b48aadb">
<img width="535" alt="v2-1" src="https://github.com/maxstrikkers/OBA/assets/91324635/60d16c08-c1a5-4804-820c-f20c3081e0d5">
<img width="535" alt="v2-1-1" src="https://github.com/maxstrikkers/OBA/assets/91324635/d52db532-327b-4200-860a-967dc6ad3e3f">


# Week 2
## Statische HTML

We zijn begonnen door met het team samen te bepalen hoe wij onze HTML en CSS zouden indelen. We hebben ervoor gekozen om de titels in camelCase te schrijven en om elk item, zoals de chatbot, resultaten en header, in een apart component te plaatsen. Ook hebben we een apart CSS-bestand voor elke partial gemaakt om de code zo overzichtelijk mogelijk te houden.

Na het opstellen van deze structuur zijn we begonnen met het opzetten van de Node.js-omgeving. We hebben de benodigde packages geïnstalleerd, waaronder Express voor het opzetten van de server en EJS als template engine voor het genereren van HTML. Vervolgens hebben we de routes gedefinieerd om de verschillende componenten van de website te bedienen.

<img width="312" alt="code-1" src="https://github.com/maxstrikkers/OBA/assets/91324635/f5df3327-8fd1-4491-91c1-c336fef85ed6">

## Code Implementatie
Wij wilden voor de tweede meeting een proof of concept laten zien aan de opdrachtgever. Daarom hebben wij op basis van onze schetsen een design gemaakt in HTML en dit vervolgens gevuld met demoresultaten. Op dit moment had ik ervoor gezorgd dat de chats die de gebruiker invulde, getoond werden in de chatbot zelf.

```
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
![code-2](https://github.com/maxstrikkers/OBA/assets/91324635/4c1412c1-32c0-4363-b2b4-751ea91b4993)

## Tweede Meeting

Elke woensdag hebben we een vergadering met de opdrachtgever. Deze week hebben we de vragenlijst besproken. Hieruit bleek onder andere dat de chatfunctie moet blijven bestaan wanneer de pagina wordt ververst. Mark had ook een schets gemaakt van hoe de AI en de data zouden moeten functioneren.

Bespreking Ontwerp en Code

Na het beantwoorden van de vragen hebben we ons ontwerp en de code gepresenteerd. Ze vonden het ontwerp leuk, maar hadden vragen over de robot en of deze niet te veel zou afleiden. Daarnaast wilden ze weten hoe de AI zich zal gedragen; moet de AI vriendelijk zijn of juist sarcastisch? Dit is iets waar we verder naar moeten kijken. Het hele gesprek is uitgeschreven en te vinden via deze link.