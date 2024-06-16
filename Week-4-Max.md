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

#### Aangepaste zoekfunctie
```js
async function searchTypesense(query) {
    const url = `https://j6wg7ln8zo0ity15p-1.a1.typesense.net/multi_search`;
    try {
        const params = new URLSearchParams({
            'q': query, 
            'conversation': 'true', 
            'conversation_model_id': '0aa6ecfe-dcd7-469c-ba9f-cb407d0a9499',
            'searches': JSON.stringify([
                {
                    "collection": "obadbx",
                    "query_by": "embedding",
                    "per page": "6",
                    "prefix":"false",
                    "include_fields": "titel,beschrijving,auteur,ppn"
                }
            ])
        });

        const response = await fetch(`${url}?${params}`, {
            method: 'POST',
            headers: {
                'X-TYPESENSE-API-KEY': process.env.TYPESENSEAPIKEY,
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({
                "searches": [
                    {
                        "collection": "obadbx",
                        "query_by": "embedding",
                        "per page": "6",
                        "prefix":"false",
                        "include_fields": "titel,beschrijving,auteur,ppn"
                    }
                ]
            })
        });

        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }

        const data = await response.json();
        console.log(data.results[0].hits);
    } catch (error) {
        console.error('Error searching Typesense:', error);
    }
}
```
#### Uitleg van de code:
- Search Parameters: De zoekparameters worden ingesteld om te zoeken in de obadbx collectie met specifieke velden.
- Request en Response: Het verzoek wordt verzonden en de response wordt gecontroleerd en gelogd.
