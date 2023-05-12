# Living Styleguide | Performance afspraken

## LCP
De Largest Contentful Paint is score die verteld hoe snel de grootste elementen van een pagina inladen. Het wordt gementen door de tijd bij te houden tot het element ingeladen is. 4.0 seconde is de basis maar je wilt streven naar een inlaad tijd van 2.5 sec.
![image](https://github.com/mcphendriks/team-performance-matters-optimized-website/assets/48018083/53f10b94-e2ef-446e-9253-ab8df6a1fc7c)

### Makkelijkste manieren om te streven naar een tijd van 2.5 sec?
1. Elimineer vertraging bij het laden van bronnen 
Het doel van deze stap is ervoor te zorgen dat de LCP-resource zo vroeg mogelijk begint te laden. Dit kan behaald worden door bijv een img element een preload te geven:

`<link rel="preload" fetchpriority="high" as="image" href="/path/to/hero-image.webp" type="image/webp">`
2. Elimineer element render vertraging
Door ervoor te zorgen dat het LCP-element onmiddellijk kan inladen zorg je ervoor dat de score dat de gebruiker geen last heeft van layout shifts of imgs die langzaam inladen. Je kan dit voorkomen door de grootte van je css files te vermindernen en door gebruik van inline css te vermijden. Je kan de css file grootte verminderen door:\

  * Verwijder ongebruikte CSS
  * Stel niet-kritieke CSS uit: splits uw stylesheet op in stijlen die nodig zijn voor het laden van de eerste pagina en vervolgens in stijlen die lazy  
  kunnen worden geladen.
  * Verklein en comprimeer CSS voor stijlen die essentieel zijn.
3.  Zet de javascrip code die als eerst uitgevoerd moer worden inlined in de html inplaats van in een loss bestand.
4. gebruik serverside rendering
5. Verminder de laadtijd van bronnen 
In het algemeen zijn er drie manieren om dat te doen:

  * Verklein de grootte van de bron.
  * Verklein de afstand die de resource moet afleggen.
  * Verminder de strijd om netwerkbandbreedte.
6.Verklein de grootte van de resource 
je kan dit verkleinen door:

  * Geef de optimale afbeeldingsgrootte
  * Gebruik moderne beeldformaten(webp, etc)
  * Afbeeldingen comprimeren
  * Verklein de lettergrootte van webfonts


## First Input Delay (FID)

FID is onderdeel van The Core Web Vitals (factoren die volgens Google een belangrijke rol spelen in de gebruikerservaring van een webpagina). FID meet de tijd tussen de gebruikers eerste interactie met een pagina (als deze bijv. op een link of button klikt) en het moment dat de browser daadwerkelijk in staat is om het verzoek uit te voeren. De First Input Delay moet 100 ms of minder zijn.

<img width="600" alt="First Input Delay chart met optimale, verbeter en slechte tijden" src="https://github.com/mcphendriks/team-performance-matters-optimized-website/assets/112861180/e8506b35-6341-4f0a-9aae-98f306c33074">


**Performance verbeteren:** 

1. Testen: [Google PageSpeed Insights](https://pagespeed.web.dev/)

2. Optimaliseren (bijv. compressing & optimising van CSS en JS)

_⚠Let op: deze afspraken zijn gemaakt in mei 2023, het kan zijn dat deze aanpak in de toekomst niet langer relevant is en nieuwe technieken betere resultaten geven of andere normen voor performance gelden. Bijv. de nieuwe metric [Interaction to Next Paint](https://web.dev/inp-cwv/) (INP) die limitaties van FID wegneemt._

**Bronnen:** 
* https://web.dev/fid/



## Cumulative Layout Shift (CLS)

<img width="500" alt="Screenshot 2023-05-11 at 14 39 30" src="https://github.com/mcphendriks/team-performance-matters-optimized-website/assets/106346778/6fa99132-3e92-41d5-9b41-8a5005cb02ff">

CLS is een meting die aangeeft hoeveel de pagina onverwacht beweegt tijdens het laden. Dus hoe hoger de CLS-score, hoe frustrerender de gebruikerservaring kan zijn. Wanneer de CLS slecht is, zorgt dit voor een onverwachtse beweging op de website, dus als je bijvoorbeeld ergens op klikt maar de muis wordt verplaatst of reageert niet.

CLS zorgt ervoor dat de elementen op de pagina niet onverwacht verschuiven of bewegen, wat een betere gebruikerservaring oplevert.

[Link](https://web.dev/cls/)

### - Om een webpagina te bouwen met een lage CLS-score, moet je letten op:

#### 1. Het instellen van afmetingen voor afbeeldingen en video's 

1.1 Je kunt de afmetingen van afbeeldingen en video's instellen door de "width" en "height" 

```
<img src="image.jpg" alt="Voorbeeld afbeelding" width="300" height="200">

```

2.  Vermijd het gebruik van advertenties of dynamische wat kan leiden tot wijzigingen in de lay-out na het laden van de pagina.

3. Zorg ervoor dat alle elementen op de pagina een specifieke grootte hebben. Dit geldt vooral voor afbeeldingen, video's, knoppen en andere interactieve elementen. Bijvoorbeeld een button 

```
<button class="button" style="width: 150px; height: 50px;">Klik hier</button>
```

4. Voorkom dat inhoud verschuift wanneer interactieve elementen, zoals knoppen, worden geladen. Dit kun je doen door de plaatsing van de elementen te plannen en vooraf in te stellen. Dit doe je door Hoogte en breedte van elementen van tevoren te bepalen.
- 
- Voeg hoogte en breedte van afbeeldingen toe in HTML-elementen
- Maak gebruik van CSS-eigenschap aspect-ratio. 
- Bij het gebruik van interactieve elementen, zoals knoppen, kun je ervoor zorgen dat de knoppen altijd dezelfde grootte hebben en op dezelfde plaats staan door gebruik te maken van CSS-layout technieken zoals flexbox of CSS Grid.

```
.container {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

img {
  width: 100%;
  max-width: 500px;
  aspect-ratio: 16 / 9; /* stel de aspect ratio van de afbeelding in */
}
```

5. Vermijd het gebruik van pop-ups en andere overlay elementen die de inhoud op de pagina bedekken en verschuiven.

6. Zorg voor een snelle en efficiënte laadtijd van de pagina, inclusief het minimaliseren van het gebruik van zware scripts en plugins.

6.1 vermijd Sliders en carrousels: dit zijn vaak scripts die veel afbeeldingen en animaties bevatten en daardoor veel bronnen gebruiken.

6.2 Animaties en speciale effecten: dit kunnen CSS-animaties,  of andere scripts zijn die de prestaties van de pagina kunnen vertragen.

6.3 Sociale media widgets: dit zijn vaak scripts van derden die verbinding maken met sociale netwerken en gegevens van externe servers laden.

6.4 Analytics tools: hoewel deze tools nuttig kunnen zijn voor het meten van prestaties en gebruikersgedrag, kunnen ze de laadtijd van de pagina vertragen.

6.5 Ongebruikte code: onnodige code kan de prestaties van de pagina verminderen, vooral als deze grote bibliotheken of frameworks bevat.

7. Gebruik een responsive design en overweeg het gebruik van flexibele lay-outs om te zorgen dat de inhoud goed wordt weergegeven op verschillende schermformaten.

7.1 gebruik CSS media queries om de style aan te passen om schermgrootte

```
@media screen and (max-width: 600px) {
}
``` 

7.2 Gebruik relatieve eenheden zoals percentages of ems in plaats van vaste eenheden zoals pixels voor lay-out en typografie.

```
// voorbeeld: 
.container {
  width: 90%;
  font-size: 1em;
}
```

7.3 Optimaliseer afbeeldingen en andere media voor verschillende schermformaten

```
/* Voorbeeld: gebruik van het srcset-attribuut om verschillende afbeeldingsgrootten te bedienen */
<img src="example-large.jpg" 
     srcset="example-medium.jpg 640w, 
             example-small.jpg 320w" 
     alt="Example image">
```


8. Test jouw pagina's op CLS met behulp van tools zoals Google's PageSpeed Insights en Lighthouse.

