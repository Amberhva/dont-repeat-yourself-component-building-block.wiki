## Lighthouse test
Voor de footer heb ik een Lighthouse test gedaan. Hier kwam een hele goede score uit. Hieronder licht ik meer toe over mijn testen.

![image](https://github.com/Amberhva/dont-repeat-yourself-component-building-block/assets/112861033/bcfcf61b-4928-49e4-86d2-234203219f85)

### Toegankelijkheid
De website heb ik ook getest op toegankelijkheid. Ik heb de footer meer toegankelijk gemaakt door aria-labels toe te voegen. Verrassend werd de score voor toegankelijkheid lager dan toen ik nog geen aria-labels had toegevoegd. Ook heb ik een aria-label en een alt op de svg gezet zodat dit leesbaar is voor de screenreader. Het enige wat nog verbeterd kan worden:
* Elements with visible text labels do not have matching accessible names - These are opportunities to improve the semantics of the controls in your application. This may enhance the experience for users of assistive technology, like a screen reader. <br>

Wat hiermee wordt bedoeld is dat de aria-label dezelfde tekst heeft als de zichtbare tekst. Dus bijvoorbeeld: 
```html
<button aria-label="Indienen">Indienen</button>
```
Dit heb ik uiteindelijk correct veranderd waardoor ik nu een score van 100 heb voor toegankelijkheid.

![image](https://github.com/Amberhva/dont-repeat-yourself-component-building-block/assets/112861033/ae38636b-64ba-4ab9-bd88-8bc6cce61a00)

### Performance
Uit de performance kwam een uitstekende score. Er is eigenlijk verder niets op aan te merken over de performance. Het enige wat nog verbeterd kon worden was:
* Enable text compression - Text-based resources should be served with compression <br>
Wat hiermee wordt bedoeld is eigenlijk het gebruik van compressietechnieken om de overdracht van tekstuele gegevens over een netwerk efficiënter te maken.

* Reduce unused Javascript - Reduce unused JavaScript and defer loading scripts until they are required to decrease bytes consumed by network activity. <br>
Hier wordt aangegeven om ongebruikte Javascript te verminderen/te verwijderen. 

![image](https://github.com/Amberhva/dont-repeat-yourself-component-building-block/assets/112861033/5a7ea48c-bee4-4316-acc8-9f924f983ce6)

## Progressive enhancement
Voor de progressive enhancement is er verder niet veel aan te doen. Ik had dit aan ChatGPT gevraagd waarop hij antwoordde dat ik ```rel="noopener noreferrer``` gebruik voor linkjes. Dit heeft te maken met de veiligheid en privacy van de gebruiker. Maar omdat er in de footer alleen linkjes staan voor het navigeren op de huidige website, is het niet ter relevantie. Het is alleen ter relevantie bij het openen van externe links in een nieuw venster of tabblad. 

## Responsiveness
De footer is volledig responsive. Zie hieronder:

### Mobiel
![image](https://github.com/Amberhva/dont-repeat-yourself-component-building-block/assets/112861033/a16e352e-24c9-407c-ab0d-ede1835eb797)

### Desktop
![image](https://github.com/Amberhva/dont-repeat-yourself-component-building-block/assets/112861033/211d0990-6241-4c75-b407-bee40e8db377)


## JavaScript disabled
De footer heeft geen JavaScript dus ik wist meteen welk resultaat ik zou krijgen. Maar ik dacht ik ga toch voor de zekerheid testen.. Gelukkig had ik gelijk en werkt de footer nog nadat ik JavaScript disabled heb aangezet. Ik heb een klein onderzoekje gedaan en ik ben achter ```Feature Detection``` gekomen. Dit is een handige manier om te kijken of een browser een bepaalde stuk code support. Als dit niet het geval is, wordt er een andere code gerunt waardoor de browser de website kan blijven werken. Zie hier de bron: [Implementing feature detection ](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Feature_detection)
![image](https://github.com/Amberhva/dont-repeat-yourself-component-building-block/assets/112861033/3c0b75dd-5f8e-43b1-956a-1aefa9d863de)
