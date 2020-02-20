# HFD. 1 THE ABC OF PROGRAMMING

**SCRIPT**
Series of instructions that the computer can follow in order to achieve a goal.
Flowchart maken helpt.

**MODELS**
Computer makes models of the world using data. 

**OBJECTS & PROPERTIES**
Object (things)
Elk fysiek ding in de wereld kan gezien worden als een object. (Dus hotel en car in voorbeeld)
Programmers might say that there is one instance of the hotel object, and two instances of the car object.

Each object can have its own:
-Properties
-Events
-Methods.
Samen vormen ze een working model van dat object.

**Properties**
De karaktereigenschappen van het object (zoals kleur, speed, fuel, rooms, name, pool, etc)
Elke eigenschap heeft een name and value (naam en waarde), en elke name and value paren vertellen je iets over elke individuele instance of the object.

**EVENTS**
Hoe je interact with each type of object. 
(auto, 2 pedalen. De een geeft gas, de ander remt je af).
(Als je op ‘contact link’ klikt op website, dan brengt het je naar contact formulier)

An Event is the computer’s way of sticking up it hand to say, “Hey, this just happened!”

Programmers kiezen welk event ze aanspreken (dus gaspedaal, of rempedaal bijv.) Wanneer het event gebeurd, kan dat event gebruikt worden om een specifieke section of the code te triggeren.

Scripts gebruiken vaak verschillende events om verschillende types of functions the triggeren. 

So script will state which events the programmer wants to respond to, and what part of the script should be run when each of those events occur.

**METHODS**
Methods laten zien hoe mensen (of andere dingen) interacten met een object in de echte wereld.

Bijvoorbeeld vragen of instructies die:
-	Die je iets vertellen over het object
-	De waarde van een of meer van het object eigenschappen veranderen. 

De code voor een methode kan bestaan uit heel veel instructies dat samen 1 taak laten zien.
Wanneer je een methode gebruikt, hoef je niet altijd te weten hoe je een taak haalt; je moet weten hoe je de vraag moet stellen en hoe je antwoorden moet interpreteren die je binnenkrijgt. 

(Wordt vaak aan hotel gevraagd of er nog kamers vrij zijn, om dit te antwoorden, kan er een model geschreven worden die het aantal boekingen aftrekt van het totaal aantal kamers. 
Bijv.  method: makeBooking()  What it does: Increases value of bookings property.

**PUTTING ALL TOGETHER**
Computers use data to create models of things in the real world. The events, methods, and properties of an object all relate to each other. Events can trigger methods, and methods can retrieve or update an object’s properties.

**DOCUMENT OBJECT**
(Wat in een window zit (onder de url bar etc))
Met document object, kan je de toegankelijkheid en content veranderen die users zien op de webpagina en reageert op hoe ze ermee interacten.

Document object heeft:
Properties:	karakters van de current web page (zoals titel van de pagina)
Methods:	Uitvoeren van taken die geassocieerd zijn met document currently loaded in the browser (Such as getting information from a specified element or adding new content)
Events:	Je kan reageren op events, such as a user clicking or tapping on an element.

Omdat dit op elke webbrowser de document object op dezelfde manier gebruikt wordt, hebben de mensen die de browser hebben gemaakt alvast:
-	Eigenschappen toegevoegd die je toegang geven om meer te weten te komen over de current page in the browser.
-	Methods geschreven waarmee u veelvoorkomende taken kunt bereiken, die u waarschijnlijk met een HTML-pagina wilt doen.

The document object is just one of a set of objects that all major browsers support. Wanneer een browser een model maaks voor een webpagina, dan maakt het niet enkel een document object, maar het creeert ook een nieuw object voor elk element op de pagina. (staat beschreven in hoofdstuk 5 – document object model)



**HOE ZIET EEN BROWSER EEN WEBPAGINA?**

1. The browser receives an HTML page.
2. It creates a model of the page and stores it in memory.
3. It shows the page on screen using a rendering engine.

HTML code, wat bovenaan staat <!DOCTYPE html> is een document object, which represents the whole document.
Onder het document object wordt elke box een node genoemd. Elk van deze nodes is een ander object. 

Alle grote browsers gebruiken een JavaScript interpreter (or scripting engine), to translate your instructions (in JavaScript) into instructions the computer can follow.
In an interpreted programming language, like JavaScript, each line of code is translated one-by-one as the script is run.

To make web pages interactive, you write code that uses the browser’s model of the web page.
Programmers can write code to say “When this event occurs, run that code.”

HOW DO I WRITE A SCRIPT FOR A WEB PAGE?

**HTML = structuur, geeft semantiek, content layer. (.html)
CSS = lay out, uiterlijk, presentation layer. (.css)
Javascript = Gedrag, interactief maken, behavior layer. (.js)**

These 3 layers together form the basis of a popular approach to building web pages is called progressive enhancement.

****HTML ONLY
Werkt op alle devices, voor iedere user toegankelijk, laadt snel on slow connections.

**HTML + CSS**
Css apart doen van HTML houdt de layout van de content af. 
Je kan 1 stylesheet voor alles gebruiken – laadt dan sneller en makkelijker om aan te passen.
Meerdere stylesheets – to create different views of the same data.

**HTML + CSS + JAVASCRIPT**
Gescheiden houden van deze 3 betekent dat de pagina nog steeds werkt als de javascript niet geladen kan worden. Je kan ook dezelfde code hergebruiken op meerdere pagina’s (maakt de site sneller om te laden en is makkelijker om aan te passen.)

**Om een JavaScript bestand te linken aan je HTML bestand, zet je dit in je HTML.**
`<script src="js/add-content.js"></script>`
`Of JavaScript in het HTML bestand zelf (niet aan te raden, ivm scheiden)`
`<script>document.write('<h3>Welcome!</h3>');</script>`

**HOE GEBRUIK JE OBJECTS & METHODS**

`Document.write(‘Good afternoon!’);`

**Document = een object**
Document represents de hele webpagina. Alle web browsers implemented dit object, en je kan het gebruiken door het gewoon de naam te geven. Het woordje document is het object.

**. = member operator**
Document heeft meerdere methods and properties. Ze zijn bekend als de members van dat object. Je kan de members toevoegen door een punt tussen het de objectnaam en de member die je toe wilt voegen. Dit heet een member operator.

`write(‘Good afternoon!’);` = een method
The write() method of the document object allows new content to be written into the page where the <script> element sits.

`‘Good afternoon!’ `= parameters
Wanneer een method informatie vereist in order to work, deze data moet je dan tussen de haakjes zetten.

Elk stukje van infomatie is called a parameter van de method. In this cade, the write() method moet weten wat hij moet schrijven op de pagina.

Achter de schermen, gebruikt de browser nog veel meer codes, maar je hoef die niet te weten hoe de browser dat doet. Je moet enkel weten how to call the object and method, and how to tell it the information it needs to do the job you want it to. 

JavaScript runs waar het is gevonden in de HTML.
(zet je het onder de `<p>`, dan komt het onder de `<p>` te staan, etc.) Dit kan effect hebben op de loading time of pages. (*JavaScript is een tekst-file net zoals CSS en HTML.)

# HFD 2. BASIC JAVASCRIPT INSTRUCTIONS

**STATEMENTS**
Script is een series van instructies die een computer 1 bij 1 kan volgen.
Elke individuele instructie of stap is bekend als een statement.
Statements should end with a semicolon (puntkomma)
De {} geven het begin en einde aan van een code block. (elk code blok kan bestaan uit meerdere statements)

JavaScript is **hooflettergevoelig**. Daarom hourNow ipv HOURNOW of HourNow.

***Statements** zijn instructies en elke start op een nieuwe regel. Het is een individuele instructie. De puntkomma geeft ook aan wanneer een stap over is, zodat het naar de volgende stap gaat.

***Statements** kunnen georganiseerd worden in code blocks. 
Dit doe je door curly braces `{}` om de statement te zetten – code blocks.
De closing curly brace is niet gevolgd door een puntkomma. Wordt vaak gebruikt om meerdere  statements te groeperen. Het is om het meer te organiseren en om het leesbaarder te maken.

**COMMENTS**
Om uit te leggen wat je codes doen.
Om je code makkelijker te lezen en te begrijpen. Kan jezelf en andere helpen die je codes lezen.
-	Meer dan 1 regel uitleg? Dat heet een multi-line comment. /* dsdfsdeawdewefe */
-	1 regel uitleg? Dat heet een single-line comment. Zet // voor de uitleg. Van wat de code doet. 

Handig als je na een lange tijd weer terug gaat kijken op je codes.

**VARIABLE**

Het zal tijdelijk de stukjes informatie opslaan die het nodig heeft om zijn werk te doen, dat is een variabele. Wanneer je de pagina verlaat, vergeet de browser de info.

Het is zoals een muur uitrekenen hoe groot die is.
`Width x height = area`.
Dan moet je de computer hele gedetailleerde instructies geven, zoals:
1. Remember the value for width;
2. Remember the value for height;
3. Multiply width by height to get the area;
4. Return the result to the user.
In deze case zal je de variabeles gebruiken om de values for width en height te ‘remember’.

Een variabele is een goede naam voor dit concept, omdat de data dat in de variabele zit kan veranderen, each time a script runs.
Variables can be used to represent values (waarden) in your script that are likely to change. The result is to be calculated or computed using the data stored in the variables.

Het gebruik van variables om numbers or other kinds of data te laten zien, lijkt op het concept van algebra (where letters are used t orepresent numbers).
1 verschil. Het ‘gelijkteken’ (equals sign) doet iets heel anders bij programmeren. 

**VARIABLES: HOW TO DECLARE THEM**
Voordat je een variable gebruikt, moet je aankondigen dat je het wilt gaan gebruiken. Dat houdt in dat je een variabele maakt en het een naam geeft. Daarmee declare je de variabele.

`var quantity;`

**var** = variable keyword
**quantity** = variable name (soms ook identifier genoemd)

Heeft het meer namen dan 1? Dan is het geschreven is camelCase. Eerste letter is dan in kleine letter en de woorden daarna beginnen met een hoofdletter.

**VARIABLES: HOW TO ASSIGN THEM A VALUE**
Wanneer je een variabele hebt gemaakt, kan je aangeven welke informatie de variabele moet opslaan. 

`quantity = 3;`
= = assignment operator
3 = variable value (waarde van variabele)

Je kan de variabele nu bij zijn naam gebruiken. Wanneer mogelijk, moet een variable name het soort data wat de variable opslaat omschrijven. 
Het **=** teken is een assignment operator. Dat wilt zeggen dat je een waarde aan de variabele gaat toewijzen. Het is ook gebruikt om de waarde van een variabele bij te werken. 
Als je nog geen waarde hebt toegewezen aan een variabele, dan zeggen programmers dat de waarde ongedefinieerd is (undefined).

Wanneer een variabele vastgesteld is, dan kan het effect hebben op de vraag of de rest van het script dit kan gebruiken. Programmeurs noemen dit de reikwijdte van een variabele (scope, p. 98 more information).

**DATA TYPES**

**Numeric data type vb. 0.75**
This handles numbers.
Voor taken voor het tellen van nummers of calculeren van sommen, gebruik je nummers 
0-9. (dus bv 5272, zonder punten en komma’s). Negatieve nummers kan ook (-23678) en decimalen (0.75)
Nummers worden niet enkel gebruikt als rekenmachines, maar ook om screen size uit te rekenen, of moving the position of an element on a page, or setting the amount of time an element should take to fade in. 

**String data type vb. ‘Hi, Ivy!’**
Letters en andere characters. Staan in quotes. Single or double quotes, maar opening en closing quote moeten hetzelfde zijn. Worden gebruikt als je met elke soort tekst werkt. Om nieuwe content in pagina te zetten en ze kunnen bestaan uit HTML markup.

**Boolean data type vb true**
Kunnen twee waardes hebben: false or true.
Boolean data type kan heel helpful zijn.
Zoals bij een lightswitch, het is aan of uit, handig wanneer je wilt bepalen which part of a script should run.

Using a variable to store a number
Voorbeeld:

`Var price;`
`Var quantity;`
`Var total;`

`price = 5;`
`quantity = 14;`
`total = price * quantity`

Nummers zet je niet tussen de komma’s. Tekst wel.

Using a variable to store a string
Voorbeeld:

`Var username;`
`Var message;`
`Username = ‘Molly’;`
`Message = ‘See our upcoming range’;`

Strings moeten tussen komma’s zitten. Quotes should be straight (not curly).
Strings moeten op 1 lijn staan, dus niet met een enter ertussen.

Using quotes inside a string Quotes gebruiken IN een string
Al wil je dubbele quotes gebruiken IN je string, dan gebruik je om de string een enkele quote, en andersom. 

**Escaping the quotation characters**
Hiervoor gebruik je backwards slash dus `\`, voor een quote mark dat in een string zit. 
Dit zegt dat de volgende karakters bij de string horen. Dus voor de quotes zet je een \ neer.

Zoals: message = `‘<a href=\”sale.html\”>25% off!</a>’;`

**Using a variable to store a Boolean**
True or false.
Wordt weergegeven al seen vinkje of kruisje.
1. wanneer de waarde enkel true/false kan hebben. 
Je kan ook aan de waardes on/off, 0/1. True is dan on en 1. False is dan off en 0.
2. Wanneer je code meer dan 1 pad op kan gaan. (flowcharts)

**Shorthand for creating variables**
1. Variables en waardes in dezelfde statement.
`Var price = 5;`
`Var quantity = 14;`
`Var total = price * quantity;`

**2. drie variables worden gedeclareerd op dezelfde regel. Daarna worden er values aan toegewezen.**
`Var price, quantity, total;`
`Price = 5;`
`Quantity = 14;`
`Total = price * quantity`

**3. Twee variables zijn declared en er zijn values aan toegewezen op dezelfde regel. Daarna is er een declared en toegewezen op de volgende regel.**
`Var price = 5, quantity = 14;`
`Var total = price * quantity;`

(weetje: mogen bijvoorbeeld ook strings met nummers naast elkaar staan)

**4. Een variable die refereert naar een element in de HTML pagina. Hierdoor zit het element direct in de variabele.**
`// Write total into the element with id of cost`
`Var el = document.getElementById(‘cost’);`
`El.textContent = ‘$’ + total;`


Is makkelijker om te lezen als je de codes over meer lijnen verspreidt. 

**Changing the value of a variable**
Als je een waarde hebt toegewezen aan een variabele, dat kan je later in hetzelfde document veranderen.

Als je de variabele al eens hebt gemaakt, dan hoef je de var niet nog eens te gebruiken om een nieuwe waarde te geven. Je gebruikt dan de variabele naam, het is teken = (assignment operator) en de nieuwe waarde voor het attribuut.

`Var inStock;`
`Var shippingl`

`inStock = true;`
`shipping = false;`

`/* Some other processing might go here and, as a result, the script might need to change these values */`

`inStock = false;`
`shipping = true;`

**Rules for naming variables**
6 regels die je altijd moet volgen wanneer je een variabele een naam geeft:
1. Naam moet beginnen met letter, dollar teken $ of een lage streep _. Niet met een cijfer.
2. De naam kan een letter, cijfer, dollar teken $ of een lage streep _ bevatten. Je moet geen midden streep - gebruiken of een punt . in de naam.
3. Je kan geen keyword of reserved woorden gebruiken. Keywords zijn speciale woorden die de interpreter vertellen om iets te doen, zoals var, dat is een keyword to declare a variable. 
Reserved words zijn degene die misschien worden gebruikt in future version of JavaScript.
4. Alle variabelen zijn hoofdlettergevoelig. Dus score en Score zijn andere variabelen. Maar het is sowieso slecht om 2 dezelfde naam te geven en te gebruiken voor variabelen.
5. Gebruik een naam die de soort info beschrijft wat in de variabele zit. Bijv. firstName, of lastName.
6. Als de variabele naam uit meer dan 1 woord bestaan, gebruik dan een kleine letter voor het eerste woord en de woorden daarna met de eerste letter een hoofdletter. Je kan ook een lage streep _ gebruiken tussen de woorden. 

**Arrays**
Special type of variabele. Slaat niet 1 waarde op, maar meer.
Als je een list gebruikt, or a set of values that are related to each other. 
Handig wanneer je nog niet weet hoeveel waardes er in een lijst moeten staan. Anders moet je heel veel variabelen aanmaken.
Voorbeeld: shopping list. Elke keer als je een shopping list schrijft, weet je niet hoeveel erin komt.

**Creating an array**
Arrays zijn gescheiden door komma’s en zitten in vierkante haakjes. Ze hoeven niet dezelfde data type te hebben, het mogen strings, numbers and Boolean zijn in dezelfde array.
Voorbeeld:
`Var colors;`
`Colors = [‘white’, ‘black’, ‘custom’];`
Deze manier van een array maken heet ook wel array literal. 
Je kan de values ook op een nieuwe rij zetten, onder elkaar.
Voorbeeld:
`Var colors;`
`Colors = [‘white’, `
   `‘black’, `
   `‘custom’];`

Je hebt ook nog array constructor.
Voorbeeld:
`Var colors = new Array (‘white’,`
			`‘black’,`
			`‘custom’);`
Hierbij geef je het een nieuw keyword: new, met daarachteraan Array();.
Hierin zijn de waardes in haakjes.
Array literal wordt meer aangeraden om te gebruiken dan array contructor. 

**Value in arrays**
Een numbered list begint met nul 0.
Elk item in een array krijgt automatisch een nummer, wat een index heet.
Dit kan je gebruiken om items te specificeren in de array. 
Bij bovengenoemd voorbeeld zouden het dus white, black en custom zijn.

`Index	value`
`0	‘white’`
`1	‘black’`
`2	‘custom’`

Om het derde item terug te vinden, wordt de array naam, samen met het indexnummer tussen vierkante haken vermeld. 
Voorbeeld, variabele naam is itemThree. De value is de derde kleur van de array.
`Var itemThree;`
`itemThree = colors[2];`

Elke array heeft een eigenschap, die wordt ook wel length genoemd, die het aantal items in de array bevat. Hieronder is de variabele numColors genoemd. De waarde is ingesteld to be the number of the items in the array. De naam van de array is gevolgd door een punt . en daarna met het length keyword. 
Voorbeeld:
`Van numColors;`
`numColors = colors.length;`

**Accessing & changing values in an array**
1. je maakt een array. 
`var colors;`
`colors = [‘white’, `
   `‘black’, `
   `‘custom’];`
2. je veranderd het tweede item, van ‘custom’ to ‘beige’
Om toegang te krijgen tot een waarde van een array, zet je achter de array naam de index nummer om het te specificeren, tussen haakjes [].
`colors[2] = ‘beige’;`

**3. Je kan de waarde veranderen, door het item te selecteren en het een nieuwe waarde te geven. (met het = teken en de nieuwe waarde voor dat item).**
Geef het element een id van kleuren.
`Var el = document.getElementById(‘colors’);`

**4. verander het met het derde item van de array.**
`El.textContent = colors[2];`

**Expressions **
Een expression evalueert in 1 value. Er zijn 2 soorten expressions:

**1. Een expressie dat een waarde toewijst aan een variabele.**
`Var color = ‘beige’;`
De waarde van color is nu beige. 

**2. Een expressie die twee of meerdere values, een value teruggeeft.**
Je kan bewerkingen uitvoeren op een aantal afzonderlijke values, om een enkele value te bepalen. Bijvoorbeeld:
`Var area = 3 * 2;`
De value van area is nu 6. Dus het resultaat van de expressie 3 * 2 zit opgeslagen in de variabele genaamd area.

**Operators**
Expressions vertrouwen op dingen die operators heten; zij staan programmeerders toe om een enkele value te maken van een of meerdere values.
Voorbeelden:

**`Assignment operators:`**
`color = ‘beige’;`
De value is nu beige.

**Arithmetic operators**
Basis wiskunde.
`area = 3 * 2;`
De waarde van area is nu 6.

**String operators**
Combineer 2 strings.
`greeting = ‘Hi’ + ‘Molly’;`
De value van greeting is nu Hi Molly. 

**Comparison operators**
Vergelijk twee values en return true or false
`buy = 3 > 5;`
De value van buy is false. 

**Logical operators**
Combiner twee expressions and return true or false
`buy = (5>3) && (2<4);`
De value van buy is nu true  

**Arithmetic operators**
You can use these with numbers.
Addition	+	voegt de ene waarde bij de andere waarde		10+5		15
Substraction	-	Haalt de ene waarde van de andere af		        10 – 5		5
Division	/	Deelt de waardes					10/5		2
Multiplication	*	Verdubbeld twee waardes (= geen x)		        10*5		50
Increment	++	Voegt 1 toe bij the current number			i = 10;		
										i++;		11
Decrement	--	haalt 1 van the current number af			i = 10;
										i--;		9
Modulus	%	Verdeelt twee values en geeft de rest terug		        10 % 3		1
(3x3 = 9, er is dus 1 over om 10 te maken)

**Volgorde van uitvoering**
Meerdere arithmetic operations kunnen in 1 expression zitten, maar je moet weten in welke volgorde.
Multiplication * en division / moeten voor addition + en substraction -. Dit kan effect hebben op de cijfers die je verwacht te zien.
Om de volgorde te veranderen, plaats dan de som die je eerst berekent wilt hebben, in haakjes. Dus total = `(2+4)*10;`

**Using arithmetic operators**
`var subtotal = (13 + 1) * 5;	// Subtotal is 70		Numbers to calculate`
`var shipping = 0.5 * (13 + 1);	// Shipping is 7`

`var total = subtotal + shipping; // Total is 77		Total is calculated `

`var elSub = document.getElementById(‘subtotal’);		Zodat de resultaten op het scherm `
`elSub.textContent = subtotal;				komen.`
 
`var elSub = document.getElementById(‘shipping’);`
`elSub.textContent = shipping;`

`var elSub = document.getElementById(‘total’);`
`elSub.textContent = total;`

**String operators**
Er is maar 1 string operator, het + symbol. To join the string on either side of it.
Programmeerders noemen het process van het samenjoinen van 2 strings of meer om 1 string te maken, concatenation. 

`var firstName = ‘Ivy’;`
`var lastName = ‘Stone’;`
`var fullName = firstname + lastname;`

**Cijfers mixen met strings**
Als je quotes om een cijfer zet, is het een string. 
`var cost1 = ‘7’;`
`var cost2 = ‘9’;`
`var total = cost1 + cost2;`
Totaal zou 79 zijn.

**Als je een nummer wilt toevoegen aan je string, dan wordt het nummer echt deel van de string. bijv voor huisnummer, dan kan je dit doen:**
`var number = 12;`
`var street = ‘Ivy Road’;`
`var add = number + street;`
Samen zou het 12Ivy Road zijn.

**Als je arithmetic operators in een string zet, dan resulteert dat normaalgesproken in een NaN, dat betekent, not a number.**
`var score = ‘seven’;`
`var score2 = ‘nine’;`
`var total = score * score2;`
`Resulteert in NaN.`

**Hoe gebruik je string operators nou**
`var greeting = ‘Howdy  ‘;			`
`var name = ‘Molly’;`

`var welcomeMessage = greeting + name + ‘!’;`

`var el = document.getElementById(‘greeting’;`
`el.textContent = welcomeMessage;`

De spatie na ‘Howdy  ‘; zorgt ervoor dat er een spatie tussen Howdy Molly zit op het scherm. Je kan het ook zo doen: greeting + ‘  ‘ + name















Extra uitleg:

/* Tijd om opgedane kennis toe te passen.
‘document’ is het object waarmee je vanuit Javascript de DOM-boom kan aanspreken. ‘querySelector()’ is de methode van object document om het eerste Element van de DOM-boom te vinden dat wordt geïdentificeerd door de opgegeven css-selector .
*/

Console
Before you learn about data types and methods, you need to know how to print values to the console. The console is a tool that developers use to record the output of their JavaScript programs.
The console.log() command is used to print, or log, text to the console. Consider the following example:
console.log("Hello!");

Properties
When you introduce a new piece of data into a JavaScript program, the browser saves it as an instance of the data type. An instance is an individual case (or object) of a data type.
JavaScript will save a new piece of data, like 'Hello', as a string instance in the computer's memory. Another example, the number 40.7, is stored as an instance of the number data type.
An instance, like the string 'Hello', has additional information attached to it.
For example, every string instance has a property called length that stores the number of characters in it. You can retrieve property information by appending the string with a period and the property name:
console.log('Hello'.length);
In the example above, the value saved to the length property is retrieved from the string, 'Hello'. The program prints 5to the console, because Hello has five characters in it.

console.log('Teaching the world how to code'.length);

console.log('Hello'.toUpperCase()); // 'HELLO' console.log('Hey'.startsWith('H')); // true
Let's look at each line separately:
•	On the first line, the .toUpperCase() method is called on the string instance 'Hello'. The result is logged to the console. This method returns a string in all capital letters: 'HELLO'.
•	On the second line, the .startsWith() method is called on the string instance "Hey". This method also accepts the character 'H' as an input between the opening and closing parentheses. Since the string 'Hey' does start with the letter 'H', the method returns the boolean true.
Handige site voor methods en properties console.log:
-	https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/prototype
-	https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math
-	https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number


Bijvoorbeeld: 
console.log('    Remove whitespace   '.trim());
met .trim haal je de overige whitespace weg van wat je in console heb gezet.

console.log('Codecademy'.toUpperCase())
Codecademy komt in hoofdletters in console te staan.

Methods zijn dus bijvoorbeeld de .toUpperCase() en .trim().

Als je enkel de method wilt aanspreken:
Libraries
Instance methods, by definition, require that you create an instance before you can use them. What if you want to call a method without an instance? That's where JavaScript libraries come in. Libraries contain methods that you can call without creating an instance.
One such collection contains mathematical methods, aptly named the Math library.
Let's see how you call the .random()method from the Math library:
console.log(Math.random()); // random number between 0 and 1
In the example above, we called the .random() method by appending the library name with a period, the name of the method, and opening (() and closing ()) parentheses. This method returns a random number between 0 and 1. This code prints a random number between 0 and 1.
To generate a random number between 0 and 50, we could multiply this result by 50, like so:
Math.random() * 50;
The answer in the example above will most likely be a decimal. To ensure the answer is a whole number, JavaScript provides a built-in method called Math.floor(). Math.floor() takes a decimal number, and rounds down to the nearest whole number. You can use Math.floor() to round a random number like this:
Math.floor(Math.random() * 50);
In this case:
1.	Math.random generates a random number between 0 and 1.
2.	We then multiply that number by 50, so now we have a number between 0 and 50.
3.	Then, Math.floor rounds the number down to the nearest whole number.

If/else statement voorbeeld:
var isSoccerFan = true;
if (isSoccerFan = true) {
  console.log('Goal');
} else {
  console.log('No goal!');
}

There are two comparisons you might be familiar with:
•	Less than: <
•	Greater than: >
You may also recognize these:
•	Less than or equal to: <=
•	Greater than or equal to: >=
These comparisons evaluate to true or false.

let hungerLevel = 10; 
if (hungerLevel > 7) {
  console.log('Time to eat!');
} else {
  console.log("Let's eat later!");
}
Comparison Operators II
There are two more useful comparisons we can make. Often, we might want to check if two things are equal to each other or if they are not.
1.	To check if two things equal each other, we write === (three = signs in a row).
2.	To check if two things do not equal each other, we write !== (an exclamation with two = signs in a row).
It can be confusing when to use one =sign and when to use three === signs. Use a single = to assign a value to a variable. Use ===to compare the values of two different variables.

We can translate certain thoughts into JavaScript code such as, "Are these things equal?" with ===, or, "Is one thing greater than another thing?" with >.

Review: Control Flow
Way to go! We just learned a lot of control flow concepts:
•	if/else statements make binary decisions and execute different code based on conditions.
•	All conditions are evaluated to be truthy or falsy.
•	We can add more conditional statements to if/else statements with else if.
•	switch statements make complicated if/else statements easier to read and achieve the same result.
•	The ternary operator (?) and a colon (:) allow us to refactor simple if/else statements.
•	Comparison operators, including <, >, <=, and >= can compare two variables or values.
•	After two values are compared, the conditional statement evaluates to true or false.
•	The logical operator && checks if both sides of a condition are truthy.
•	The logical operator || checks if either side is truthy.
•	The logical operator !== checks if the two sides are not equal.
•	An exclamation mark (!) switches the truthiness / falsiness of the value of a variable.
•	One equals symbol (=) is used to assign a value to a variable.
•	Three equals symbols (===) are used to check if two variables are equal to each other.

Queryselector = net zoiets als selector bij CSS. Hij koppelt er geen styling aan maar js.
Function = doet het pas als je hemt aanroept. Door naam functie in te toetsen, zoals verwerkFormulier();
Event.preventDefault = dat de pagina niet constant blijft laden, voorkomt dat ie m opstuurt.
.addEventListener = oor. Gaat luisteren, is er een submit? Bijvoorbeeld. Als je op submit klikt dan gaat hij het verwerkFormulier uitvoeren.

Variabelen
Datatypes
Expressions
Arrays
& Functies

Function:	Een groep van statements (1 instructie per keer) samen die een speciale task uitvoeren. Het houdt statements verborgen, maar als je op een pagina element drukt dan pas gaat hij de functie uitvoeren.
	
	Wanneer je een functie later wilt uitvoeren, en je de functie dan wilt aanspreken, heet dat ‘calling’ the function.
	Stukjes informatie doorgeven aan een functie heten parameters bv breedte x lengte, om iets uit te rekenen.
Als je verwacht dat de functie je een antwoord terug geeft, heet dit een return value.

Je geeft aan dat het een functie is door het woord: function. Je geeft een functie een naam met 2 haakjes (). De statement zit daarna in een code block, curly brackets {}. 

Function sayHello() {
	Document.write(‘Hello!’);
}

Function = function keyword
sayHello = function name
Document.write(‘Hello!’); = code block (in curly brackets)

Functions store de codes die een taak moeten doen, en het script kan de functie vragen om de taak uit te voeren, wanneer dat nodig is.
Als meerdere delen van het script dezelfde taak moeten doen, dan hoef je niet alles te herhalen, dan gebruik je een functie om dat te doen (en reuse the same code).

Calling function
Om een functie op te roepen om iets te gaan doen. Dit kan je met 1 regel code doen.
Je gebruikt de functie naam met haakjes. Je kan de functie zo vaak als je wilt oproepen om de functie uit te gaan voeren. 

sayHello();
sayHello();  = function name
Voorbeeld:
1. Function sayHello() {
3.	document.write(‘Hello!’);
}
// Code before hello..
2. sayHello();
4. // Code after hello..

1. De functie stored de instructies voor taken.
2. Wanneer je wilt dat hij de functie uit gaat voeren ergens in het script, roep je de call function.
3. De functie voert het blok daar uit, in dat code blok.
4. Wanneer het klaar is, gaat de code verder van waar hij is gecallt.


Function getArea(width, height) {
     Return width * height;
}

In dit geval geef je aan dat dat wat je wilt uitrekenen een breedte en een hoogte heeft (wat een vierkant maakt), dus de omtrek. Daaronder ga je het uitrekenen. (je geeft dus aan je de muren uit wilt rekenen. 

Soms heeft een functie specifieke informatie nodig om een taak uit te voeren. In dat geval geef je de functie parameters. Zij gedragen zich als variabelen.

De function gaat berekenen en retourneert het oppervlakte van de rechthoek terug.
Wanneer je een script ontwerpt, dan moet je de informatie die de functie nodig heeft op volgorde dat hij de taak uitvoert, noteren.

Wanneer je een functie oproept die parameters heeft, dan gebruik je de naam van de functie en wat er in de parameters staat. Deze waardes heten argumenten.

Argumenten als waarde
getArea(3,5);
3 wordt gebruikt voor de breedte van de muur en 5 voor de hoogte.



Argumenten als variabele
wallWidth = 3;
wallHeight = 5;
getArea(wallWidth, wallHeight);
Je hoeft de waardes niet specifiek neer te zetten als je de functie oproept. Je kan variabelen gebruiken in plaats van specifiek. 

Parameters = woorden, dus niet heel specifiek. Arguments zijn specifiek, met nummers.

Om iets te berekenen (en daar een resultaat van te zien krijgen) gebruik je calculateArea(). 

Function calculateArea (width, height) {
  Var area = width * height;
  Return area;
}
Var wallOne = calculateArea(3, 5);
Var wallTwo = calculateArea (8, 5);

In de functie, is een variabele met area gemaakt. Hierin zit de berekening van de box.
Het return keyword is gebruikt om een waarde terug te geven, wanneer de functie geroepen wordt. Vanaf return verlaat de intepreteerder de functie. Het gaat terug op de uitspraak die het heeft genoemd. Als er in de functie vervolgafspraken zijn geweest, worden deze niet verwerkt. 

wallOne houdt de waarde 15 in zit, die berekend is door de calculateArea. (3 x 5 = 15)
wallTwo houdt de waarde 40 in zit, zelfde verhaal.
Hierin zie je dat dezelfde functie gebruikt kan worden met verschillende waardes.

Meerdere waardes uit een functie krijgen
Dit kan door een array.
Als voorbeeld een functie die het oppervlakte en volume van een box berekend. 

Function getSize(width, height, depth) {
  Var area = width * height;
  Var volume = width * height * depth;
  Var sizes = [area, volume];
  Return sizes;
}
Var areaOne = getSize(3, 2, 3) [0];
Var volumeOne = getSize(3, 2, 3)[1];

Nieuwe functie is aangemaakt, getSize. De oppervlakte is berekend en gezet in variabele area en de volume is berekend en gezet in de variabele volume. In de variabele sizes zit een array (lijst) met area en sizes (deze kan je later dus afzonderlijk uitrekenen). Met return sizes, krijg je het resultaat teruggekoppeld.

Bij var areaOne, geef je bij [0] aan dat je alleen het eerste van de array uit wilt rekenen, dus de opppervlakte (area). Dan doet hij dus 3 x 2. Bij volumeOne, pakt hij de tweede in de array [1]. Dan pakt hij dus de volume, en doet hij 3 x 2 x 3.

VARIABLE SCOPE

Als je een var in een functie zet, dan kan het enkel gebruikt worden in die functie. Dit heet een local variable of function-level variable. Er wordt gezegd dat het een local scope (bereik) heeft og een function-level scope. De intepreteerder maakt een locale variabele wanneer de functie loopt, en verwijdert het wanneer de functie de taak heeft gefinished. 
Dit houdt in dat:

-	Als de functie twee keer loopt, dan kan de variabele twee verschillende waardes krijgen elke keer.
-	Twee verschillende functies kunnen dezelfde variabele naam hebben zonder een naam conflict.

Als een variabele buiten een functie staat, kan je het overal gebruiken in het script. Dit heet een global variable en heeft een global scope. Global variables zijn gestored in het geheugen zolang de webpage geladen is in de webbroser. Ze nemen dus meer geheugen in, dan local variables en het verhoogt het risico van name conflicts. 

Als het veel geheugen inneemt, kan het traag reageren, waardoor het langer duurt voordat de webpagina reageert op de user.

WHAT IS AN OBJECT
Object groeperen samen een set van variabelen en functies om een model te maken van iets dat je zou herkennen van de echte wereld. In een object nemen variabelen en functies nieuwe namen. 

In een object worden variabelen properties (eigenschappen). Dit vertelt je iets over het object, zoals de naam van het hotel of het aantal kamers dat het heeft. Dit is bij ieder hotel anders. 
Properties hebben een naam en een waarde. Dit de naam van de waarde heet een key. Er kunnen niet twee keys zijn met dezelfde naam. Dit omdat keys worden gebruikt om toegang te krijgen tot de bijbehorende waarde. De waarde van een property kan zijn:
-	String
-	Number
-	Boolean
-	Array
-	Een ander object

In een object worden functies methods. Wanneer het part is of an object. Laat taken zien die geassocieerd zijn met het object. Zoals het checken hoeveel kamers er nog beschikbaar zijn, door het aantal geboekte kamers van het totaal aantal kamers af te trekken.
Waarde van een method is altijd een function.

var hotel = {

name: ‘Quay’,
rooms: 40,
booked: 25,
gym: true,
roomTypes: [‘twin, ‘double’, ‘suite’],
checkAvailability: function() {
  return this.rooms – this.booked;
}
};

CREATING AN OBJECT: LITERAL NOTATION 
Makkelijke manier om een object te maken: literal notation.
Er zijn meerder manieren om een object te maken.

Hierboven gaat het dus om een hotel object. 
Achter elke key zet je een dubbele punt :
Je scheidt elke property en method met een komma ,
In de checkAvailability() method, het this keyword wordt gebruikt om aan te geven dat ze de rooms and  booked properties of this object gebruiken. 
Wanneer je properties aan wilt passen, gebruik dan de regel zoals bij de ‘string’ in quotes en arrays in [].

TOEGANG TOT EEN OBJECT EN PUNTNOTATIE
Je geeft properties of methods toegang tot een object door punten te gebruiken. Je kan ook properties toegang geven door quare brackets [] te gebruiken.

Voorbeeld:
Var hotelName = hotel.name;
Var roomsFree = hotel.checkAvailability();

Hotel is het object en je wilt dus de property/method toevoegen. Dat doe je door er een punt tussen te zetten. De punt is een member operator. De property is een member van het object er links van.

Je kan het ook zo doen:
Var hotelName = hotel[‘name’];
Var roomsFree = hotel[‘checkAvailability’]();

Dit wordt vaak gebruikt wanneer:
-	De naam van de property/method speciale karakters bevat (zoals streepje -)
-	De naam van de property/method een nummer is (technisch toegestaan, maar zou vermeden moeten worden)
-	Wanneer een variabele is gebruikt ipv de property naam. 
Voorbeeld:
Var hotel = {
	Name: ‘Quay’,
	Rooms: 40,
	Booked: 25,
	checkAvailability: function() {
		return this.rooms – this.booked;
	}
};

Var elName = document.getElementById(‘hotelName’);
elName.textContent = hotel.name;

var elRooms = document.getElementById(‘rooms’);
elRooms.textContent = hotel.checkAvailability();

Bij funtion doe je dus rooms – booked. Dan weet je hoeveel er over zijn. This is voor in dit object. Je kan ook hotel.checkAvailability() doen. Want checkAvailability is member van het object hotel. Als deze method parameters nodig heeft, dan kan je ze tussen je haakjes doen (). Net zoals je een argument in een functie zet.

Al heb je meerdere hotels, dan kan je aldoor de name, rooms en booked aanpassen, verder niks. Dus je hebt echt een model gecreëerd. Kopiëren en plakken en die 3 dingen dan aanpassen.   























How does this code work? Functions.
let calculatorIsOn = false; 

const pressPowerButton = () => { 
    if (calculatorIsOn) { 
        console.log('Calculator turning off.'); 
        calculatorIsOn = false; 
} else { 
        console.log('Calculator turning on.'); 
        calculatorIsOn = true; 
} 
}; 

pressPowerButton(); // Output: Calculator turning on. 

pressPowerButton(); // Output: Calculator turning off.
Let's explore each part in detail.
1. We created a function named pressPowerButton. 
•	const pressPowerButton creates a variable with a given name written in camelCase.
•	The variable is then set equal = to a set of parentheses followed by an arrow token () =>, indicating the variable stores a function. This syntax is known as arrow functionsyntax. 
•	Finally, between the curly braces {} is the function body, or the JavaScript statements that define the function. This is followed by a semi-colon ;. In JavaScript, any code between curly braces is also known as a block. 
2. Inside the function body is an if/else statement. 
3. On the last few lines, we call the function by writing its name followed by a semi-colon pressPowerButton();. This executes the function, running all code within the function body. 
4. We executed the code in the function body twice without having to write the same set of instructions twice. Functions can make code reusable!

Parameters

So far our function has not required any input. We can also write functions that accept data. We do this with parameters. Parameters are variables in a function definition that represent data we can input into the function. 
const multiplyByThirteen = (inputNumber) => { 
     console.log(inputNumber * 13); 
}; 

multiplyByThirteen(9); 
// Output: 117




1.	Note on terminology: inputNumber is a parameter, but when we call multiplyByThirteen(9), the 9 is called an argument. In other words, arguments are provided when you call a function, and parameters receive arguments as their value. When we set the value 9 as the argument, we pass a value to the function.

const takeOrder = (topping) => {
  console.log('Order: pizza topped with' + topping);
}

takeOrder(' mushroom');

Antwoord: Order: pizza topped with mushroom

Parameters II
If we can set one parameter, can we set two?
We can set as many parameters as we'd like by adding them when we declare the function, separated by commas, like this:
const getAverage = (numberOne, numberTwo) => { 
    const average = (numberOne + numberTwo) / 2 ; 
    console.log(average); 
}; 

getAverage(365, 27); 
// Output: 196
1.	The getAverage() function has two parameters: numberOne and numberTwo, both entered in the parentheses ().
2.	When we call the getAverage() function on the last line, we include two numbers as the arguments, also separated by commas. 
In this case, we are telling the function to assign numberOne the value of 365 and numberTwo the value of 27. We are passing in 365 and 27 to the getAverage() function.
3.	When getAverage() runs, the function knows what numberOne and numberTwoequal since we passed in two arguments when we called the function. Therefore it evaluates (365 + 27) / 2 and stores the result in the average variable. When logged to the console, the value of the average is 196.
By adding multiple parameters, we can build functions that are more flexible. Now the function has two variables that we can define when we call the function.

const takeOrder = (topping, crustType) => {
  console.log('Order: ' + crustType + ' pizza topped with ' + topping);
};

takeOrder('mushroom', 'thin crust');
takeOrder('spinach', 'whole wheat');
takeOrder('pepperoni', 'brooklyn style');

let orderCount = 0;

const takeOrder = (topping, crustType) => {
  orderCount++;
  console.log('Order: ' + crustType + ' pizza topped with ' + topping);
};

takeOrder('mushroom', 'thin crust');
takeOrder('spinach', 'whole wheat');
takeOrder('pepperoni', 'brooklyn style');

const getSubTotal = (itemCount) => {
  return itemCount * 7.5;
};

console.log(getSubTotal(orderCount));
Antwoord: 22

Function Declarations
Now that we have an understanding of functions in JavaScript, let's take a broader look at the type of functions we'll see. Functions in JavaScript are generally declared as either a function declaration or a function expression. 
A function declaration is a function that is bound to an identifier or name. 
function square (number) { 
return number * number; 
} 
console.log(square(5)); 
// Output: 25.
Function declarations require the keyword function, a name, and a function body. You can identify this by the use of function square() and the {} below. Function declarations do not end in a semi-colon.– Is gekoppeld aan naam of ID.

Function Expressions
A function expression is similar to function declaration, with the exception that identifier can be omitted, creating an anonymous function. Function expressions are often stored in a variable. You can identify a function expression by the absence of a function name immediately trailing the function keyword.
const square = function (number) { 
return number * number; 
}; 
console.log(square(5)); 
// Output: 25.
Also note function expressions end with a semi-colon since they are stored in a variable.
In this lesson, we have primarily been using a type of function expression known as an arrow function. Arrow function syntax is a shorter syntax for a function expression. You can identify arrow functions through the use of parentheses and the arrow token () =>.

const square = (number) => { 
return number * number; 
}; 
console.log(square(5)); 
// Output: 25.
It's important to be familiar with the multiple ways of writing functions, since you will come across these in JavaScript code.

Review Functions
This unit introduced you to functions.
•	Functions are written to perform a task.
•	Functions take data, perform a set of tasks on the data, and then return the result.
•	We can define parameters to be used when calling the function. 
•	When calling a function, we can pass in arguments, which will set the function's parameters.
•	We can use return to return the result of a function which allows us to call functions anywhere, even inside other functions.

Document – html file
Queryselector – naar
+= tekst die er al was, plus meer
Text.content = refereert naar de tekst in de h1.

Document.querySelector(‘.h1element’).textContent += berekendingen(2,25,2[0];
Kan ook de uitkomst van een functie zijn bijv.

sololearn.com

Var el = document.getElementById(‘cost’);
Var costElement = document.querySelector(“#cost”);
costElement.textContent = ‘$’ + total;

Wat er in costElement.textContent komt is deze som: ‘$’ + total.
getElementById moet altijd een ID zijn. Bij querySelector niet, mag ook een class zijn.

=== is zelfde waarde en zelfde type. Dus nummer en nummer, en dezelfde waarde. Niet nummer en string bijv.
== is dezelfde waarde.
!= is het niet. 1 != 3, 1 is niet 3.
&& moet aan allebei de voorwaarden voldoen.  
|| is of. Een van voorwaarden moet waar zijn.

Return moet altijd op t einde van de functie. Alles daarna doet hij namelijk niet meer.







Huiswerk opdracht:

function stoplicht(kleur, afstand) {
	if (kleur === ‘groen’){
	ditMoetDeAutoDoen = ‘blijf rijden’;
	}

	Else if (kleur == ‘oranje’){
		if (afstand < 10){
			ditMoetDeAutoDoen = ‘volgas!’;
		}
		Else{
			ditMoetDeAutoDoen = ‘Stoppen’;
	}

	else {
		ditMoetDeAutoDoen = ‘stoppen’
	}

	var ditMoetDeAutoDoen;
	return ditMoetDeAutoDoen;
}

Console.log(stoplicht(‘groen’, 100));


1 = dan zet hij groen in kleur. Dan is kleur groen.
Dubbele == minstens gebruiken voor if else statements.
Als hij niet groen is, dan gaat hij gelijk naar else.
Als je de laatste console.log de kleur veranderd, kan je resultaat zien in je console.
If, als het groen is, doe dan dit. Else if, als er aan deze volwaarden voldoen (is het groen? nee), dan is het misschien de else if. Als groen ja is, dan gaat hij niet naar ‘is dit zo?’. Door else if stopt hij met zoeken. Anders gaat hij alle if af.
Als er maar 2 opties zijn, dan heb je alleen if en else.

.addEventListener, als je pas ergens op klikt, dan krijgt hij die bepaalde functie.








For(var i = 0 ; i <= 10; 1=1+1){
	Console.log(‘De waarde van I is: ‘+1);
}

For(var i = 0 ; i >= 10; i=i-1){
	Console.log(‘De waarde van I is: ‘+1);
}

For(var i = 0 ; i >= 10; i=i+2){
	Console.log(‘De waarde van I is: ‘+i);
}

For(var i = 30 ; i >= 10; i=i-3){
	Console.log(‘De waarde van I is: ‘+i);
}



i = 0 dat is de standaard waarde die je geeft aan i.

 
Frontend 2 Jaar 2

Tekst editor: VSCode

HTML = structuur, geeft semantiek, content layer. (.html)
CSS = lay out, uiterlijk, presentation layer. (.css)
Javascript = Gedrag, interactief maken, behavior layer. (.js)

These 3 layers together form the basis of a popular approach to building web pages is called progressive enhancement.

Met klein formaat beginnen met coderen.

we starten met een eenvoudige bruikbare ervaring, en verrijken de gebruikerservaring stap voor stap wanneer we er zeker van zijn dat browsers deze verrijking ondersteunen.

Artikel: https://fronteers.nl/blog/2015/05/ontwikkelen-met-progressive-enhancement

Ja gaat kijken welke browsers nieuw en oud zijn. Bij die oud zijn en waarbij javascript niet werken, kan je enhancement erin zetten, zodat hij de javascript daar niet in gebruikt, maar het nog wel goed blijft werken met html en css.

if ('querySelector' in document) {
    // enhance the application
}

Wanneer de browser de ‘cutting the mustard test’ wel doorstaat, wordt de javascript ingeladen. De class name ‘enhanced’ wordt aan de html tag toegevoegd. Binnen deze class wordt de enhanced CSS toegevoegd. Javascript afhankelijke controls worden binnen deze class gescoped.

Grid wordt niet overal in ondersteunt (CSS). Daardoor kan je hele layout uit elkaar vallen. Hoe ga je dat oplossen?

In browser: console: CMD shift P – in de console. Typ in: Disable JavaScript (debuggen). Dan kan je zien hoe een website zonder JavaScript is.

Vaak zitten de API’s in de Navigator object. Je kan kijken of de functie het doet in de console.
Bv:

If(‘geolocation’ in navigator){
Console.log(‘doe er iets mee’)
}else{
Console.log(‘doe iets anders’)
}

Uitkomst: doe er iets mee, bv.

Hiermee kan je kijken of je geolocation op de mobiel hebt. 

Als je t bv niet hebt, kan je screenshot van google maps route maken, ipv live locatie etc geven.

Website: caniuse.com. Handige website, welke feature in welke browser gesupport wordt. Opera mini staat bijna altijd op rood, is niet erg. Hierop kan je kijken waarop je progressive enhancement moet toepassen.

Ook handige website hiervoor: mdn. Ook info over API’s etc, extra info. Voorbeelden etc. om je codes zo netjes mogelijk te schrijven.

Jobstory feature:
Filter naar personen die je wilt vinden.

Vb: 


 










https://www.spaceo.ca/create-a-dating-app-unique-features/

filter progressive enhancement. Het moet ook werken, zonder JS!!!!!! Dat is progressive enhancement. Neeee toch veranderd naar profiel opzetten + inloggen etc.
https://www.iosapptemplates.com/blog/mobile-app-development/mobile-dating-app-features

Jobstory:
Ik ben na jaren eindelijk opzoek naar een leuke date en wil mij aan gaan melden voor een datingssite. Hiervoor wil ik een profiel opstellen, zodat anderen mij kunnen vinden, zodat we eventueel met elkaar in contact kunnen komen.

JavaScript 
Typeof 42
Uitkomst: “number”

Typeof typeof 42
Uitkomst: string
i kan je neerzetten als index in for loop.

Var number = [10, 20, 30, 40];

For (var index = 0; index < number.length; index++) {
	Console.log(index, number[index]);
};

Uitkomst: 
0   10
1   20
2   30
3   40

Var number = [10, 20, 30, 40];

For (var index = 0; index < number.length; index++) {
	setTimeout(function(){
		Console.log(index, number[index]);
	}, 1000);
};

Uitkomst: 4.

Wordt uitgevoerd na 1 sec (1000). De for loop wordt 4 keer geloopt, ivm de 1 sec.
JavaScript wacht niet tot die 1 sec voorbij is om wat te doen. 

TimeOut nog even onderzoeken op internet!
Asychronise code.

Huiswerk: Staat in week 2. Exercise maken, en twee chapters lezen. Beter eerst lezen en dan
maken. https://github.com/cmda-bt/fe-course-19-20/blob/master/week-2.md
 
Backend Development

‘camel-case’ – door derde partijen gemaakt. Komen te staan in de node modules.
NPM websites, code door derde partijen gemaakt.

NPM init, daarmee geef je aan dat het een node project is, npm init in de terminal.

NPM install repeat-string, gebruik je om een npm code te installeren.

Client (browser) – server (machine die iedereen op de hoogte houdt) : request.
Server (machine) – client (browser): response.

We gaan een eigen http server maken.
http.createServer(onrequest).listen(8000)	= een callback. Hiermee krijg je info van 					de client, hoe is die hier gekomen, etc.
						Als je naar deze poort gaat (listen) krijg 					je toegang.

In een function –
Functuon onrequest(req, res){
Res.statusCode = 200				= 200 het is prima! Afspraak tussen
}						developers.

We gaan een framework gebruiken: EXPRESS, om het makkelijker te maken om een
server op te zetten. API is een poort, geeft je toegang tot bepaalde informatie. We gaan
zelf ook een API bouwen met express. 

App.get(‘/’, ) is een bepaald verzoek. De client wilt wat weten van de server. Get is een
mathod, type verzoek,  / is een string, het pad die het loopt. App.post, is als je wat wilt
sturen naar de server. App.delete is als de client wat wilt verwijderen.

Voorbeeld: App.get(‘/movies’, callback)

App.get(‘/:id’), callback) – als je wilt dat de server wat terugstuurt, maar je weet nog
niet zeker wat.

Static files, soms wil je niet als je contact hebt met de server om het verzoek telkens
goed te keuren. Soms wil je dat de server iemand direct de toegang geeft.

App,use(‘static’, express.static(‘public’));

http://localhost:8000/static/index.html
http://localhost:8000/static/public.html

Nu altijd toegang tot deze bestanden, je kan ook andere bestanden sturen zoals css etc,
zodat je gelijk toegang krijgt.



Met `ls` in terminal kan je kijken in welke map je nu zit.
Met `cd` kan je jezelf verwijzen naar een andere map.
Spatie in map of iets? Doe dan bv : `week\ 1`
Maar 1 bestand ergens in? Doe dan ‘tab’, sneller.
`Node index.js` hiermee runt hij dit bestand.
`Cd ..` is om een mapje omhoog te gaan