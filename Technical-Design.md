# 1. Introduction
Dit is waar onze challenges in staan en hoe wij het hebben opgelost.

# 2. Technical overview

### Unity Versie
We werkten in Unity versie 2022.3.62f3

### Platform
Dit project is gemaakt voor Android Telefoons

# Basic Features

De game bevat meerdere mechanics die hier behandeld worden.

### Player Movement

### Customer Dragging

### Customer Seating

### Customer Types
Door verschillende soorten klanten te willen hebben, heb ik besloten een Scriptable Object class te maken waar de standaard data in wordt gegeven voor hoeveel geld ze geven en wat voor soort ze zijn met een enum daar binnen. 

### Customer Spawning
Om de verschillende klanten te laten spawnen heb ik een array gemaakt voor de normale klanten en een variabel voor de Drive Through klant en een Random.Range in de for loop geschreven waardoor hij random een index uit de Array pakt en die spawnt hij dan in. Door de soorten klanten aan te geven heb ik in de Customer script de juiste Scriptable Object gelinkt aan de modellen en die toegevoegd aan de array of variabel.

### Customer Behavior
De kriteria was om ook verschillen te hebben in het gedrag van de klanten, naast dat ze verschillende hoeveelheden geld aan je geven is er ook de ongeduldige klant die de Diner verlaat als hij niet naar zijn tafel wordt gesleept. De geduldige klant en de neutrale klant doen niks verschillends naast dat ik in hun SO een switch case heb gezet om voor elke soort een andere waarde te geven voor het geld en een potentiele timer om weg te gaan.
### mermaid chart
```mermaid
```
### Serving Customers
eten naar de klant brengen

### Packing Station
eten voor de drive through klanten

### Dishes stations
diverse varianten

### Timer
De Timer is een belangrijke feature en moesten ook connecties bij zitten met andere scripts dus daar heb ik Unity Events gebruikt om functies op te roepen in een ander script zodat er ook tijd van gaat

### Failure Consequences
Ik wist eerst niet hoe ik dit zou gaan doen of wat er ging gebeuren, dus na een brainstorm sessie en gekeken hebben naar het originele spel kozen we er voor om tijd weg te halen als de klant de Diner boos weg zou gaan. Dit gebeurt door om een functie op te roepen via een Unity Event staat die in de Timer script beschikbaar is

![gif]()

### Win Lose Screen
Ik vond het onnodig om meerdere screens last minute te maken dus ik besloot dynamisch te werken en de Status text te veranderen op basis van een check of je uberhaupt wel de voldoende hoeveelheid klanten hebt geserveerd en daardoor staat er via 1 scherm of je hebt gewonnen of hebt verloren met je geld en geserveerde klanten

![gif]()

# 4. Game Builds
Er zijn sinds sprint 2 dagelijks sprints gemaakt door Gino en worden vervolgens op een beschikbare Android telefoon gezet

# 5. Resource Management
Wanneer er een script wordt gemaakt wordt hij in de assets/art/scripts folder gezet en daarnaast ook in de folder van waar hij bij hoort zoals assets/art/scipts/customers

Als je Art importeert gaat het naar de assets/art/art folder en daarna de3 juiste folder of het een character is of UI of iets anders

