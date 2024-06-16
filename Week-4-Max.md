In week 4 ben ik bezig geweest met het ophalen van de resultaten uit de Typesense database en het verbinden van de Typesense database van de opdrachtgever. Hieronder volgt de uitleg van de code die hiervoor is geschreven.

### Initialisatie en Configuratie

```js
require('dotenv').config();
process.env.TYPESENSEAPIKEY
```
We beginnen met het laden van de dotenv module om omgevingsvariabelen uit een `.env` bestand te lezen. Dit stelt ons in staat om gevoelige informatie zoals API-sleutels veilig te houden. De Typesense API-sleutel wordt opgehaald uit de omgevingsvariabelen.

### Functie om te Zoeken in Typesense
```js
async function searchTypesense(query) {
    const apiKey = process.env.TYPESENSEAPIKEY;
    const encodedQuery = encodeURIComponent(query).replace(/%20/g, '+');
    const url = `http://localhost:8108/collections/obadbx/documents/search?q=${encodedQuery}&query_by=titel`;
    console.log(url);
    
    try {
      const response = await fetch(url, {
        method: 'GET',
        headers: {
          'X-TYPESENSE-API-KEY': apiKey
        }
      });
  
      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`);
      }
  
      const data = await response.json();
      console.log(data);
    } catch (error) {
      console.error('Error searching Typesense:', error);
    }
}
```

#### Uitleg van de Code:
- API-sleutel en Query: De API-sleutel wordt opgehaald uit de omgevingsvariabelen. De query wordt URL-gecodeerd om ervoor te zorgen dat spaties correct worden behandeld.
- Request: Een HTTP GET-verzoek wordt naar Typesense gestuurd met de geëncodeerde query.
- Response Handling: De response wordt gecontroleerd op succes, en indien succesvol, worden de gegevens omgezet naar JSON en in de console gelogd. Eventuele fouten worden opgevangen en gelogd.


### Route voor zoeken
```js
app.post('/search', function(req, res) {  
  let conversation = req.body.bubbles;
  const message = {
    content: req.body.query,
    class: 'right'
  };
  conversation.push(message);

  searchTypesense(message.content);

  res.render('components/chatbot-body', { messages: conversation });
});
```

#### Uitleg van de Code:
- Post Route: Een POST-route voor /search wordt gedefinieerd. Deze route behandelt zoekopdrachten van de gebruiker.
- Conversatie: De conversatie van de gebruiker wordt bijgewerkt met het nieuwe bericht.
- Zoekfunctie: De searchTypesense functie wordt aangeroepen met de inhoud van het nieuwe bericht.
- Renderen: Het bijgewerkte chatbot-venster wordt gerenderd met de nieuwe berichten.
Probleem en Aanpassing

We kwamen een probleem tegen waarbij Typesense zowel AI-antwoorden als zoekresultaten geeft. Eerst renderde de chatbot alleen de AI-resultaten en geen boekresultaten. Dit hebben we als volgt aangepast:

#### Aangepaste route die geen component rendert, maar een json
```js
app.post('/search', function(req, res) {  
  let conversation = req.body.bubbles;
  const message = {
    content: req.body.query,
    class: 'right'
  };
  conversation.push(message);

  searchTypesense(message.content).then(data => {
      res.json({ messages: conversation, results: data.results });
  });
});
```

```js
        const resultData = data.results;
        const resultsSection = document.getElementById("results-section");
        resultsSection.innerHTML = "";
        resultData.forEach((result) => {
            const article = document.createElement("article");
            article.classList.add('book-result');
            const img = document.createElement("img");
            img.src = result.document.coverUrl;
            img.alt = "book cover";

            img.addEventListener('load', function() {
                if (img.naturalWidth == 1 && img.naturalHeight == 1) {
                    img.src = "./img/no-cover.jpeg";
                    result.document.coverUrl = "./img/no-cover.jpeg";
                }
            });

            article.appendChild(img);

            const h5 = document.createElement("h5");
            h5.textContent = result.document.titel;
            article.appendChild(h5);

            resultsSection.appendChild(article);
            article.addEventListener('click', () => {
                openDetail(result.document.coverUrl, result.document.titel, result.document.ppn, result.document.beschrijving, result.document.auteur);
            });
        });
    })
    .catch((error) => console.error("Error:", error));
}
```
#### Weergeven van Zoekresultaten:
- Resultaten Data: De zoekresultaten uit de response worden opgeslagen in resultData.
- Leegmaken van Resultaten Sectie: De resultaten sectie (resultsSection) wordt leeggemaakt om plaats te maken voor de nieuwe resultaten.
- Nieuwe Artikelen: Voor elk resultaat wordt een nieuw artikel (article) gecreëerd, met de juiste inhoud zoals een boekomslag en titel.
- Afbeelding en Titel: De boekomslag (img) en titel (h5) worden toegevoegd aan het artikel.
- Fallback voor Boekomslag: Als de afbeelding niet correct wordt geladen, wordt een placeholder-afbeelding ingesteld.
- Toevoegen aan DOM: De nieuwe artikelen worden toegevoegd aan de resultaten sectie (resultsSection).
- Klikbare Artikelen: Een klik-event wordt toegevoegd aan elk artikel om details van het boek te tonen wanneer erop wordt geklikt.