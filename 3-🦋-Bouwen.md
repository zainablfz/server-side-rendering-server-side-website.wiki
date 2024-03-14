# Custom Properties 


# Code Conventies 

Ik heb voor mezelf 5 conventies uitgekozen waaraan ik mij ga houden tijdens het bouwen van mijn website om mijn code zo overzichtelijk mogelijk te houden. 

1. Indentation
> Gebruik 2 spaces per keer en geen tabs, of een mix van beide. 

✔︎ 
```HTML
 <section>
   <h1>Voorbeeld</h1>
 </section>
```


✗ 
```HTML
 <section>
     <h1>Voorbeeld</h1>
 </section>
```

2. Remove trailing white spaces
> Geen onnodige spaties 

✔︎ 
``` HTML
 <p>Voorbeeld</p> 
```


✗ 
``` HTML
 <p>Voorbeeld </p> 
```


3. Capitalization
> Geen hoofdletters gebruiken

✔︎ 
``` HTML
<section class= "overzicht-cards">
</section>
```

✗
``` HTML
<section class= "Overzicht-Cards">
</section>
```


4. Property Name Stops

✔︎
``` CSS
h1 {
  font-weight: bold;
}
```

✗
``` CSS
h1 {
  font-weight:bold;
}
```

5. HTML Validity
> Gebruik valide HTML. 

✔︎
``` HTML
<section>
<h1>Voorbeeld</h1>
<h2>Voorbeeld</h2>
<p>Dit is een voorbeeld</p>
</section>
```


✗
``` HTML
<section>
<h2>Voorbeeld</h2>
<h1>Voorbeeld</h1>
<p>Dit is een voorbeeld</p>
</section>
```
# Bouwen van een server

## Stap 1: Importeren van bestanden 

``` JavaScript

// Stap 1 | Importeren van de bestanden 

// Importeer het npm pakket express uit de node_modules map
import express from 'express'

// Importeer de zelfgemaakte functie fetchJson uit de ./helpers map
import fetchJson from './helpers/fetch-json.js'

// Maak een nieuwe express app aan
const app = express()

// De link naar de data definieren
const apiUrl = 'https://redpers.nl/wp-json/wp/v2'
const apiPosts = apiUrl + '/posts'
const apiUsers = apiUrl + '/users'
const apiCategories = apiUrl + '/categories'

```

## Stap 2: Juiste mappen voor in de server.js

``` JavaScript

// Stel ejs in als template engine
app.set('view engine', 'ejs')

// Stel de map met ejs templates in
app.set('views', './views')

// De map 'public' staat voor statische resources, zoals stylesheets, afbeeldingen en client-side JavaScript
app.use(express.static('public'))

app.use(express.urlencoded({ extended: true }))

```

## Stap 3: Routes maken

### Homepagina

``` JavaScript

app.get('/', function (request, response) {
    fetchJson(apiPosts).then((apiData) => {
        response.render('home', {
            articles: apiData
        })
    })
})
```

### Artikelen 

``` JavaScript 
app.get('/artikel/:id', function (request, response) {
  fetchJson(apiPosts + '?include= +' + request.params.id).then((apiData) => {

      response.render('article', {
          article: apiData
      })
      console.log(apiData)
    })
  })

```

### Categorieën

``` JavaScript
  categoryRoutes.forEach(category => {
    app.get("/" + category, function (request, response) {
        fetchJson(apiCategories).then(([mediaAPI, postsAPI]) => {
        response.render(categoryRoutes, { media: mediaAPI, posts: postsAPI });
      });
    });
  })

```

## Stap 4: Port route geven om de server te laten draaien

``` Javascript
app.set('port', process.env.PORT || 8080)

app.listen(app.get('port'), function () {
  console.log(`Application started on http://localhost:${app.get('port')}`)
})
```

