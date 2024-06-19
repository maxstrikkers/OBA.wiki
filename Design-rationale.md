# Debrief

## Opdrachtgever
* Bedrijf: Oba
* Contact persoon: Mark Vos
* E-mail: m.vos@oba.nl
* Mobiel: +31634500414

## Aanleiding
Onze opdracht voor de OBA is "Laagdrempelig zoeken". In het kort gaat het over het bouwen van een zoekmachine voor alle informatie die de OBA in bezit heeft, en dat is een hoop. Waar de OBA tegenaan loopt, is dat veel van de gebruikers niet erg digitaal vaardig zijn; ze weten bijvoorbeeld niet zo goed hoe je een zoekmachine goed gebruikt. Ook hebben zij vaak te maken met verouderde apparaten.

## Achtergrond
De Openbare Bibliotheek Amsterdam is van, voor en door Amsterdammers en al meer dan honderd jaar een onmisbare basisvoorziening in de regio Amsterdam. Met 29 vestigingen vormt de OBA gastvrije, laagdrempelige en veilige plekken in alle wijken, waar mensen elkaar ontmoeten en iedereen vrij toegang heeft tot kennis, informatie en cultuur.

## Doelstelling
Op dit moment heeft de OBA een zoekfunctie op hun website, maar die is niet goed genoeg. Sommige gebruikers kunnen ermee overweg en andere niet. De gebruikers die de zoekmachine gebruiken, zijn divers: de één kan goed omgaan met computers, terwijl de ander een achterstand heeft op het gebied van computergebruik.

Aan ons de taak om dat te verbeteren, zodat straks alle gebruikers goed uit de voeten kunnen met de zoekmachine.

## Oplevering
Een omgeving waarin mensen zelfstandig in natuurlijke taal opdrachten kunnen geven aan de zoekmachine. Relevante data wordt dan teruggegeven aan de gebruiker. Dit kan door middel van conversatie en klassiek filteren. Het is belangrijk dat de gebruiker zowel met de chatbot kan zoeken als kan filteren.

## Randvoorwaarden
Met de opdrachtgever hebben we een aantal randvoorwaarden afgesproken:

- Er moet een functionele chatbot komen die met behulp van AI iets kan vinden binnen de OBA
- Het moet mogelijk zijn om te filteren en te sorteren
- Gebruik maken van TypeSense en de OBA API
- Gebruik maken van de styleguide van de OBA
- Wekelijks de voortgang bespreken met de opdrachtgever

# Probleemdefinitie
De huidige zoekfunctie van de OBA voldoet niet aan de behoeften van alle gebruikers, met name degenen met beperkte digitale vaardigheden en verouderde apparaten. Er is een dringende behoefte aan een verbeterde zoekmachine die gebruiksvriendelijk, toegankelijk en in staat is om natuurlijke taalopdrachten te verwerken, met daarbij filter- en sorteermogelijkheden. 

# Oplossing
Wij hebben een nieuwe zoekfunctie ontwikkeld die het mogelijk maakt om zowel via een natuurlijke taalchat als met klassieke filteropties naar boeken, cd’s en andere materialen te zoeken. Aan de linkerzijde van de interface bevindt zich een chatvenster waarin gebruikers in gewone taal hun zoekopdrachten kunnen invoeren. De zoekmachine begrijpt deze opdrachten en geeft relevante resultaten terug. Aan de rechterzijde kunnen gebruikers op traditionele wijze filteren en sorteren om hun zoekresultaten verder te verfijnen en precies te vinden wat ze nodig hebben. 

# Uitleg code
De hoofd functie van ons project is de Chat. Daarvoor hebben wij deze hoofd functies:

```js
chatbot.searchForm.addEventListener("submit", function (event) {
    event.preventDefault();
    const data = {};

    createTempBubbles(chatbot.searchForm, data);
    showTypingBubble();

    placeholderResults();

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
Als de gebruiker iets intypt in de chat gebeurt er dit:

- Event wordt geprevent zodat het nog niet meteen wordt verstuurd.
- Data object wordt aangemaakt om straks data in op te slaan.
- createBubbles functie wordt aangeroepen. Dit zorgt er voor dat de user's input wordt verschenen op het scherm in een bubbel aan de rechter kant. 
- Als de user's text wordt getoond, gaat de chatbot typen met showTypingBubble. 
- Wanneer de data wordt getoond bij resultaten dan komt dat er niet meteen te staan. Dus er komt een animatie totdat de data er is met placeholderResults.
- Om te weten welke bubbles aan de linker of rechter kant moet staan, wordt er een foreach op alle bubbles gedaan. 
- De data van de bubbles wordt tooegevoegd aan de data object. 
- De actie van form wordt in url gedaan. Dit is de URL waarnaar het formuliergegevens zal worden verzonden.
- Als laatste wordt de form gestuurd met de url en data object naar de server gestuurd. 