In week 5 ben ik bezig geweest met het implementeren van functionaliteit waarmee de chatbot de chatgeschiedenis kan gebruiken als context. Dit zorgt ervoor dat als een gebruiker bijvoorbeeld in de eerste chat "Harry Potter" zegt en vervolgens vraagt om "meer boeken van die schrijver", de chatbot weet dat het moet zoeken naar boeken van dezelfde schrijver als "Harry Potter".

```js
async function searchTypesense(query, conversationId = null) {
  const url = `https://j6wg7ln8zo0ity15p-1.a1.typesense.net/multi_search`;

  const params = new URLSearchParams({
    q: query,
    conversation: "true",
    conversation_model_id: process.env.CONVERSATION_MODEL_ID,
  });

  if (conversationId) {
    params.append('conversation_id', conversationId);
  }

  try {
    const response = await fetch(`${url}?${params}`, {
      method: "POST",
      headers: {
        "X-TYPESENSE-API-KEY": process.env.TYPESENSEAPIKEY,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        searches: [
          {
            collection: "obadbx",
            query_by: "embedding",
            "per page": "50",
            prefix: "false",
            include_fields: "titel,beschrijving,auteur,ppn",
          },
        ],
      }),
    });

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    console.error("Error searching Typesense:", error);
  }
}
```
#### Uitleg van de code:
- Conversation ID: Als er een conversationId wordt meegegeven, wordt deze toegevoegd aan de parameters. Dit zorgt ervoor dat Typesense weet dat er al een gesprek gaande is en de context kan gebruiken voor de huidige zoekopdracht.