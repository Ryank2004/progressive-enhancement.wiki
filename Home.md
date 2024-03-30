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


1. Dit component "veelgestelde vragen" word gebruikt om vragen van de gebruiker direct te kunnen beantwoorden. Zo hoeft de gebruiker niet contact op te nemen met de organisatie om antwoord te krijgen op zijn of haar vraag. Vaak zijn dit ook hele simpele vragen. 
De core functionality van dit component is dat de gebruik de vraag en het antwoord moet kunnen lezen. Verdere animaties en styling is voor de functionaliteit niet nodig.

2 & 3. Hier een schets van het component. De paarse kleur geeft de interactie weer. De vraag klapt dus uit en het plusje veranderd in een kruisje. Ik heb links van de schets wat HTML neergezet. Dankzij de tip van Krijn in de code heb ik het "detail" element opgezocht. Met dit element kan je automatisch een summary met een pijltje laten zien. Wanneer de gebruiker hierop klikt word de tekst laten zien die erbij hoort.

![IMG_0806](https://github.com/Ryank2004/progressive-enhancement/assets/25478764/b3a65ba3-3728-4654-b3ef-c3674387cb72)

4
