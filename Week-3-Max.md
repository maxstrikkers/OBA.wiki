In deze week ben ik bezig geweest met het verbinden van Typesense en ervoor zorgen dat er resultaten zouden komen als je iets zou typen. Ook heb ik het verwerken van de chatbot om moeten zetten naar client-server communicatie, zodat we de input van de user kunnen gebruiken om tot een zoekopdracht te komen.

Daarnaast heb ik een typing bubble gemaakt, zodat het voor de gebruiker lijkt alsof de chatbot aan het typen is en niet zonder input wacht. Dit heb ik als volgt gedaan:

```js
// Functie om een typende indicatie te tonen
function showTypingBubble() {
    const typingBubble = document.createElement('div');
    typingBubble.className = 'bubble typing';
    // Maakt de searchbar en de suggested knoppen disabled als de bot aan het typen is
    document.getElementById('search-bar').disabled = true;
    document.querySelector('.search-form').classList.add("disabled");

    Array.from(document.getElementsByClassName('chat-button-grid')[0].children).forEach(button => {
        button.disabled = true;
    });

    // Voeg de SVG rechtstreeks toe aan de typingBubble
    typingBubble.innerHTML = `
        <svg xmlns="http://www.w3.org/2000/svg" width="1.5em" height="1.5em" viewBox="0 0 24 24">
            <circle cx="4" cy="12" r="3" fill="#E61C24">
                <animate id="svgSpinners3DotsBounce0" attributeName="cy" begin="0;svgSpinners3DotsBounce1.end+0.25s" calcMode="spline" dur="0.6s" keySplines=".33,.66,.66,1;.33,0,.66,.33" values="12;6;12" />
            </circle>
            <circle cx="12" cy="12" r="3" fill="#E61C24">
                <animate attributeName="cy" begin="svgSpinners3DotsBounce0.begin+0.1s" calcMode="spline" dur="0.6s" keySplines=".33,.66,.66,1;.33,0,.66,.33" values="12;6;12" />
            </circle>
            <circle cx="20" cy="12" r="3" fill="#E61C24">
                <animate id="svgSpinners3DotsBounce1" attributeName="cy" begin="svgSpinners3DotsBounce0.begin+0.2s" calcMode="spline" dur="0.6s" keySplines=".33,.66,.66,1;.33,0,.66,.33" values="12;6;12" />
            </circle>
        </svg>
    `;

    const chatbotMain = document.getElementById('chatbot-main');
    chatbotMain.appendChild(typingBubble);

    // Verwijder de typende indicatie na een bepaalde tijd en zet de buttons samen met search bar weer op enabled
    const timeout = setTimeout(() => {
        document.getElementById('search-bar').disabled = false;
        document.querySelector('.search-form').classList.remove("disabled");
        Array.from(document.getElementsByClassName('chat-button-grid')[0].children).forEach(button => {
            button.disabled = false;
        });
        if (chatCleared) {
            chatCleared = false;
            return;
        }
        typingBubble.remove();
    }, 1500);

    timeouts.push(timeout); // Voeg de timeout toe aan de array

    return typingBubble;
}

```js
### Uitleg van de code:

Deze functie creëert een typende indicatie (typing bubble) die verschijnt wanneer de chatbot aan het typen is en verwijdert deze na een korte tijd.

**showTypingBubble:** Deze functie maakt een nieuwe div-element aan met de class "bubble typing". Dit element fungeert als de typende indicatie.
**Disable Elements:** Wanneer de typende indicatie verschijnt, worden de zoekbalk en de knoppen gedeactiveerd, zodat de gebruiker geen invoer kan geven terwijl de chatbot aan het typen is.
**SVG Animatie:** De typende indicatie bevat een SVG-animatie die drie bewegende stippen toont om aan te geven dat de chatbot aan het typen is.
**Append Typing Bubble:** De typende indicatie wordt toegevoegd aan het hoofdchatvenster.
**Timeout:** Na 1,5 seconde wordt de typende indicatie verwijderd en worden de zoekbalk en de knoppen weer geactiveerd. Als de chat is gewist, wordt de typende indicatie niet opnieuw toegevoegd.

Deze aanpak zorgt voor een gebruiksvriendelijke ervaring door de gebruiker te laten weten dat de chatbot aan het verwerken is.

Daarnaast heb ik een functie toegevoegd om welkomsberichten weer te geven wanneer de chatbot wordt geopend:
```js
// Functie om welkomsberichten weer te geven
function showWelcomeMessage() {
    let delay = 0;
    const welcomeMessages = [
        'Welkom bij de zoekassistent van de OBA. Begin door uw zoekopdracht onderaan het scherm te typen.',
        // 'Tip: Je kunt ook boven in een knop aanklikken!'
    ];

    welcomeMessages.forEach(message => {
        const timeout = setTimeout(() => {
            if (chatCleared) {
                chatCleared = false;
                return;
            }
            const typingBubble = showTypingBubble();
            const innerTimeout = setTimeout(() => {
                if (chatCleared) {
                    chatCleared = false;
                    return;
                }
                const bubble = createBubble(message, 'left');
                document.getElementById('chatbot-main').appendChild(bubble);
            }, 1500);
            timeouts.push(innerTimeout); // Voeg de inner timeout toe aan de array
        }, delay);
        timeouts.push(timeout); // Voeg de timeout toe aan de array
        delay += 2000;
    });
}

```
### Uitleg van de code:

Deze functie zorgt ervoor dat de chatbot een reeks welkomsberichten weergeeft wanneer deze wordt geopend.

**showWelcomeMessage:** Deze functie toont welkomsberichten met een bepaalde vertraging.

**Initial Delay:** De vertraging tussen de berichten wordt ingesteld met een initiële waarde van 0.

**Array van Berichten:** Een array van welkomsberichten wordt gedefinieerd.

**Timeout voor Typing Bubble:** Voor elk bericht wordt een timeout ingesteld om eerst een typende indicatie te tonen.

**Create Bubble:** Na de typende indicatie wordt het daadwerkelijke bericht als een chatbubbel weergegeven.

**Timeout Array:** Alle timeouts worden toegevoegd aan een array, zodat ze later kunnen worden beheerd.


Deze functie verbetert de gebruikerservaring door de gebruiker te verwelkomen en duidelijk te maken hoe de chatbot gebruikt kan worden.

Daarnaast heb ik een functie toegevoegd om welkomsberichten weer te geven wanneer de chatbot wordt geopend:
```js
// Functie om welkomsberichten weer te geven
function showWelcomeMessage() {
    let delay = 0;
    const welcomeMessages = [
        'Welkom bij de zoekassistent van de OBA. Begin door uw zoekopdracht onderaan het scherm te typen.',
        // 'Tip: Je kunt ook boven in een knop aanklikken!'
    ];

    welcomeMessages.forEach(message => {
        const timeout = setTimeout(() => {
            if (chatCleared) {
                chatCleared = false;
                return;
            }
            const typingBubble = showTypingBubble();
            const innerTimeout = setTimeout(() => {
                if (chatCleared) {
                    chatCleared = false;
                    return;
                }
                const bubble = createBubble(message, 'left');
                document.getElementById('chatbot-main').appendChild(bubble);
            }, 1500);
            timeouts.push(innerTimeout); // Voeg de inner timeout toe aan de array
        }, delay);
        timeouts.push(timeout); // Voeg de timeout toe aan de array
        delay += 2000;
    });
}
```

### Uitleg van de code:

Deze functie zorgt ervoor dat de chatbot een reeks welkomsberichten weergeeft wanneer deze wordt geopend.

**showWelcomeMessage:** Deze functie toont welkomsberichten met een bepaalde vertraging.

**Initial Delay:** De vertraging tussen de berichten wordt ingesteld met een initiële waarde van 0.

**Array van Berichten:** Een array van welkomsberichten wordt gedefinieerd.

**Timeout voor Typing Bubble:* Voor elk bericht wordt een timeout ingesteld om eerst een typende indicatie te tonen.

**Create Bubble:** Na de typende indicatie wordt het daadwerkelijke bericht als een chatbubbel weergegeven.

**Timeout Array:** Alle timeouts worden toegevoegd aan een array, zodat ze later kunnen worden beheerd.