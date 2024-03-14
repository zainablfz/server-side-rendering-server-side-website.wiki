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