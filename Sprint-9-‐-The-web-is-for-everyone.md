# Checkout POST interactie - 16/03/26

### Leren plannen en uren inschatten: 

___________________________________________

**Hoe lang deed je vandaag over een low-fi schets van de POST interactie?**

> Ik denk dat ik er ongeveer een halfuurtje voor nodig had

**Hoe lang deed/doe je over de wireflow met breakdown van de interactie?**

> Daar deed ik wel langer over denk zo'n 1,5 uur

**Hoe lang doe je over het bouwen van de funcionaliteit in HTML en Server-Side Rendering van de interactie?**

> Ik niet weten precies hoelang maar wel lang

# Checkout Enhancement strategie(en) - 23/03/26

**Welke enhancement strategie(en) zijn er, en welke heb je al toegepast in de deeltaak?**

Dit zijn de strategie(en). Ik heb er zelf tot nu toe nog niet eentje gebruikt.

> 1. CSS Cascade

> 2. Feature detection in CSS: @supports

> 3. Media Queries in CSS: @media

> 4. Feature detection in JS

> 5. Verberg UI waar je JS voor nodig hebt, en toon deze met JS

> 6. Gebruik binnen HTML zelf Progressive Enhancement

> 7. Polyfills

**Welk UI component ga je komende woensdag bespreken? En welke volgende week woensdag?**

> Komende woensdag wil ik de - Veelgestelde Vragen - bespreken en die week daarna wil ik de - Switch Control - bespreken


# [Feature detection - Verschillende code strategieën](https://github.com/fdnd-task/progressive-enhancement/blob/main/docs/INSTRUCTIONS.md#strategie%C3%ABn-en-voorbeelden-voor-verschillende-enhancements)

* [CSS Cascade](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascade/Introduction)
* [Feature detection in CSS: @supports](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@supports)
* [Media Queries in CSS: @media](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media)
* Feature detection in JS
* Verberg UI waar je JS voor nodig hebt, en toon deze met JS
* [Gebruik binnen HTML zelf Progressive Enhancement](https://developer.mozilla.org/en-US/docs/Glossary/Progressive_Enhancement)
* [Polyfills](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Page_structures/Polyfills)

![IMG_3069](https://github.com/user-attachments/assets/f02f0ba5-8026-48fa-9e4d-6c5b24e2d298)

BRONNEN

https://caniuse.com/

https://web.dev/how-to-use-baseline

https://web-platform-dx.github.io/web-features/

https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@supports

https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Testing/Feature_detection

https://github.com/fdnd-task/the-web-is-for-everyone-interactive-functionality/blob/main/docs/browsers-en-feature-detection.md#interactive-functionality

# Checkout - 30/03/26

Welke user preference media features ga jij toepassen in jouw project?

> Ik wil de prefers-reduced-motion toepassen in mijn project

Welke UI component van de deeltaak ga je woensdag bespreken?

> De switch control wil ik aankomende woenadag gaan bespreken

# [User preference media features - Level 5](https://github.com/fdnd-task/the-web-is-for-everyone-interactive-functionality/blob/main/docs/user-preferences.md#user-preference-media-features)

* [prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion)
* [prefers-reduced-transparancy](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-transparency)
* [prefers-contrast](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-contrast)
* [forced-colors](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/forced-colors)
* [prefers-color=scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-color-scheme)
* [prefers-reduced-date](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-data)
* [inverted-colors](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/inverted-colors)


## Verschil @media (prefers-reduced-motion:no-preference)

betekent -> "Voer deze animaties alleen uit als de gebruiker géén bezwaar heeft tegen beweging.”

Dit is de standaardtoestand. Het betekent dat de gebruiker geen voorkeur heeft opgegeven voor verminderde beweging. De browser gaat er dan vanuit dat normale animaties en bewegingen geen problemen veroorzaken.

<img width="571" height="225" alt="Image" src="https://github.com/user-attachments/assets/6ccebb8e-fe9e-458d-90f4-61675d61c767" />

__________________________________________


## En @media (prefers-reduced-motion: reduce)

betekent -> “De gebruiker heeft aangegeven dat hij/zij minder beweging wil.”

Deze mediaquery werkt als iemand op zijn apparaat heeft ingesteld dat hij minder beweging wil zien.
Je kunt dit gebruiken om drukke animaties uit te zetten of te vervangen door rustigere overgangen.


<img width="597" height="229" alt="Image" src="https://github.com/user-attachments/assets/0abfa008-0be8-4cda-a21e-877bf321f418" />

__________________________________________

https://css-tricks.com/almanac/rules/m/media/prefers-reduced-motion/

Het is dus toegangelijker om -> @media (prefers-reduced-motion:no-preference) te gebruiken. Dit is namelijk toegankelijkheid by default. Je maakt iets dat in toegankelijk en gebruikelijk is voor iedereen, dus ook bijvoorbeeld mensen die  visuele problemen, motorische beperkingen of gevoeligheid voor beweging hebben.

"Toegankelijkheid by default" (toegankelijkheid als standaard) betekent dat producten, diensten, websites en apps vanaf het begin van het ontwerpproces zo zijn ingericht dat ze voor iedereen, inclusief mensen met een beperking, bruikbaar zijn. Het is de proactieve benadering waarbij toegankelijkheid een basisvereiste is in plaats van een achteraf toegevoegde aanpassing.


<img width="795" height="232" alt="Image" src="https://github.com/user-attachments/assets/4a8d3ad3-1ef6-4f1a-a9c2-5db7cf24fe52" />

<img width="782" height="634" alt="Image" src="https://github.com/user-attachments/assets/68fbd1fe-aefd-46c2-85cf-590b4f5511b6" />

___________________________________________


# Vragenlijst zelftest 20-02-26

<img width="555" height="333" alt="Scherm_afbeelding 2026-02-20 om 12 22 49" src="https://github.com/user-attachments/assets/5fbe0455-d0b5-46a9-9a2e-5e5bf74d3273" />

1. Ik kan uitleggen wat NodeJS, Express en Liquid zijn, hoe die samenwerken, en hoe ik daarmee lokaal een server kan maken 🤓

2. Ik weet wat het doel van package.json is, heb met npm packages geïnstalleerd en weet hoe ik die gebruik in mijn server code 🥞

> <img width="170" height="25" alt="Scherm­afbeelding 2026-04-05 om 21 38 59" src="https://github.com/user-attachments/assets/51d171d8-1685-4857-ba1b-7da3d28ff515" />

3. Ik kan met commando’s in de terminal een NodeJS project starten en stoppen, en kan uitleggen wanneer herstarten nodig is 🥞

> met `control c` stop je het project en met `npm start` start je hem weer. Je moet hem altijd herstarten als je veranderingen in je `server.js `hebt gedaan,

4. Ik heb een strategie voor debuggen in NodeJS, en weet hoe ik console.log() in kan zetten en uit kan lezen op de server 🤓🥞

Ik weet wat concole.log doet maar vind het nog wel lastig wat je dan exact mot loggen

> https://github.com/lynnvdbo/the-web-is-for-everyone-interactive-functionality/blob/1bc8e087cb1b4c2da7edc7a983ce6649d9c41d8f/server.js#L157

5. Ik weet wat URLs zijn, en kan de verschillende onderdelen van een URL benoemen en gebruiken 🤓 

6. Ik weet wat in Express routes en route parameters zijn, en ik kan zelf een nieuwe route aanmaken volgens mijn eigen URL ontwerp 🥞
 
> https://github.com/lynnvdbo/the-web-is-for-everyone-interactive-functionality/blob/1bc8e087cb1b4c2da7edc7a983ce6649d9c41d8f/server.js#L99-L112

7. Ik weet wat de request en response argumenten zijn binnen een route callback functie in Express, en welke ik waarvoor kan gebruiken 😅

> https://github.com/lynnvdbo/the-web-is-for-everyone-interactive-functionality/blob/1bc8e087cb1b4c2da7edc7a983ce6649d9c41d8f/server.js#L114-L127

8. Ik weet wat een query parameter is, hoe ik die kan gebruiken in server-side code, en hoe ik die via links en formulieren kan veranderen 😅

> is dit het? https://github.com/lynnvdbo/the-web-is-for-everyone-interactive-functionality/blob/1bc8e087cb1b4c2da7edc7a983ce6649d9c41d8f/server.js#L114-L127

9. Ik snap wat HTTP is, kan het verschil tussen GET en POST methods uitleggen, en snap dat mijn NodeJS code zowel server als client is 🤓

> Met GET kan je de data ophalen en met POST kan je data gaat posten.

> GET https://github.com/lynnvdbo/the-web-is-for-everyone-interactive-functionality/blob/1bc8e087cb1b4c2da7edc7a983ce6649d9c41d8f/server.js#L195-L202

> POST https://github.com/lynnvdbo/the-web-is-for-everyone-interactive-functionality/blob/1bc8e087cb1b4c2da7edc7a983ce6649d9c41d8f/server.js#L182-L192

10. Ik weet wat een REST API is, wat valide JSON data is en kan JSON data fetchen van verschillende API endpoints 🤓

> dit? https://github.com/lynnvdbo/the-web-is-for-everyone-interactive-functionality/blob/1bc8e087cb1b4c2da7edc7a983ce6649d9c41d8f/server.js#L88-L89

11. Ik kan data uit een REST API filteren, sorteren of doorzoeken door query parameters aan te passen 🥞

> https://github.com/lynnvdbo/connect-your-tribe-squad-page/blob/cf2e728bff4fbc0ec6ec21c8b12e769ed75285d0/server.js#L85-L101

12. Ik kan uitleggen wat Liquid doet, wat een view is, wat server-side rendering inhoudt en hoe ik data aan een view meegeef om dynamische HTML te renderen 🤓

> https://github.com/lynnvdbo/the-web-is-for-everyone-interactive-functionality/tree/main/views

13. Ik weet hoe ik in Liquid partials kan maken en gebruiken, en data mee kan geven aan partials 🥞

> https://github.com/lynnvdbo/the-web-is-for-everyone-interactive-functionality/tree/main/views/partials

14. Ik weet hoe ik verschillende Liquid filters toe kan passen en waar ik kan vinden hoe ze werken 🥞

> https://github.com/lynnvdbo/the-web-is-for-everyone-interactive-functionality/blob/1bc8e087cb1b4c2da7edc7a983ce6649d9c41d8f/views/artikel.liquid#L46

> bron https://liquidjs.com/filters/overview.html

15. Ik heb een strategie voor het debuggen van dynamische data in Liquid views met het json filter 🤓

16. Ik weet wat control flow in Liquid is, en hoe ik if en for loops kan gebruiken in een Liquid view 😅🤓

> Geen idee wat control flow in Liquid is

> if en for loops https://github.com/lynnvdbo/connect-your-tribe-squad-page/blob/cf2e728bff4fbc0ec6ec21c8b12e769ed75285d0/views/bijnaam.liquid#L37-L49
 
17. Ik weet wat variabelen, objects, functions, keywords, arrays, strings, statements en expressions zijn in JavaScript 😅🤓

18. Ik snap wat de async en await keywords doen in JavaScript code, en wat die te maken hebben met promises 🤓

> je kan geen await gebruiken zonder async 

> https://github.com/lynnvdbo/the-web-is-for-everyone-interactive-functionality/blob/1bc8e087cb1b4c2da7edc7a983ce6649d9c41d8f/server.js#L115-L119

19. Ik begrijp het verschil tussen client-side JS en server-side JS en kan uitleggen waarom JS in browsers onbetrouwbaarder is dan NodeJS 😅

> client-side js wordt uitgevoerd in de webbrowser van de gebruiker en server-side js wordt op de server (Node.js) uitgevoerd

20. Ik kan gebruikers via een formulier data met een POST naar mijn server laten sturen, dit bewaren in een variabele en gebruiken in views 😅

> https://github.com/lynnvdbo/the-web-is-for-everyone-interactive-functionality/blob/1bc8e087cb1b4c2da7edc7a983ce6649d9c41d8f/server.js#L154-L179

21. Ik kan naar de server gePOSTe formulier data bewaren in een REST API en weet die weer terug te vinden via een filter 😅

22. Ik weet hoe ik Content First en mock data in kan zetten om snel een HTML prototype te maken met server-side code 🤓

> https://github.com/lynnvdbo/the-web-is-for-everyone-interactive-functionality/blob/1bc8e087cb1b4c2da7edc7a983ce6649d9c41d8f/server.js#L8-L43

23. Ik weet hoe ik verschillende UI states uit de UI stack kan verwerken in mijn views, en hoe ik daarin feedforward en feedback mix 😅

24. Ik weet dat ik niet weet hoeveel verschillende devices, operating systems, browsers, versies en varianten daarvan er in gebruik zijn en wat dat betekent voor testen 😅

25. Ik weet wat Progressive Enhancement betekent, en ken minimaal vijf strategieën om dat toe te passen in mijn HTML, CSS en JS, waaronder feature detection 😅

> 1. CSS Cascade

> 2. Feature detection in CSS: @supports

> 3. Media Queries in CSS: @media

> 4. Feature detection in JS

> 5. Verberg UI waar je JS voor nodig hebt, en toon deze met JS

> 6. Gebruik binnen HTML zelf Progressive Enhancement

> 7. Polyfills




    

       

        

        

        

       

        









