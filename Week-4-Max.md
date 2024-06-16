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