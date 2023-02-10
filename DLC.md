### Analyseren

***

In de analysefase heb ik geïnventariseerd wat er moest gebeuren om deze taak uit te voeren. Voordat ik begon met het ontwikkelen van deze leertaak heb ik Node geïnstalleerd. Vervolgens heb ik mijn gegevens in de WHOIS API ingevuld om mijn visitekaartje te herontwerpen.

### Ontwerpen

***

Ik ben begonnen met het schetsen van mijn visitekaartje op papier. Hier heb ik de visuele hiërarchie bepaald en welke gegevens ik uit de API wil laten tonen. Zie hieronder de schetsen voor desktop-versie en mobile-versie: 

* **Desktop-versie**

![IMG_9686](https://user-images.githubusercontent.com/112861375/218080822-2f163b1e-a60c-459a-b008-65366e80ed3a.png)
![IMG_9687](https://user-images.githubusercontent.com/112861375/218080799-926806d7-3ec6-4c25-baf6-2fb1f7716882.png)

* **Mobile-versie**

![IMG_9688](https://user-images.githubusercontent.com/112861375/218080828-8d1bd723-cfeb-4222-9ef1-f0758c20cab7.png)

Vervolgens heb ik in Figma mijn schetsen uitgewerkt, om een digitaal overzicht te krijgen welke stappen ik moet maken voor de bouwfase. Zie hier de link naar mijn Figma schets: 

https://www.figma.com/proto/LdzsBlxE4pnimCQar9kEY1/Untitled?node-id=1%3A5&scaling=scale-down&page-id=0%3A1 


### Bouwen

***

In de bouwfase heb ik mijn beslissingen gerealiseerd in Node, HTML en CSS. Met mijn nieuwe HTML heb ik de .ejs bestanden aangepast in views. Ook heb ik de verwijzing van CSS gecheckt door de server te starten met “npm start” om te kijken of de wijzigingen goed doorgevoerd waren. Ook heb ik door middel van uitleg uit de colleges de “Fetch API” aangeroepen naar mijn index.js. Zie hieronder de code die ik hiervoor heb gebruikt:

```js

const url = ('https://whois.fdnd.nl/api/v1/member/rosa-hoffer')
const data = await fetch (url).then ((response)=> response.json())

fetch(url).then((response) => response.json()).then((data) => console.log(data));

```


### Integreren

***

Voor het integreren heb ik mijn visitekaartje gecommit en gepusht naar GitHub. Vervolgens heb ik een account gemaakt op het online-platform cyclic.sh. Hier heb ik mijn repository geconnect om mijn visitekaartje te publiceren. Hierna heb ik mijn visitekaartje geopend in de browser en gecheckt of alles werkt. Daarna heb ik deze url geplakt in mijn repositroy op GitHub.

### Testen

***

In de testfase heb ik in een groepje van drie mijn visitekaartje laten bekijken en hier is niet veel nuttigs uitgekomen. Ik heb dan ook geen issues ontvangen. Hierna ben ik naar mijn klasgenoot Stefan gegaan en gevraagd of hij feedback kon geven op mijn code. Dit wou hij graag doen en heeft issues voor me ingeschoten.
