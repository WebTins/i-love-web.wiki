## Sprint 10

### Responsive Images

In het begin van Sprint 10 heb ik veel geleerd over Performance waar je Responsive Images kan toevoegen aan je website die ervoor zorgen dat de Performance van je website verbeterd. Ik heb geleerd dat je de `<picture>` element moet gebruiken met daarin de `<source>` element waarbij je de attribuut `type=""` meegeeft. 

De beste image formaten die je kan meegeven zijn: `AVIF` en `WEBP`. Als de browser beide formaten niet ondersteunt, dan pakt de browser de standaard formaat van de image als een fallback.

Dit is een voorbeeld hoe ik het in mijn project hebt toegepast:

```html
{% comment %} Responsive images {% endcomment %}
<picture> 
  <source type="image/avif" srcset="https://fdnd-agency.directus.app/assets/{{news.image}}?format=avif">
  <source type="image/webp" srcset="https://fdnd-agency.directus.app/assets/{{news.image}}?format=webp">
  {% comment %} Fallback image {% endcomment %}
  <img src="https://fdnd-agency.directus.app/assets/{{news.image}}" alt="{{news.title}}" width="250px" height="250px">
</picture>
```
---

### Client side Scripting

In Sprint 10 hebben we geleerd hoe je Loading States en Success States kan laten uitvoeren met Client side Scripting op je POST. Met Client side Scripting heb je een soort fallback als een oude browser bepaalde CSS/Javascript niet ondersteund, daarmee laat je het altijd werken als iets kapot gaat.

Ik heb met behulp van het voorbeeld dat we hebben gekregen van de docenten, mijn eigen Loading state met Client Side scripting kunnen maken.

[Commit link](https://github.com/WebTins/user-experience-enhanced-website/commit/586e0c0de1327859c1baa28002601a0b318a6226)

---

## Sprint 11

### Feature Branches & Pull Requests

In Sprint 11 heb ik geleerd om samen te werken met een team waar we Feature Branches gebruiken om afsplitsing te maken van de `main` waar je in je eigen of een ander zijn/haar omgeving kan werken.

De manier hoe mijn team en ik hebben gewerkt is dat we de main hebben en in de main branch hebben wij allemaal onze eigen branch gemaakt met onze naam. In onze eigen branch maken wij branches aan die bedoeld zijn voor pagina's waar wij aan werken, maar ook features die er in zitten en die feature branches zitten dus in de branches van de pages. 

Op deze manier hebben wij weinig merge conflicten gekregen en hinderen wij elkaar niet. Ik vond het een fijne manier om te werken in een team waar iedereen in zijn of haar omgeving zit.

[Link naar de branches](https://github.com/GijsNagtegaal/pleasurable-ui/branches)

Met branches werken was erg makkelijk en het maken van branches waren ook erg makkelijker dan gedacht. Alleen de pull requests and het mergen van code vond ik nog erg ingewikkeld maar uiteindelijk begon ik het beter te begrijpen.

---

### Pleasurable UI

Pleasurable UI was ook één van de onderwerpen die we hebben geleerd in Sprint 11. Pleasurable UI is eigenlijk een fijne interface waar gebruikers blij van worden. Daarmee is het belangrijk dat de gebruikers een interface zien dat duidelijk, werkend en fijn is. Een Pleasurable UI moet altijd `Usable` zijn en dat betekend dat het altijd goed te gebruiken is.

Ook is het belangrijk dat het `Pleasurable` is en dat houdt in dat de gebruiker plezier beleeft in de Interface. Daarbij hoort een mooie design en animatie dat de gebruiker fijn vindt om naar te kijken. Het moet duidelijk zijn voor de gebruiker om ze steeds te kunnen aantrekken.

Ik heb in mijn website voor het Bloemenveld Frankendael een Loading State gemaakt met een fijne laad animatie om de gebruiker te laten weten dat de website bezig is met het versturen van een opmerking.

[Voorbeeld Pleasurable UI](https://github.com/GijsNagtegaal/pleasurable-ui/issues/67#issuecomment-4549464865)

---

## Sprint 12

### Liquid filters

In Sprint 12 heb ik de opdracht gekregen van [Hypersolid](https://www.hypersolid.com/) om een PokeDex te maken waar je alle Pokemon kan zien en verkennen. En daarbij hoort een hoop data die uit de [PokeApi](https://pokeapi.co/) wordt gehaald, en om die data uit de API te halen moest ik Liquid filters gaan gebruiken om data op te maken.

Ik zag namelijk dat elke Pokemon namen niet met een hoofdletters werden ingeladen, dus ik heb de liquid filter [capitalize](https://shopify.github.io/liquid/filters/capitalize/) gebruikt om elke Pokemon een hoofdletter te geven die wordt ingeladen. Dit hoeft dus zonder CSS wat ik echt geweldig vond want als ik het in CSS had gedaan, dan zou je geen hoofdletter zien als het niet deed.

```html
<h1 style="view-transition-name: title-{{ pokemon.name }};">{{ pokemon.name | capitalize }}</h1>
```

Waar ik ook tegenaan was gelopen was dat de PokemonID in `#0001` moest zijn maar ze werden zonder de eerste `000` ingeladen en alleen het ID nummer. Dus ik heb geleerd dat je [prepend](https://shopify.github.io/liquid/filters/prepend/) kan gebruiken. Want dat zorgt ervoor dat je een string voor de data kan zetten. Je geeft dus aan dat er een string van `000` moet komen voor de data. Dat wordt er dus voor geplakt en dan moet je nog ervoor zorgen dat het altijd 4 cijfers zijn in het ID en dat het niet `#00010` wordt.

Dat doe je dus met [slice](https://shopify.github.io/liquid/filters/slice/). Deze krijgt twee getallen mee: -4 (waar we beginnen) en 4 (hoeveel tekens we meenemen). Het begingetal is (-4), omdat dit getal negatief is begint Liquid vanaf het einde van de tekst naar links te tellen. 

Bij het ID `00010` is het laatste cijfer (0) de -1, het cijfer daarvoor (1) is -2. Als je 4 stappen vanaf het einde terugtelt, kom je uit bij de tweede nul: 0[0010].

```html
<p class="pokemon-id">#{{ pokemon.id | prepend: "000" | slice: -4, 4 }}</p>
```
---

### View transitions

In Sprint 12 heb ik `@view-transition` gebruikt op mijn website. Met view transitions kan je mooie overgangen maken wanneer je naar een ander pagina navigeert. Je kan elementen meenemen die ook op een ander pagina staan en daarmee maak je het ook erg aantrekkelijk voor een gebruiker. Ik heb bij elk element die ook op een ander pagina staan een `view-transition-name` gegeven met inline CSS. 

[Resultaat van view transitions](https://github.com/WebTins/proof-of-concept#view-transitions)
