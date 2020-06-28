> Aangezien er in de rubric veel criteria staat in het Nederlands gaat deze wiki hier in het Nederlands verder. Ik heb uit de rubrics criteria overgenomen waar mijn aandeel het duidelijkst uit voor komt.

## Rubric
### WAFFS 
#### De code bevat geen syntaxfouten en is netjes opgemaakt
Damian en ik hebben duidelijke namen voor functies en variabelen afgesproken. Ondescheid in camelcase en snakecase voor functies en constante variabelen. Dit hebben we gedaan om een goede code consistenter te hebben, beter begrip voor andermans code en kan bugs verkomen.

#

#### Code is correct gescoped en opgedeeld in modules die overeen komen met het actor diagram.
We hebben ook goed nagedacht over een goede applicatiestructuur. We gebruiken MVC en delen onze views en CSS in in componenten. Routing en controllers staan los van elkaar. Hierdoor hebben we een goede seperation of concerns en is onze code ook modulair opgebouwd. Ik heb er voor gezorgd dat sommige functies door andere controllers gebruikt kunnen worden.

##### Branches en code reviews
Ik heb met Damian afgesproken dat we voor elke issue een nieuwe branch aanmaken. Nadat de issue klaar is moet er een pull request gedaan worden. De ander gaat dan eerst de code nakijken en dan mergen als het goed is of een conversation starten wanneer er iets niet goed is. Damian en ik hebben hierdoor al veel slordigheden opgelost, waardoor op de master altijd cleane code staat.

#

#### JSON data kan met een asynchrone request worden opgehaald uit een API
We gebruiken hiervoor de API die de klant heeft opgeleverd. We slaand de data op een andere manier op om de performance en reliability te optimaliseren en schaalbaarheid the waarborgen.

#### Routing & states kunnen, al dan niet met een micro library, worden gemanaged 
Ik gebruik routing, zodat de gebruiker niet meteen gevraagd wordt om de camera aan te zetten zonder eerst interactie te hebben gehad met de app. 

#

#### State management
Via JS heb ik een component gemaakt die wordt getoond op de homepage als er iets in je local storage staat. Als je offline bent of als je geen JS aan hebt staan krijg je een melding en past de UI zich hieraan aan, zodat de gebruiker niet naar pagina's kan die toch niet meer werken (Zonder JS of Internet)

---

### CSS to the rescue
Onze case had vooral een erg technische uitdaging met Machine learning en OCR. De web app blinkt daarom niet uit in de vormgeving. Ik heb geprobeerd alsnog de web app een goede professionele uitstraling te geven en ik heb wel veel tijd besteed om de CSS modulair op te zetten.

#### You can show that you can use the cascade, inheritance and specificity in your project
CSS is opgebouwd in componenten en is pre-processed. Ik heb componenten gemaakt voor de basis-styling / classes en zo nodig gebruik ik die later weer. Ik gebruik BEM als CSS convention. Goeie modulaire CSS vind ik belangrijk om je CSS overzichtelijk te houden en makkelijk kan uitbouwen / onderhouden

##### Responsive
De pagina's waar ik aan heb gewerkt zijn helemaal responsive (home en zoeken).

---

### Browser tech
#### Student laat zien hoe Progressive Enhancement toe te passen in Web Development
De OCR techniek werkt niet zonder JS. We hebben er daarom voor gezorgd dat er naast de scanner ook het handmatig zoeken werd ontwikkeld. 

#

#### Fallbacks toepassen
Ik heb er voor gezorgd dat de UI zich aanpast op basis van de mogelijkheden die er zijn (wel/geen internet of wel/geen JS).

#### Kleurgebruik en leesbaarheid
Ik heb gekozen voor duidelijk leesbare text door rekening te houden met contrast, kleurgebruik en lettergrootte. Ik heb het getest met kleurenblindheids filters. Damian heeft er nog eens getest met een screenreader. Je kunt door alles heen tabben. Dit is belangrijk om de web app toegankelijk te houden en de app moet ook goed te gebruiken moet zijn wanneer je buiten bent.

---

### Progressive web apps
#### Je snapt het verschil tussen client side en server side renderen en kan server side rendering toepassen voor het tonen van data uit een API
Op de client lezen we via OCR de image uit. Op de server verwerk ik de data om het juiste medicijn terug te krijgen. Op de server willen we geen zware taken uitvoeren, anders kan deze overbelast raken, wanneer veel mensen tegelijkertijd een medicijn proberen te scannen. OCR op de client is ook niet optimaal, omdat zeker onze doelgroep, waar veel oudere mensen tussen zitten, vaak geen telefoon hebben met sterke hardware. Dit kan ervoor zorgen dat het scanner trager wordt. Toch is dit beter dan de server te laten crashen.

#

#### Je begrijpt hoe een Service Worker werkt en kan deze in jouw applicatie op een nuttige wijze implementeren.
Ik heb een service worker gemaakt en een enhancement geschreven in de vorm van de zoekgeschiedenis die ervoor zorgt dat de web app ook offline gebruikt kan worden en geinstalleerd kan worden op elk apparaat. Dit is erg belangrijk voor onze gebruiker omdat medicijn informatie altijd beschikbaar moet zijn, ook wanneer er geen internet is. Dit scenario kan vooral veel voorkomen in het buitenland. 

De service worker slaat ook niet alleen HTML pagina's op, maar ook andere bestanden die niet vaak veranderen, zoals fonts en afbeeldingen. Ik sla ook scripts op zodat de enhancements ook offline nog werken. Hiervoor heb ik een omweg gezogd waardoor ik geen gebruik hoefde te maken van CDNs.

---
	
### Real Time Web
#### De app staat online. Uit de documentatie kan worden afgeleid wat het project inhoudt. De data life cycle, real-time events, en externe databron zijn beschreven.

De app wordt gehost op Heroku. Ik heb een DLC gemaakt waar ook de belangrijkste functies en de externe databronnen zijn beschreven. Voor complexe applicaties is goeie documentatie heel erg belangrijk, ook voor de communicatie naar de klant.

#### Er is voldoende real-time functionaliteit om begrip te toetsen. Een groot deel van de functionaliteit is zelf geschreven. Student is in staat online voorbeelden naar zijn/haar hand te zetten. De server houdt een datamodel bij en elke client wordt de juiste data doorgestuurd

De scanner kan real-time informatie ophalen van een medicijn. Ik verdeel de data onder buckets die de medicijnen ranked op populariteit. De medijnen staan in clusters omdat veel medicijnen onder dezelfde naam vallen, bijv paracetamol, maar deze staan versnipperd in de API. Via clusters kan ik de medicijnen groeperen waardoor het zoeken makkelijker wordt. De clusters kijken ook hope erg ze op elkaar lijken. Clusters die meer dan 60% op elkaar lijken refereren naar elkaar. Dit maakt het makkelijker om er clusters bij te zoeken die ook als valide resultaat kunnen gelden.  | de cluster namen kunnen heel erg op elkaar lijken. Aangezien de input vd OCR niet 100% te vertrouwen is moet je er rekening mee houden dat het eerste resultaat niet het juiste resultaat is. Daarom zoek ik er ook nog clusters bij die op elkaar lijken. De buckets zijn bedoeld om de performance verder te verbeteren. Als er een resultaat wordt gevonden in de eerste bucket en het heeft geen clusters die er op lijken kan ik deze meteen teruggeven aand e gebruiker zonder er nog andere clusters bij te zoeken. 

#### Single source of truth 
De database is altijd de single source of truth. De server kan wel proberen de uitkomst van het gescande medicijn te optimaliseren, maar veranderd nooit de waardes van een medicijn. Een Single source of truth zorgt ervoor dat de bron data altijd betrouwbaar is. Mutaties op de data kunnen ervoor zorgen dat de data niet meer klopt. Via de client kan geen data aangepast worden.

---

### Web design
Web design komt het minste in onzer web app terug. Ik heb me wel verdiept wie onze gebruiker is en hier een user scenario voorgeschreven. Naast de reguliere gesprekken met de docunten hebben we ook nog aparte meetings met ze gepland, waar we onze design keuzes valideerden en feedback vroegen. Hierdoor heeft de resultaten pagina's nu 2 design met elk een eigen use case.

Het testen met echte gebruikers is zeker voor deze app erg belangrijk. Zowel om de we app zelf te valideren als om het model te trainen, maar door de beperkte ontwikkeltijd en Corona hebben we de feedback vooral bij de docenten en de klant gehaald.

####  Er is een user scenario geschreven dat aansluit bij de identiteit van de test persoon.
Ik heb een user scenario geschreven om beter te begrijpen wie onze gebruiker precies is.