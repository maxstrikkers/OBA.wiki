# Testen
Op de eerste dag hadden we een gesprek met onze coach, Tamara, om te bespreken waar we staan en wat onze volgende stappen zijn. Hoewel de interface klaar is, is het design nog niet 100% goedgekeurd. Een van de vragen waar we nog over moeten beslissen is of we apart gaan filteren of dat we het filteren via de chatbot laten verlopen. Hoewel de opdrachtgever dit graag wil, zijn wij van mening dat dit geen goede oplossing is. Tamara heeft voorgesteld om een A/B-test uit te voeren met de gebruikers om te zien welke aanpak het beste werkt. Hiervoor hebben we een vragenlijst opgesteld voor het testen, die te vinden is via deze [link](https://github.com/maxstrikkers/OBA/wiki/User-test-vragenlijst). We moeten nog beslissen wanneer we deze test gaan uitvoeren.

# Werkende zoekfunctie
We hebben er voor gezorgd dat alle data die we terugkrijgen van AI ingeladen wordt in de chatbot op de pagina. Tot nu toe hebben wij dit: 

<img src="./media/result-1.png" width="700px" alt="Result 1">

Je kan titel intypen, je krijgt reactie terug van Chat gpt en de boeken worden getoond. Nut nog alleen met title. 

```js
document.querySelectorAll('form.suggested-form, form.search-form').forEach(form => {
    form.addEventListener('submit', function(event) {
        event.preventDefault();
        const data = {};

        if (form.classList.contains('suggested-form')) {
            const formData = event.submitter.value;
            data['query'] = formData;
        } else if (form.classList.contains('search-form')) {
            const formData = new FormData(this);
            formData.forEach((value, key) => {
                data[key] = value;
            });

            const chatbotMain = document.getElementById('chatbot-main');
            const bubble = document.createElement('div');
            bubble.className = `right temporaryBubble`;
            bubble.innerHTML = `<p>${document.getElementById('search-bar').value}</p>`;
            chatbotMain.appendChild(bubble);
            document.getElementById('search-bar').value = '';
        }

        // Verzamelen van bestaande chatbubbels
        const bubbles = document.querySelectorAll('.bubble');
        let bubbleData = [];
        bubbles.forEach(bubble => {
            const isRight = bubble.classList.contains('right');
            const isLeft = bubble.classList.contains('left');
            if (isRight || isLeft) {
                bubbleData.push({
                    content: bubble.innerText,
                    class: isRight ? 'right' : 'left'
                });
            }
        });

        data.bubbles = bubbleData;
        const url = this.action;

        // Versturen van de gegevens via een fetch-aanroep
        fetch(url, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify(data)
        })
        .then(response => response.json())
        .then(data => {
            const existingChats = document.querySelectorAll('.bubble');
            existingChats.forEach(chat => {
                chat.remove();
            })
            const messageData = data.messages
            messageData.forEach(message => {
                const chatbotMain = document.getElementById('chatbot-main');
                const bubble = document.createElement('div');
                bubble.className = `bubble ${message.class}`;
                bubble.innerHTML = `<p>${message.content}</p>`;
                chatbotMain.appendChild(bubble);
            });
            const temporaryElements = document.querySelectorAll('.temporaryBubble');
            temporaryElements.forEach(element => {
                element.remove();
            });
            scrollToBottom('chatbot-main');
        })
        .catch(error => console.error('Error:', error));

        document.getElementById('suggested-form').classList.add('hidden');
    });
});
```

De code doet het volgende:

- Voegt submit-event listeners toe aan suggested-form en search-form formulieren.
- Voorkomt standaard submit-gedrag.
- Voor suggested-form: Verzamelt submit-knop waarde in data.query.
- Voor search-form: Verzamelt formuliergegevens en maakt tijdelijke chatbubbel.
- Verzamelt bestaande chatbubbels en voegt deze toe aan data.bubbles.
- Stuurt gegevens als JSON naar de server via fetch-aanroep.
- Verwerkt serverrespons: vervangt chatbubbels en verwijdert tijdelijke elementen.
- Verbergt het suggested-form formulier.

```js
app.post('/search', async function(req, res) {  
  let conversation = req.body.bubbles;
  const message = {
    content: req.body.query,
    class: 'right'
  };
  conversation.push(message);

  const chatResult = await searchTypesense(message.content);
  
  const answerMessage = {
    content: chatResult.conversation.answer,
    class: 'left'
  };
  conversation.push(answerMessage);
  
  console.log(chatResult.conversation.answer);
  res.json({messages: conversation, results: 'test'});
});
```

Deze code doet het volgende:
- Verzamelt de huidige chatbubbels en de nieuwe query uit de request body.
- Voegt de query toe aan de conversatie als een nieuw bericht.
- Voert een zoekopdracht uit met de query.
- Voegt het antwoord van de zoekopdracht toe aan de conversatie.
- Logt het antwoord en stuurt de bijgewerkte conversatie terug naar de client.

# Resultaten
Als je voor het eerst op de pagina komt, zijn er nog geen resultaten beschikbaar. Daarom hebben we een leegstaatstekst toegevoegd aan de pagina. Ook hebben we een animatie toegevoegd aan de boekenplaceholders voor het geval de gebruiker iets typt en moet wachten op de resultaten.

<img src="./media/result-2.png" width="700px" alt="Result 2">
<img src="./media/result-3.png" width="700px" alt="Result 3">

# 4e meeting
Tijdens de meeting deze week bespraken we hoe we de prompt voor de AI kunnen verbeteren. Een collega van Marc gaf aan dat het beter is om meerdere AI's met specifieke taken te gebruiken dan één AI met prompts.

Marc heeft ons een nieuwe model-ID gegeven waarmee onze AI beter presteert en andere instellingen heeft dan het vorige model.

Verder hebben we het gehad over het design, waarbij Stef conclusies deelde uit een gebruikerstest, zoals:

- Gebruikers willen een uitgeklapte Filter menu
- Search bar moet boven
- Nieuwe chat knop is niet duidelijk genoeg. 

We hadden ook andere designs laten zien voor een detail page. Nu hebben wij nieuwe designs gemaakt om mee verder te gaan.

Van het gesprek zijn er [notities](https://github.com/maxstrikkers/OBA/wiki/06%E2%80%906%E2%80%9024) gemaakt. 

# Images
```javascript
    {
      document: {
        auteur: 'Bernd Badegruber & Johann Pucher-Pacher',
        beschrijving: 'Didactische handleiding voor leerkrachten in het basisonderwijs.',
        ppn: '304167746',
        titel: "Let's play with English"
      }
    }
```
Zo werkt
- **Functie om boekcovers op te halen:**
  - Functie: `addCoverImageToDocuments`

- **Werking van de functie:**
  - **Fetch Promises:**
    - Voor elk boek wordt een verzoek gestuurd om de coverafbeelding op te halen via de PPN.
  - **Response Handling:**
    - URL van de cover wordt toegevoegd aan het document.
    - Fouten worden gelogd in de console.
  - **Wachten op voltooiing:**
    - Alle `fetch` verzoeken worden afgehandeld met `Promise.all`.
  - **Resultaat teruggeven:**
    - Zoekresultaten worden teruggegeven met toegevoegde cover URL's.

- **Weergave op de website:**
  - Cover URL's worden toegevoegd als een link onder de titel van elk boek.
  - Hierdoor kunnen gebruikers de covers van de boeken zien terwijl ze door de zoekresultaten bladeren.