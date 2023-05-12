# Testen 
In de testfase controleer je of jouw aanpassingen werken zoals bedoeld.

***

## Bruikbaarheid

***

## Performance test

@Pagespeed

[Link kopie @pagespeed](https://pagespeed.web.dev/analysis/https-drab-rose-agouti-sari-cyclic-app/zdru6pdcl3?form_factor=desktop)

<img width="500" alt="Screenshot 2023-05-10 at 16 22 49" src="https://github.com/mcphendriks/team-performance-matters-optimized-website/assets/106346778/8ab92e9d-73ff-4e12-a3b5-bc4d19800efc">

<img width="500" alt="Screenshot 2023-05-10 at 16 22 56" src="https://github.com/mcphendriks/team-performance-matters-optimized-website/assets/106346778/3c687c55-3730-4428-82cf-19be0571df34">



|  Screenshot | Issue  | Issue fixed |
| ------------- | ------------- |------------- |
| <img width="700" alt="Screenshot 2023-05-10 at 16 26 16" src="https://github.com/mcphendriks/team-performance-matters-optimized-website/assets/106346778/596adbea-1dab-469b-b2b5-84dfcf19b47c"> | Het probleem is dat het statische van de afbeelding van 67 KiB in de  plant-card sectie,  niet optimaal wordt gecached, waardoor herhaalde bezoeken aan de pagina trager kunnen zijn.|  Dit probleem heb ik opgelost door de afbeelding te verkleinen met behulp van afbeeldingssoftware "compressor.io" is de afbeelding 43% verkleind, naar 37KB. Dit zorgde ervoor dat het probleem van het cache beleid is opgelost en dat de reactietijd 0.56s is in plaats van 0.64s. Omdat ik beide manieren wilde proberen heb ik vervolgens afbeedlingsoftware "convertio" gebruikt om het JPEG bestand om te zetten naar Webp. Dit resulteerde voor de oplossing. @[Test bestandsgrootte omzetten ](https://github.com/mcphendriks/team-performance-matters-optimized-website/commit/6519ab304ec0c5accda1bd47479230a1de95dc39) @[Test webp bestandstype](https://github.com/mcphendriks/team-performance-matters-optimized-website/commit/89a1306d2de362452c7cfabcffb22edb0e681ecb)|
| <img width="700"  src="https://github.com/mcphendriks/team-performance-matters-optimized-website/assets/106346778/2b2b38b7-6c4e-4c0b-bfa9-4077f32d4ccd">| De reactietijd verwijst naar de tijd die kost voordat de server van de website begint t reageren op het verzoek van de browser om de webpagin op te halen (Time to First Byte' TTFB).  Pagespeed geeft aan het het 0.64 seconde duurt voor de server reageert op het verzoek. | Wij maken gebruik van de hosting service "Cyclic", het kan zijn dat de reactietijd van de server wordt beïnvloed door de vele gebruikers die het platform gebruiken. |
|<img width="700" alt="Screenshot 2023-05-10 at 16 33 48" src="https://github.com/mcphendriks/team-performance-matters-optimized-website/assets/106346778/f988f140-6775-43f2-8aa1-0f1fab34119d">| Content Cell  | Content Cell  |
|<img width="700" alt="Screenshot 2023-05-10 at 16 33 59" src="https://github.com/mcphendriks/team-performance-matters-optimized-website/assets/106346778/22ec87ba-7c5c-4ec3-9751-ed91500042b9">| Content Cell  | Content Cell  |
| <img width="700" alt="Screenshot 2023-05-10 at 17 33 03" src="https://github.com/mcphendriks/team-performance-matters-optimized-website/assets/106346778/af7625eb-1830-4eb5-a03f-091467636b8c">
||





[Artikel @web.dev: Using the Web Vitals extension to debug Core Web Vitals issues](https://web.dev/debug-cwvs-with-web-vitals-extension/)

***

## Devices

***

## Browsers

***

## Toegankelijkheid

@Michelle 
Een contrast van 4,2:1 tussen de achtergrondkleur en de tekstkleur is net onder de aanbevolen contrast van 4,5:1 voor normale tekst, maar het kan nog steeds goed leesbaar zijn voor sommige mensen. Betreft de contrast kleur, zouden we met de opdrachtgever moeten bespreken, want de kleur oranje is gekozen als huis-stijl kleur van de Buurtcampus-Oost.

<img width="500" alt="Screenshot 2023-05-10 at 15 56 54" src="https://github.com/mcphendriks/team-performance-matters-optimized-website/assets/106346778/59d84574-e1fa-4bc8-bb6b-5033d578d055">

<img width="400" alt="Screenshot 2023-05-10 at 15 55 30" src="https://github.com/mcphendriks/team-performance-matters-optimized-website/assets/106346778/b2e7bbcc-b8b6-4820-b47b-ac67fb9c9d39">



### Validator

@Michelle Om de fout op te lossen, heb ik kunt de H2 elementen in de section gezet. Maar ik zou bijvoorbeeld ook het sectie-element kunnen  vervangen door een div-element. En voor de filter section heb ik aside-element vervangen door het section-element.

[Validator test](https://validator.w3.org/nu/?doc=https%3A%2F%2Fdrab-rose-agouti-sari.cyclic.app%2F)

[Fixed HTML-validator](https://github.com/mcphendriks/team-performance-matters-optimized-website/commit/6f7f2199ed19f35f1b8aae4ea477d33695cc9221)

<img width="800" alt="Screenshot 2023-05-10 at 15 25 11" src="https://github.com/mcphendriks/team-performance-matters-optimized-website/assets/106346778/5780a782-08e9-41d3-99a5-775434858712">

<img width="800" alt="Screenshot 2023-05-10 at 15 25 03" src="https://github.com/mcphendriks/team-performance-matters-optimized-website/assets/106346778/e21b15fe-ed1a-45e2-8aa7-e403e8fe9be9">


<img width="800" alt="Screenshot 2023-05-10 at 15 25 30" src="https://github.com/mcphendriks/team-performance-matters-optimized-website/assets/106346778/36597d10-c2fa-40cb-bb10-f7833cb7596a">









 


#### Materiaal Testfase
- https://caniuse.com/
- https://html5test.com/
- https://kangax.github.io/compat-table/es6/
