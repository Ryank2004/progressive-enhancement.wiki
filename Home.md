## Progressive enhancement

Progressive Enhancement is een (coding) strategy waarmee je er voor kan zorgen dat je website het altijd doet.

1. Eerst bouw je de core functionality van je website in HTML, zo nodig met server-side rendering. De content layer. Zo zorg je er voor dat je website het in de meest eenvoudige vorm goed doet.

2. Daarna voeg je CSS toe voor feedback voor de gebruiker en om de huisstijl toe te passen. Dit noemen we de presentation layer.

3. Tot slot voeg je met CSS en JS extra enhancements toe om de User Experience te verbeteren. Als een browser CSS en/of JS niet ondersteunt valt het terug naar laag 1 of 2, zodat de website altijd werkt.


## De opdracht

Aanpak (per component). Minimaal 3 van de 8

1. Beschrijf in eigen woorden wat dit component is, en wat de core functionaliteit is. Gebruik de demo video om een idee te krijgen.

2. Schets het component en de interactie

3. Laag 1: Onderzoek welke HTML je voor de core functionaliteit nodig hebt, maak hiervan een breakdownschets, en codeer je HTML (gebruik de hints en content in de code die klaarstaat, MDN en CanIUse).

4. Test deze HTML versie op verschillende browsers en devices.

5. Laag 2: Voeg CSS toe, aan de hand van MDN, CanIUse en @supports.

6. Test deze “enhanced” versie op verschillende browsers en devices.

7. Laag 3 en verder: Voeg eventueel meer CSS & JS toe, aan de hand van MDN, CanIUse, @supports en feature detection.

8. Test deze “enhanced” versie(s) op verschillende browsers en devices.

9. Documenteer je experiment.

##  Component 1 (FAQ)


### 1. 
Dit component "veelgestelde vragen" word gebruikt om vragen van de gebruiker direct te kunnen beantwoorden. Zo hoeft de gebruiker niet contact op te nemen met de organisatie om antwoord te krijgen op zijn of haar vraag. Vaak zijn dit ook hele simpele vragen. 
De core functionality van dit component is dat de gebruik de vraag en het antwoord moet kunnen lezen. Verdere animaties en styling is voor de functionaliteit niet nodig.

### 2 & 3. 
Hier een schets van het component. De paarse kleur geeft de interactie weer. De vraag klapt dus uit en het plusje veranderd in een kruisje. Ik heb links van de schets wat HTML neergezet. Dankzij de tip van Krijn in de code heb ik het "detail" element opgezocht. Met dit element kan je automatisch een summary met een pijltje laten zien. Wanneer de gebruiker hierop klikt word de tekst laten zien die erbij hoort.

![IMG_0806](https://github.com/Ryank2004/progressive-enhancement/assets/25478764/b3a65ba3-3728-4654-b3ef-c3674387cb72)

De HTML is vrij simpel. Ik hoopte dat ik in één details element meerdere summaries en p's kon neerzetten. Jammer genoeg moet ik om elke vraag een losse details element zetten zoals:

```html

<details>
    <summary>Wat is frontend development?</summary>
	<p>Een frontend developer ontwerpt en bouwt websites in HTML, CSS en JavaScript. Deze frontend talen leer je bij ons, je hebt dus            geen voorkennis nodig.</p>
</details>
<details>
    <summary>Moet ik al kunnen coderen?</summary>		
	<p>Nee, je hebt helemaal geen voorkennis nodig om te beginnen aan deze opleiding, we kunnen je alles leren! Als je wel al            voorkennis hebt, is dat alleen maar goed, dan kunnen we je helpen je skills te verbeteren en te verdiepen in de stof.</p>
</details>
<details>
    <summary>Wat is een Associate Degree?</summary>	
	<p>Een Associate degree-opleiding is een tweejarige hbo-opleiding op niveau 5. Een Ad slaat een brug tussen het mbo-4 (niveau 4)            en een hbo-bachelor (niveau 6). Met een Associate degree kies je voor een praktijkgerichte hbo-opleiding; je wordt opgeleid            voor een beroep dat aansluit bij de praktijk. In dit geval word je opgeleid tot ‘frontend designer/developer' of kortweg            ‘frontender’. Frontenders ontwerpen en maken interactieve, toegankelijke toepassingen voor het web. Frontenders werken binnen            het gebied van software development, interactieontwerp en digitaal visueel ontwerp.
	   Na afronding van deze tweejarige hbo-opleiding, krijg je een wettelijk erkend hbo-diploma met de graad Associate degree. Met            dit Ad-diploma kun je direct aan de slag in het werkveld of doorstromen naar de bacheloropleiding Communication and Multimedia            Design (CMD).</p>
</details>

```

### 4. 

Bij deze stap ga ik kijken of de eerste laag (HTML) zal werken op verschillende browsers en versies.

Hier zie je dat de details en summary elementen werken op bijna alle versies van elke browser. IE tel ik niet mee. Als je dus echt een hele oude browser hebt kan het niet werken. Dan heb je gewoon pech ;)

<img width="762" alt="Screenshot 2024-03-30 at 18 12 38" src="https://github.com/Ryank2004/progressive-enhancement/assets/25478764/dbaf612d-dc84-4ae4-9482-ee9a0f67520f">

### 5 & 6.

Ik vond de CSS niet lastig, door de tips van Krijn kwam ik er snel achter dat het details element een open en close state heeft. Dit heb ik als volgt gebruik voor het maken van het + icoon met animatie.

```CSS

summary::before {
	content: "+";
	font-size: 2em;
	margin-right: 5px;
	transition: transform 0.2s ease;
	}

details[open] summary::before {
	transform: rotate(45deg);
	}
```

En om de achtergrond kleur te veranderen wanneer de vraag geopend is:
```css

.vraag-1[open] summary {
	background-color: #A675F5;
	}

.vraag-1[open] p {
	background-color: #A675F5;
	}
```

**CanIUse**

Ik loop tegen één probleem aan. Op Chrome overschrijft inline-flex de default settings van het details element. Safari doet dit niet, waardoor ik het kruisje en het pijltje te zien krijg. Waarom is dat?

In Chrome (en de meeste andere browsers die op Blink of WebKit gebaseerd zijn, met uitzondering van Safari), wanneer je een aangepaste stijl zoals display: inline-flex toepast op het <summary> element, overschrijft dit de standaard pijl-indicator volledig. Dit komt omdat Chrome deze indicator als een pseudo-element behandelt dat binnen de rendering-context van het <summary> element valt; als je de weergave wijzigt, beïnvloed je dus ook de zichtbaarheid en het gedrag van deze pijl.

Safari, aan de andere kant, behandelt de standaard pijl-indicator van het <details> element anders. In plaats van het te zien als een direct deel van het <summary> element, lijkt Safari het meer als een buitenaanhangsel te behandelen dat niet wordt beïnvloed door de stijlen toegepast op <summary>. Dit betekent dat veranderingen in de weergave-eigenschappen van het <summary> element niet noodzakelijk invloed hebben op de zichtbaarheid van de pijl in Safari.

```CSS

summary::-webkit-details-marker {
    display: none; /* Probeert de standaard pijl in Chrome en sommige versies van Safari te verbergen */
}

```

Het gebruik van de CSS-regel summary::-webkit-details-marker { display: none; } werkt om de standaardpijl in browsers zoals Safari en Chrome te verbergen door zich te richten op een specifiek pseudo-element, namelijk ::-webkit-details-marker. Dit pseudo-element wordt gebruikt door browsers die de WebKit- en Blink-renderingengines gebruiken (waaronder Safari en Chrome) om de standaard pijlindicator weer te geven die verschijnt naast het <summary> element binnen een <details> element.


### 7 & 8.

Bij dit component is het niet van toepassing om nog meer CSS of eventueel JS toe te voegen. Krijn zei in de code al dat je dit component helemaal in CSS en HTMl kon maken. Dat heb ik ook gedaan.

