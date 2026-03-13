# Vereisingen 
* Timer 
* Customers
* Customer Types
* Dishes
* Steps to prepare
* Interactive Points
* Reward System
* Failure Consequences
* player Movement
* Customer Drag
* Customer Seating
* UI
* Mobile
* Audio

# Timer
De level duurt 180 seconden(3 minuten) lang om een niet te lange level te maken en om het spel niet te makkelijk te maken, je ziet dat hij naar beneden telt en er gaat tijd van af als een klant het restaurant boos heeft verlaten.

![Animation](https://github.com/TheGingino/AlienDiner/blob/Develop/GitVisuals/Gino/CustomerLeavesAngry.gif)

# Customer Types
Dit spel bevat vier soorten klanten die bestaan in het level, ze verschillen door hun uiterlijk en wat ze kunnen doen. We hebben een rood/oranje klant die ongeduldig is, een groene die neutraal gedrag uitstraalt en een paarse klant die juist geduldig is. De ene geeft meer geld dan de ander, maar er is ook een klant die boos weg kan lopen. 

# Customer spawnen
De klanten spawnen standaard bij de deur en door onze twist spawnt de DriveThrough klant bij het raam waar de drive through zich bevindt. De klanten zijn duidelijk te zien.

# Customer Behavior
De soorten klanten gedragen zich op verschillende manieren. DriveThrough klant wacht tot hij zijn eten krijgt en gaat weer weg. Alle klanten die een plek hebben gekregen laten zien aan je wat ze willen en zodra ze het eten krijgen gaan ze het op eten. Als ze klaar zijn met eten, bewegen ze weer naar de uitgang en zijn dan niet meer te zien, maar als er nog geen plek is gegeven aan de ongeduldige klant loopt hij weg en zit daar negatieven aan.
 
# Gerechten
De klanten kunnen kiezen uit 3 verschillende gerechten. Een milkshake, burger of frietjes. Deze worden gerandomized zodat niet steeds dezelfde klanten hetzelfde gerecht bestellen en zo het spel te voorspelbaar word. Zodra de klant besteld heeft zal hij wachten tot het juiste gerecht bij hem geleverd is. De klant zal een aantal seconden eten en dan gaat hij naar weg.

# Interactieve punten
De player kan een gerecht koken door op de bijpassende keuken instrument te klikken. Als de klant friet besteld, moet de speler bijvoorbeeld op de frituur klikken. Dan zal de speler hier naar toe lopen. Dat zal hij alleen doen als hij niet al een ander gerecht vast heeft of bezig is met iets anders. Als de speler de frituur berijkt, zal hij met zijn gezicht naar de frituur wijzen en vast gezet worden op zijn plek. Hierna zal er een timer beginnen die aangeeft hoe lang het duurt voordat het gerecht klaar is. Ook zal er geluid en een animatie spelen. Als de timer vol is word de speler los gelaten en word het gekozen gerecht op het dienblad geplaatst. Mocht de speler het verkeerde gerecht gekozen hebben, dan kan hij op de vuilnisbak klikken. Dan zal hetzelde gebeuren als bij een kook station maar zal het gerecht verwijderd worden in plaats van toegevoegd. Als de speler een gerecht vast heeft, kan hij op een tafel met een klant drukken. Als de klant aan deze tafel dit gerecht besteld heeft, zal de speler het gerecht op tafel zetten. Als dat niet het geval is, zal de speler het gerecht op zijn dienblad houden  

# Belonging System
Door klanten te serveren en ze niet boos weg te sturen kan je geld verdienen en dat verschilt ook per Klant. Er is een klant die snel boos wordt dus die gaat dan ook minder geld geven. Het doel is om ook genoeg klanten te serveren waardoor je het level haalt. Het zou een gevoel moeten geven om meer je best te doen om meer geld te gaan verdienen.

# Failure Consequences
Het is ook belangrijk om negatieve effecten te krijgen tijdens het spelen. Als je de ongeduldige klant lang laat wachten is hij van plan weg te gaan lopen uit het restaurant. en zodra dat gebeurt gaat er tijd van jouw klok en dat lijdt naar een kans dat je het level niet haalt

# PlayerMovement
De player movement is een van de belangrijkste onderdelen van het spel. Als de player niet kan bewegen, kan de player ook geen mensen serveren of helpen.

De player movement werkt via een tap op het scherm. Wanneer de speler op het scherm tapt, beweegt de player naar die locatie. Er wordt visuele feedback getoond zodat de speler kan zien waar er is geklikt.

# Customer Drag
Een drag-and-drop systeem waarmee customers kunnen worden opgepakt en bij een tafel kunnen worden neergezet. Tijdens het oppakken van een customer en bij het hoveren boven een stoel wordt visuele feedback gegeven op de customer, zodat duidelijk is dat deze kan worden geplaatst.

# Customer seating
Wanneer een customer bij een tafel wordt geplaatst, gaat deze automatisch zitten op de stoel die het dichtst bij de plek staat waar de customer is neergezet. Wanneer de customer wegloopt, wordt de stoel automatisch weer vrijgegeven.

# UI
De ui bestaat uit de main menu,Waar je kiest om het spel af te sluiten of om te gaan spelen, door op Play te klikken wordt je naar de level gebracht waar er een Timer UI staat die aftelt naar nul en die visueel ook een stopwatch heeft leeglopen. Daarnaast is er ook een counter voor het hoeveelheid geld dat je hebt verdient en de hoeveelheid klanten die je succesvol hebt geholpen. Als de tijd op is komt er een nieuw scherm naar voren die laat zien of je hebt gewonnen of verloren. Je ziet ook hoeveel geld je hebt verdient en of je de juiste aantal klanten hebt serveert. Daar onder heb je twee knoppen, een is een Retry knop om de level opnieuw te spelen en de andere knop is de Main Menu knop die je terug brengt naar het start scherm

# Mobile
De game moet speelbaar zijn op een Android telefoon waar je kan bewegen door op je scherm te tikken, de klant kan tillen naar een beschikbare stoel en door de Keuken te kunnen gebruiken door op het juiste keuken apparaat te klikken. De knoppen moeten ook functioneel zijn om naar de level te kunnen gaan en om het spel te verlaten

# Audio 
De game moet audio hebben zodat je gewoon simpelweg kan weten wat je doet in de game. De audio moet verschillen en direct zijn over wat je aan het doen bent en wat er gebeurt. Zoals de player die loopt, want die moet een audio afspelen wanneer hij aan het lopen is.