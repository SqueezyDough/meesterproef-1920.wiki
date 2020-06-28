## Rubric
### WAFFS 
#### De code bevat geen syntaxfouten en is netjes opgemaakt
Damian en ik hebben duidelijke namen voor functies en variabelen afgesproken. Ondescheid in camelcase en snakecase voor functies en constante variabelen. Dit hebben we gedaan om een goede code consistenter te hebben, beter begrip voor andermans code en kan bugs verkomen.

#### Code is correct gescoped en opgedeeld in modules die overeen komen met het actor diagram.
We hebben ook goed nagedacht over een goede applicatiestructuur. We gebruiken MVC en delen onze views en CSS in in componenten. Routing en controllers staan los van elkaar. Hierdoor hebben we een goede seperation of concerns en is onze code ook modulair opgebouwd. Ik heb er voor gezorgd dat sommige functies door andere controllers gebruikt kunnen worden.

##### Branches en code reviews
Ik heb met Damian afgesproken dat we voor elke issue een nieuwe branch aanmaken. Nadat de issue klaar is moet er een pull request gedaan worden. De ander gaat dan eerst de code nakijken en dan mergen als het goed is of een conversation starten wanneer er iets niet goed is. Damian en ik hebben hierdoor al veel slordigheden opgelost, waardoor op de master altijd cleane code staat.

#### JSON data kan met een asynchrone request worden opgehaald uit een API
We gebruiken hiervoor de API die de klant heeft opgeleverd. We slaand de data op een andere manier op om de performance en reliability te optimaliseren en schaalbaarheid the waarborgen.

#### Routing & states kunnen, al dan niet met een micro library, worden gemanaged 
Ik gebruik routing, zodat de gebruiker niet meteen gevraagd wordt om de camera aan te zetten zonder eerst interactie te hebben gehad met de app. 

#### State management
Via JS heb ik een component gemaakt die wordt getoond op de homepage als er iets in je local storage staat. Als je offline bent of als je geen JS aan hebt staan krijg je een melding en past de UI zich hieraan aan, zodat de gebruiker niet naar pagina's kan die toch niet meer werken (Zonder JS of Internet)


### CSS
| Wat        | Hoe           | Waarom  |
| ------------- |-------------| -----|
| You can show that you can use the cascade, inheritance and specificity in your project | CSS is opgebouwd in componenten en wordt je pre-processed. Ik heb componenten gemaakt voor de basis-styling / classes en zo nodig gebruik ik die later weer. Ik gebruik BEM als CSS convention | Goeie modulaire CSS is belangrijk om je CSS overzichtelijk te houden en makkelijk kan uitbouwen / onderhouden |

### Browser tech
| Wat        | Hoe           | Waarom  |
| ------------- |-------------| -----|
| Student kan de core functionaliteit van een use case doorgronden | Na de debrief heb ik een technische opzet gemaakt en ben ik bezig geweest om de scanner functioneel te krijgen | De core functionaliteit is belangrijk om eerst te maken zodat je die later uit kan bouwen. |
| Student laat zien hoe Progressive Enhancement toe te passen in Web Development | Eerste taak was om de app functioneel werkend te krijgen, vervolgens heb ik er de opmaak verbeterd. B  | De app moet voor iedereen te gebruiken zijn, ook wanneer JS het niet doet of de gebruiker geen toegang wil of kan verlenen aan de camera. |
| Student laat zien hoe Feature Detection kan worden toegepast in Web Development | ij het ontwerp heb ik al meteen nagedacht over fallbacks. deze heb ik bijv. voor het activeren vd camera geschreven. | Zie bovenstaande punt |

### Progressive web apps
| Wat        | Hoe           | Waarom  |
| ------------- |-------------| -----|
| Je snapt het verschil tussen client side en server side renderen en kan server side rendering toepassen voor het tonen van data uit een API | Op de client lezen we via OCR de image uit. Op de server verwerk ik de data om het juiste medicijn terug te krijgen | Op de server willen we geen zware taken uitvoeren, anders kan deze overbelast raken, wanneer veel mensen tegelijkertijd een medicijn proberen te scannen |
| Je begrijpt hoe een Service Worker werkt en kan deze in jouw applicatie op een nuttige wijze implementeren. | Ik heb een sw gemaakt die de html pagina's opslaat | Ik heb een sw gebruikt zodat de app offline/met slecht internet kan werken   |
	
### Real Time
| Wat        | Hoe           | Waarom  |
| ------------- |-------------| -----|
| De app staat online. Uit de documentatie kan worden afgeleid wat het project inhoudt. De data life cycle, real-time events, en externe databron zijn beschreven. | De app wordt gehost op Heroku. Ik heb een DLC gemaakt waar ook de externe databronnen zijn beschreven | Voor complexe applicaties is goeie documentatie heel erg belangrijk, ook voor de communicatie naar de klant. |
| Er is voldoende real-time functionaliteit om begrip te toetsen. Een groot deel van de functionaliteit is zelf geschreven. Student is in staat online voorbeelden naar zijn/haar hand te zetten. De server houdt een datamodel bij en elke client wordt de juiste data doorgestuurd	 | De scanner kan real-time informatie ophalen van een medicijn. Ik verdeel de data onder buckets die de medicijnen ranked op populariteit. De medijnen staan in clusters omdat veel medicijnen onder dezelfde naam vallen, bijv paraceatmol, maar deze staan versnipperd in de API. Via clusters kan ik de medicijnen groeperen waardoor het zoeken makkelijker wordt. De clusters kijken ook hope erg ze op elkaar lijken. Clusters die meer dan 60% op elkaar lijken refereren naar elkaar. Dit maakt het makkelijker om er clusters bij te zoeken die ook als valide resultaat kunnen gelden.  | de cluster namen kunnen heel erg op elkaar lijken. Aangezien de input vd OCS niet 100% tye vertrouwen is moet je er rekening mee houden dat het eerste resultaat niet het juiste resultaat is. Daarom zoek ik er ook nog clusters bij die op elkaar lijken. De buckets zijn bedoeld om de performance verder te verbeteren. Als er een resultaat wordt gevonden in de eerste bucket en het heeft geen clusters die er op lijken kan ik deze meteen teruggeven aand e gebruiker zonder er nog andere clusters bij te zoeken. |
| Single source of truth | De database is altijd de single source of truth. De server kan wel proberen de outkomst van het gescande medicijn te optimaliseren, maar veranderd nooit de waardes van een medicijn. | Een Single source of truth zorgt ervoor dat de bron data asltijd betrouwbaar is. Mutaties op de data kunnen ervoor zorgen dat de data niet meer klopt. Via de client kan geen data aangepast worden |

### Web design
| Wat        | Hoe           | Waarom  |
| ------------- |-------------| -----|
| Er is een user scenario geschreven dat aansluit bij de identiteit van de test persoon. | Staat in de wiki | Was handig om beter te begrijpen wie onze gebruiker precies is. |