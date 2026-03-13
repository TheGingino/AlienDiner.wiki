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
Om de speler te laten bewegen heb ik een NavMeshAgent gebruikt in combinatie met een Raycast. Wanneer de speler op het scherm tikt of klikt, schiet er een ray vanuit de camera. Als de ray de grond raakt en er geen interactble object in de weg staat, wordt de positie doorgegeven aan de NavMeshAgent via SetDestination. De animatie wordt aangestuurd door de snelheid van de agent te checken als die groter is dan nul wordt de Walk-animatie afgespeeld.

Voor de visuele feedback bij het tikken heb ik een object pool aangemaakt voor de TapMarkers. In plaats van elke keer een nieuw object te instantieren, worden er bij de start een vast aantal markers aangemaakt en inactief gezet in een Queue. Bij elke tik pakt de pool een marker uit de queue, zet hem op de juiste positie en zet hem achteraan de queue terug. De marker schaalt zichzelf via een AnimationCurve en zet zichzelf daarna inactief, zodat hij automatisch terugkeert naar de pool.

![MovementGif](https://github.com/TheGingino/AlienDiner/blob/Develop/GitVisuals/Nikki/PlayerMovement.gif)

## classDiagram - PlayerMovement

```mermaid
classDiagram
    class PlayerMovement {
        -NavMeshAgent _agent
        -Camera _camera
        -LayerMask groundLayer
        -TapMarkerPool _tapMarkerPool
        -Animator _animator
        -MoveToPosision(screenPosition)
        -MoveToTarget(target, OnArrive)
        -CheckArrival(target, OnArrive)
        +LockPlayerMovement(enabled)
        +MoveToInteraction(station)
        +MoveToTable(servepoint, tableTransform)
    }

    class TapMarkerPool {
        -GameObject tapMarkerPrefab
        -int poolSize
        -Queue~GameObject~ _pool
        +GetMarker() GameObject
    }

    class TapMarker {
        -float lifetime
        -AnimationCurve scaleCurve
        -float timer
    }

    class InteractableObject {
        +Transform InteractionWaypoint
    }

    class PlayerInteraction {
        +StartInteraction(station)
        +TryServeCustomersAtTable(tableTransform)
    }

    PlayerMovement --> TapMarkerPool : gebruikt
    PlayerMovement --> InteractableObject : raycasts en negeert
    PlayerMovement --> PlayerInteraction : triggert via callback
    TapMarkerPool --> TapMarker : beheert pool van
```

### Customer Dragging
Om klanten naar een tafel te slepen heb ik een CustomerDragManager gemaakt die de input afhandelt. Bij het beginnen van een drag schiet er een ray vanuit de camera op de customerLayer. Als de klant gesleept mag worden, wordt hij opgeslagen als de actieve draggedCustomer. Tijdens het slepen wordt de positie van de klant elke frame geupdate via SetDraggedPosition, waarbij de klant iets omhoog gehouden wordt zodat hij niet door de grond gaat.

Wanneer de drag eindigt schiet er een ray op de tableLayer. De Table kijkt dan welke vrije stoel het dichtst bij het loslaat-punt ligt via sqrMagnitude en zet de klant daar neer via SnapToSeat. Als er geen vrije stoel is of de ray niets raakt, keert de klant terug naar zijn originele positie via ReturnToOrigin. In SnapToSeat wordt de klant ook naar de tafel gedraaid met LookRotation en wordt de Sit-animatie aangezet.

Voor visuele feedback schaalt de klant groter tijdens het slepen via een coroutine in CustomerVisualFeedback die de schaal soepel interpoleert met Lerp. Daarnaast lichten vrije stoelen op terwijl je over ze sleept. De SeatHoverManager schiet elke frame een ray op de seatLayer en toont of verbergt de highlight van de SeatHighLight via Show en Hide. Bezette stoelen worden overgeslagen via IsSeatOccupied in de Table.

![customerDrag gif](https://github.com/TheGingino/AlienDiner/blob/Develop/GitVisuals/Nikki/CustomerDrag.gif)

## Flowchart — CustomerDrag
```mermaid
flowchart TD
    A([Speler klikt / tikt]) --> B[Raycast op CustomerLayer]
    B --> C{Customer geraakt?}
    C -- Nee --> Z([Negeer invoer])
    C -- Ja --> D{CanBeDragged?}
    D -- Nee --> Z
    D -- Ja --> E[_draggedCustomer instellen\nOnDragStart schaalanimatie]

    E --> F[Speler beweegt vinger / muis]
    F --> G[Raycast op GroundLayer]
    G --> H[SetDraggedPosition\nmet hoogte offset]
    H --> I[SeatHoverManager.UpdateHover]
    I --> J{Vrije stoel geraakt?}
    J -- Ja --> K[SeatHighLight.Show]
    J -- Nee --> L[SeatHighLight.Hide]
    H --> F

    F --> M([Speler laat los])
    M --> N[OnDragEnd animatie\nClearHighLight\n_draggedCustomer = null]
```
 
### Customer Seating
Wanneer de drag eindigt schiet er een ray op de tableLayer. De Table kijkt dan welke vrije stoel het dichtst bij het loslaat-punt ligt door de afstand te berekenen met sqrMagnitude en zet de klant daar neer via SnapToSeat. Als er geen vrije stoel is of de ray niets raakt, keert de klant terug naar zijn originele positie via ReturnToOrigin.

In SnapToSeat wordt de klant op de stoelpositie geplaatst en naar de tafel gedraaid met LookRotation. De "Sit" animatie wordt aangezet en de bool canBeDragged wordt op false gezet zodat de klant niet opnieuw gesleept kan worden. Ook wordt een UnityEvent hasBeenSeated aangeroepen zodat andere systemen kunnen reageren op het plaatsnemen.

Als een klant de stoel verlaat via LeaveSeat wordt de stoel vrijgegeven in de Table via FreeSeat, worden de referenties naar de stoel en tafel leeg gemaakt en wordt de "Sit" animatie uitgezet.

![SeatingGif](https://github.com/TheGingino/AlienDiner/blob/Develop/GitVisuals/Nikki/CustomerSeating.gif)

## Flowchart — CustomerSeating
```mermaid
flowchart TD
    A([Speler laat customer los]) --> B[Raycast op TableLayer]
    B --> C{Tafel geraakt?}
    C -- Nee --> D[ReturnToOrigin]
    C -- Ja --> E{HasFreeSeat?}
    E -- Nee --> D
    E -- Ja --> F[TrySeatCustomer\ndichtstbijzijnde vrije stoel]
    F --> G{Stoel gevonden?}
    G -- Nee --> D
    G -- Ja --> H[occupied = true\nSnapToSeat]
    H --> I[Draai naar tafel\nSit animatie aan\ncanBeDragged = false\nhasBeenSeated.Invoke]

    I --> J([Customer verlaat stoel])
    J --> K[LeaveSeat]
    K --> L[FreeSeat in Table\nSit animatie uit\nreferenties leeg]
```

---

## Class Diagram — CustomerSeating
```mermaid
classDiagram
    class CustomerSeating {
        -Transform _currentSeat
        -Table _currentTable
        -Vector3 _originPosition
        -bool _canBeDragged
        +bool IsSeated
        +UnityEvent hasBeenSeated
        +CanBeDragged() bool
        +SetDraggedPosition(pos)
        +SnapToSeat(seat, table)
        +ReturnToOrigin()
        +LeaveSeat()
    }

    class Table {
        -List~Transform~ seats
        -bool[] _occupied
        +HasFreeSeat() bool
        +TrySeatCustomer(customer, dropPosition) bool
        +IsSeatOccupied(seat) bool
        +FreeSeat(seat)
    }

    CustomerSeating --> Table : FreeSeat bij vertrek
    Table --> CustomerSeating : SnapToSeat bij plaatsen
```

### Customer Types
Door verschillende soorten klanten te willen hebben, heb ik besloten een Scriptable Object class te maken waar de standaard data in wordt gegeven voor hoeveel geld ze geven en wat voor soort ze zijn met een enum daar binnen. 

```mermaid
classDiagram
    class CustomerSO {
        +CustomerType customerType
        +GameObject customerPrefab
        +float customerTimer
        +float customerFoodTimer
        +int customerMoney
        -OnEnable()
    }

    class CustomerType {
        <<enumeration>>
        AVERAGE
        ANNOYING
        PATIENT
        DRIVETHROUGH
    }
    CustomerSO --> CustomerType : uses
```

### Customer Spawning
Om de verschillende klanten te laten spawnen heb ik een array gemaakt voor de normale klanten en een variabel voor de Drive Through klant en een Random.Range in de for loop geschreven waardoor hij random een index uit de Array pakt en die spawnt hij dan in. Door de soorten klanten aan te geven heb ik in de Customer script de juiste Scriptable Object gelinkt aan de modellen en die toegevoegd aan de array of variabel.

```mermaid
---
config:
  layout: elk
---
flowchart TD
    A([Start]) --> B{customerSO empty?}
    B -->|Yes| C[GetComponentsInChildren]
    B -->|No| D[Update Loop]
    C --> D

    D --> E[spawnTimer += deltaTime]
    E --> F{spawnTimer >= spawnInterval?}
    F -->|No| D
    F -->|Yes| G[SpawnCustomer\nSpawnDriveThrough\nReset spawnTimer]
    G --> D

    G --> H{customerSO valid?}
    H -->|No| I([Skip])
    H -->|Yes| J[Random index\nInstantiate Customer at spawnPoint]

    G --> K{spawnDriveThrough == true?}
    K -->|No| L([Skip])
    K -->|Yes| M[Instantiate DriveThroughCustomer\nat driveThroughSpawnPoint]

    style A fill:#4CAF50,color:#fff
    style I fill:#9E9E9E,color:#fff
    style L fill:#9E9E9E,color:#fff
```

### Customer Behavior
De kriteria was om ook verschillen te hebben in het gedrag van de klanten, naast dat ze verschillende hoeveelheden geld aan je geven is er ook de ongeduldige klant die de Diner verlaat als hij niet naar zijn tafel wordt gesleept. De geduldige klant en de neutrale klant doen niks verschillends naast dat ik in hun SO een switch case heb gezet om voor elke soort een andere waarde te geven voor het geld en een potentiele timer om weg te gaan.
```mermaid
flowchart TD
    A([Customer Spawned]) --> B[Start]
    B --> C[Find WaypointToLeave\nFind Slider\nGet Animator\nRegister with Timer]
    C --> D{Update Loop}

    D -->|State == HUNGRY\n& coroutine not started| E[StartCoroutine CustomerState\nSet _hasCoroutineStarted = true]
    D -->|Otherwise| D

    E --> F{Check customerType}
    F -->|ANNOYING| G[AnnoyingCustomer]
    F -->|AVERAGE| H[NormalCustomer]
    F -->|PATIENT| I[PatientCustomer]

    G & H & I --> J[CustomerBehavior Loop\nwaitTime > 0]

    J --> K[DecreaseSliderValue]
    K --> L{hasBeenServed?}

    L -->|Yes| M[Animator: Sit = true\nState = SERVED\nBreak loop]
    L -->|No| N[waitTime -= deltaTime]
    N --> J

    J -->|waitTime <= 0| O{!hasBeenServed\n& slider <= 0\n& ANNOYING type?}
    O -->|Yes| P[State = LEAVING\nSet angry waypoints\nInvoke hasLeftAngry]
    O -->|No| Q([End - Customer stays idle])

    P --> R[LeaveRestaurant\nStartCoroutine MoveToExit]

    M --> S[ServeFood called externally]
    S --> T[hasBeenServed = true\nState = SERVED\nHide orderImage\nStartCoroutine EatThenLeave]

    T --> U[Wait 5 seconds]
    U --> V[State = LEAVING\nSet normal waypoints\nDropMoney\nLeaveRestaurant]
    V --> R

    R --> W[Animator: Walk = true]
    W --> X{Reached all\nwaypoints?}
    X -->|No| Y[MoveTowards next waypoint\nRotate towards waypoint]
    Y --> X
    X -->|Yes| Z[Animator: Walk = false]
    Z --> AA([Destroy gameObject])

    style A fill:#4CAF50,color:#fff
    style AA fill:#f44336,color:#fff
    style Q fill:#9E9E9E,color:#fff
    style M fill:#2196F3,color:#fff
    style P fill:#FF9800,color:#fff
    style V fill:#9C27B0,color:#fff
```

### Class Diagram voor de Waypoints:

```mermaid
classDiagram
    class WaypointToLeave {
        +GameObject[] waypointToLeave
        +GameObject[] insideWaypointToLeave
        +GameObject[] driveThroughWaypointToLeave
    }

```

### Serving Customers
Als de speler het juiste gerecht gekozen heeft kan hij dit naar de klant brengen door op de tafel te klikken 

```mermaid

flowchart TD

A[Player Clicks Table] --> B[TableClickHandler OnMouseDown]

B --> C{Player Is Busy}

C -->|Yes| D[Return]
C -->|No| E{Player Holding Dish}

E -->|No| D
E -->|Yes| F[MoveToTable Called]

F --> G[PlayerMovement MoveToTarget]

G --> H[NavMeshAgent Moves To Serve Point]

H --> I{Player Arrived}

I -->|Yes| J[TryServeCustomersAtTable]

J --> K{Player Holding Dish}

K -->|No| D

K -->|Yes| L[Search Nearby Customers]

L --> M{Customer Waiting For Dish}

M -->|Yes| N[ServeFood Called]
N --> O[ClearDish]
O --> P[Unlock Player Movement]
P --> Q[End]

M -->|No| R{DriveThrough Waiting}

R -->|Yes| S[ServeFood Called]
S --> O

R -->|No| P

```

```mermaid
classDiagram

class TableClickHandler{
+OnMouseDown()
}

class PlayerMovement{
+MoveToTable()
+MoveToTarget()
+LockPlayerMovement()
}

class PlayerInteraction{
+TryServeCustomersAtTable()
+IsHoldingDish
+IsBusy
}

class Customer{
+IsWaitingFor()
+ServeFood()
}

class DriveThroughCustomer{
+IsWaitingFor()
+ServeFood()
}

TableClickHandler --> PlayerMovement : moves player
TableClickHandler --> PlayerInteraction : checks state
PlayerMovement --> PlayerInteraction : triggers serving
PlayerInteraction --> Customer : serves
PlayerInteraction --> DriveThroughCustomer : serves

```
### Dishes stations
De klant kan 3 verschillende type gerechten bestellen. Dat gaat zo in zijn werk

```mermaid

flowchart TD

A[Game Starts] --> B[Awake Called]

B --> C[Find Customer In Parent]
C --> D[Find DriveThroughCustomer On Object]

D --> E[Waiting For Order Event]

E --> F[OrderFood Called By Event]

F --> G{Already Ordered}

G -->|Yes| H[Return]
G -->|No| I{Orderable Dishes Available}

I -->|No| H
I -->|Yes| J[Pick Random Dish]

J --> K{Customer Or DriveThrough}

K -->|Customer| L[Set Desired Dish On Customer]
K -->|DriveThrough| M[Set Desired Dish On DriveThroughCustomer]

L --> N[Invoke Food Ordered Event]
M --> N

N --> O[Set HasOrdered True]

O --> P[Waiting For Player]

P --> Q{Player Enters Trigger}

Q -->|Yes| R[Invoke Food Served Event]

R --> S[End]

```
```mermaid

classDiagram

class OrderingFood{
-Customer customer
-DriveThroughCustomer driveThroughCustomer
-bool hasOrdered
-DishType orderableDishes

+OrderFood()
+Awake()
+OnTriggerEnter()
}

class Customer{
+SetDesiredDish(DishType dish)
}

class DriveThroughCustomer{
+SetDesiredDish(DishType dish)
}

class DishType{
<<enumeration>>
}

class UnityEvent{
<<event>>
}

OrderingFood --> Customer : sets order
OrderingFood --> DriveThroughCustomer : sets order
OrderingFood --> DishType : selects
OrderingFood --> UnityEvent : invokes

```

### Timer
De Timer is een belangrijke feature en moesten ook connecties bij zitten met andere scripts dus daar heb ik Unity Events gebruikt om functies op te roepen in een ander script zodat er ook tijd van gaat

### Reward System
```mermaid
---
config:
  layout: elk
---
flowchart TD
    A([CheckWinLoseCondition called]) --> B[Find RewardSystem]
    B --> C{rewardSystem != null?}
    C -->|No| D([Do nothing])
    C -->|Yes| E{customerServed >=\ncustomersNeededToWin?}

    E -->|Yes| F[ShowWinScreen]
    E -->|No| G[ShowLoseScreen]

    F --> H[UpdateWinScreenStats\nTime.timeScale = 0]
    G --> I[UpdateWinScreenStats\nTime.timeScale = 0]

    H & I --> J[Find RewardSystem again]
    J --> K{rewardSystem != null?}
    K -->|No| L[Skip stats update]
    K -->|Yes| M{customerServed >=\ncustomersNeededToWin?}

    M -->|Yes| N[StatusText = YOU WIN!]
    M -->|No| O[StatusText = YOU LOSE!]

    N & O --> P[Update MoneyText\nUpdate CustomerText]
    L & P --> Q[winLoseScreen.SetActive true]

    R([MainMenu called]) --> S[Time.timeScale = 1\nLoad StartScreen]
    T([ReloadLevel called]) --> U[Time.timeScale = 1\nLoad Main]

    style A fill:#2196F3,color:#fff
    style D fill:#9E9E9E,color:#fff
    style N fill:#4CAF50,color:#fff
    style O fill:#f44336,color:#fff
    style R fill:#9C27B0,color:#fff
    style T fill:#9C27B0,color:#fff
    style S fill:#9C27B0,color:#fff
    style U fill:#9C27B0,color:#fff
```

### Failure Consequences
Ik wist eerst niet hoe ik dit zou gaan doen of wat er ging gebeuren, dus na een brainstorm sessie en gekeken hebben naar het originele spel kozen we er voor om tijd weg te halen als de klant de Diner boos weg zou gaan. Dit gebeurt door om een functie op te roepen via een Unity Event staat die in de Timer script beschikbaar is

![gif](https://github.com/TheGingino/AlienDiner/blob/Develop/GitVisuals/Gino/CustomerLeavesAngry.gif)

### Win Lose Screen
Ik vond het onnodig om meerdere screens last minute te maken dus ik besloot dynamisch te werken en de Status text te veranderen op basis van een check of je uberhaupt wel de voldoende hoeveelheid klanten hebt geserveerd en daardoor staat er via 1 scherm of je hebt gewonnen of hebt verloren met je geld en geserveerde klanten

![gif](https://github.com/TheGingino/AlienDiner/blob/Develop/GitVisuals/Gino/LevelEnded.gif)

### Game Audio
Volgens het document moesten wij voor vrijwel alle features en objects zoals de fryers maar ook dingen zoals muziek van de main menu en in het level zelf. het lastigste hierbij was eerlijk gezegd het vinden van audio die ook een beetje bij de game passen. Daarnaast kwa het implementeren was het lastigste om de audio te linken binnen in de customer om de correcte audio af te spelen voor wanneer de Customer eet. Ook wel gezegd als het eet audio afspelen wanneer ze eten en niet de milkshake drinken. Maar dit was simpel opgelost door een switch case te gebruiken en het te linken tot de correcte sfx.

# 4. Game Builds
Er zijn sinds sprint 2 dagelijks sprints gemaakt door Gino en worden vervolgens op een beschikbare Android telefoon gezet

# 5. Resource Management
Wanneer er een script wordt gemaakt wordt hij in de assets/art/scripts folder gezet en daarnaast ook in de folder van waar hij bij hoort zoals assets/art/scipts/customers

Als je Art importeert gaat het naar de assets/art/art folder en daarna de3 juiste folder of het een character is of UI of iets anders

