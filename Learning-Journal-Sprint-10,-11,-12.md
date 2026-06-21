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