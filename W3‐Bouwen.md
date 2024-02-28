Als squad hadden we ervoor gekozen om gezamenlijk verder te bouwen op het ontwerp van Lisa dus in een repo zodat we taken konden verdelen en het beste resultaat zouden kunnen krijgen. Voor het bouwen moesten er nog een paar fixes gebeuren zoals het weergeven van alle namen op het scherm en de avatars van alle studenten. 

## Namen en avatars weergeven met EJS

De onderstaande code staat in een FOR statement waar we alle data ophalen van elk student uit squad1E 

> Namen van alle squadleden weergeven 
```ejs 
        <h4>
            <%= person.name %>
            <%= person.surname %>
        </h4>
```
> Images van de alle squadleden weergeven
```ejs 
    <img id="personImage" src="/persons/<%= person.name %>.png"
    onerror="this.onerror=null;this.src='/persons/No-photo.png';">
```

## Dynamische Zoekfunctie met EJS

> De HTML voor het zoekveld/form
```html 
     <form action="/" method="get">
        <div class="search-container">
          <h3 class="sub-naam">Zoek Op Persoon</h3>
          <input type="text" name="name" placeholder="Zoek op persoon">
        </div>
        <button type="submit">Bekijk Resultaten</button>
     </form>
```
> Dynamische zoekfunctie code met ejs

```js 
if (query.name || query.id) {
    var queryString = '?filter={';
    var filters = [];

    if (query.name) {
      // Zet de naam eerst volledig naar kleine letters en vervolgens de eerste letter naar hoofdletter
      var formattedName = query.name.toLowerCase().charAt(0).toUpperCase() + query.name.toLowerCase().slice(1);
      filters.push('"name":"' + encodeURIComponent(formattedName) + '"');
    }

    if (query.id) {
      filters.push('"squad_id":"' + encodeURIComponent(query.id) + '"');
    }

    queryString += filters.join(', ') + '}';

    url += queryString;
  } else {
    // Maak url alleen voor squad_id 4
    var queryString = '?filter={';
    var filters = [];
    filters.push('"squad_id":"' + 4 + '"');

    queryString += filters.join(', ') + '}';

    url += queryString;
  }

```

## Like Button