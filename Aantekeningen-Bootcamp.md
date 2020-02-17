# Blok Tech Bootcamp

**“use strict”**, bovenin je JavaScript. Zorgt ervoor dat er geen var bv boven je functie komt te staan, waardoor het mis gaat. Gebruik dit altijd! Wel met een paar witregels eromheen, dat moet.

**Var = een function scope.**

**Let = een block scope.** Geldt alleen in het stukje code waar het inzit. Dit stukje kan je veranderen in het script. Is het echt nodig om het te kunnen veranderen? Gebruik dan let.

Let x = 2;
X = 3;*
Console.log(x);

Uitkomst: 3.


**Const = hetzelfde als let, alleen je kan het niet veranderen.**

Const x = 2;
X = 3;
Console.log(x);

Uitkomst: error.

Het kan wel, maar het is niet de bedoeling en het is heel omslachtig om toch te doen.
Const gebruik je als je de variabele niet hoeft te veranderen later.

**Let is de nieuwe var**, er is geen reden meer om var te gebruiken. Tenzij je er echt een goede reden voor hebt.

Waarom zijn er 3? To minimize mutable states. (niet veranderlijk), het moet heel duidelijk zijn. Daardoor raakt de computer niet in de war. Daarom helpt const hierbij, zodat hij echt alleen maar bij de goede blijft en niet in de war raakt.

Laatste stukje code geld altijd boven die daarboven.

## Back-end

**Om alle mapjes in te zien op macbook: shift command H.**

## Global and local scopes
Global scopes zijn bv. buiten de functions en kan je overal in je codes gebruiken.
Local scopes zijn bv. var in je functions, die je alleen in die functie kan gebruiken, niet ergens anders in je script.

Als je beide gebruikt in je function, dan gaat de local scope voor.
.push is om een item ergens aan vast te plakken aan t einde.
.pop is om het laatste item te verwijderen.
.shift is om een item naar de eerste in de lijn te sturen.

10 == 10 (true)
10 == '10' (true)

10 === 10 (true)
10 === '10' (false)

typeof 3 (uitkomst=number)
typeof '3' (uitkomst=string)

1 !=  2     // true
1 != "1"    // false
1 != '1'    // false
1 != true   // false
0 != false  // false


**greater than or equal to**
6   >=  6   // true
7   >= '3'  // true
2   >=  3   // false
'7' >=  9   // false


