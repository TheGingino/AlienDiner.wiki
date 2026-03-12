# AlienDiner

### Beschrijving
De opracht is dat we een Mobile game moeten maken waar 3 keuzes voor gegeven werden. We moeten de gekozen game maken met onze eigen style met bepaalde kriteria en we moeten onze eigen twist brengen aan het spel.

Wij kozen de game Diner Dash waar we als een serveerster spelen om klanten te serveren en dan geld te verdienen en blije klanten te hebben. Dus wij kozen ervoor om de ruimte te gebruiken als locatie en thema. Onze twist is dat je een Drive Through hebt die je in de gaten moet houden omdat daar een nieuw soort klant spawnt die ook eten wilt. De kriteria is dat wij 3 klanten soorten hebben, audio voor het spel, visuele feedback en een manier om eten te bereiden.

# Geproduceerde Game Onderdelen

Gino Schaap:
  * [Customer Types](https://github.com/TheGingino/AlienDiner/blob/Develop/AlienDinerDash/Assets/Scripts/Customer/CustomerSO.cs)
  * [Customer Spawning](https://github.com/TheGingino/AlienDiner/blob/Develop/AlienDinerDash/Assets/Scripts/Customer/CustomerSpawner.cs)
  * [DriveThrough Customer Spawning](https://github.com/TheGingino/AlienDiner/blob/Develop/AlienDinerDash/Assets/Scripts/Customer/DriveThroughCustomer.cs)
  * [Customer Behavior](https://github.com/TheGingino/AlienDiner/blob/Develop/AlienDinerDash/Assets/Scripts/Customer/Customer.cs)
  * [LevelTimer V2](https://github.com/TheGingino/AlienDiner/blob/Develop/AlienDinerDash/Assets/Scripts/Timer/LevelTimer.cs)
  * [WinLoseScreen](https://github.com/TheGingino/AlienDiner/blob/Develop/AlienDinerDash/Assets/Scripts/UI/WinLoseScreen.cs)

Julie Jaasma:
  * [Cooking stations](https://github.com/TheGingino/AlienDiner/blob/Develop/AlienDinerDash/Assets/Scripts/Gerechten/InteractionManagers/InteractableObject.cs)
  * [Player Interactions](https://github.com/TheGingino/AlienDiner/blob/Develop/AlienDinerDash/Assets/Scripts/Gerechten/InteractionManagers/PlayerInteraction.cs)
  * [Station Clikcer](https://github.com/TheGingino/AlienDiner/blob/Develop/AlienDinerDash/Assets/Scripts/Gerechten/InteractionManagers/StationClickHandler.cs)
  * [Customer Order](https://github.com/TheGingino/AlienDiner/blob/Develop/AlienDinerDash/Assets/Scripts/Gerechten/OrderingFood.cs)
     

Nikki van Wijngaarden:
 * [PlayerMovement](https://github.com/TheGingino/AlienDiner/blob/Develop/AlienDinerDash/Assets/Scripts/Character/PlayerMovement.cs)
 * [TapMarker](https://github.com/TheGingino/AlienDiner/blob/Develop/AlienDinerDash/Assets/Scripts/Character/TapMarker.cs)
 * [tapMarkerPool](https://github.com/TheGingino/AlienDiner/blob/Develop/AlienDinerDash/Assets/Scripts/Character/TapMarkerPool.cs)
 * [CustomerDragManager](https://github.com/TheGingino/AlienDiner/blob/Develop/AlienDinerDash/Assets/Scripts/Customer/CustomerDragManager.cs)
 * [CustomerSeating](https://github.com/TheGingino/AlienDiner/edit/Develop/README.md)
 * [CustomerVisualFeedback](https://github.com/TheGingino/AlienDiner/blob/Develop/AlienDinerDash/Assets/Scripts/Customer/CustomerVisualFeedback.cs)
 * [Table](https://github.com/TheGingino/AlienDiner/blob/Develop/AlienDinerDash/Assets/Scripts/Customer/Table.cs)
 * [SeatHoverManager](https://github.com/TheGingino/AlienDiner/blob/Develop/AlienDinerDash/Assets/Scripts/Customer/SeatHoverManager.cs)
 * [SeatHighLight](https://github.com/TheGingino/AlienDiner/blob/Develop/AlienDinerDash/Assets/Scripts/Customer/SeatHighLight.cs)

Kiana Hiemstra:
  * Audio
  * [Timer V1](https://github.com/TheGingino/AlienDiner/blob/Develop/AlienDinerDash/Assets/Scripts/Timer/LevelTimer.cs)

Bo Bakker:
 * Character Model
 * Customer Models
 * UFO model
 * Drive through model
 * Character animations
 *  all particle systems
 

Robin van Wandelen:
 * UI onderdelen
 * Booth models
 * Ramen/deur model
 

 Gui
 * Alle textures
 * Fries/milkshake model

Min van der Veen:
 * Keuken Instrumenten
 * Buiten enviroment models
 * Jukebox model
 * Block-out
 * Dirty dishes model
 * Burger model
 * Prullenbak
 * Bar/barstoelen model
 

## Customers and Customer SO by Gino Schaap

de CustomerSO is waar de soorten klanten worden in staan en er staat in hoeveel wachttijd hij heeft en hoeveel geld hij geeft.
In de Customer script staat zijn gedrag in. Wanneer hij kiest om weg te lopen of dat hij eten wilt en uiteindelijk weg gaat en geld achterlaat.

![Animation]("gif van de klanten")


## Waypoints by Gino Schaap
De waypoints zijn er voor de klanten om het gebouw te kunnen verlaten. de eerste is voor een van de klanten soorten om het gebouw vervroegd te verlaten en de inside is voor de normale klant als ze klaar zijn met eten en de drive through voor de drivethrough klant om weg te gaan


## Reward System by Gino Schaap
Dit is de manier hoe het hoeveelheid geld dat je hebt gemaakt en de hoeveelheid customers op je scherm staat die zich aanpast als er wat bij komt

## Timer V2 by Gino Schaap
De timer is er als een tijds limiet voor de speler zodat ze lichtelijk gehaast de klankten moeten serven en geld moeten verzamelen voordat de tijd voorbij is


## Win Lose Screen by Gino Schaap
Dit scherm komt naar boven als de timer om is en hij laat het verdiende geld zien, of je genoeg klanten hebt geserveerd en er staat of je hebt gewonnen of hebt verloren.


## PlayerMovement by Nikki van Wijngaarden

Een NavMesh based movementsysteem dat spelers overal op de grond laat klicken om daarnatoe te lopen, en ook kort laat zien waar je hebt geklickt.

#gifje?

## Flowchart — PlayerMovement

```mermaid
flowchart TD
    A([Speler tikt / klikt]) --> B[ScreenPointToRay]
    B --> C{Raycast raakt\nInteractableObject?}
    C -- Ja --> Z([Negeer invoer])
    C -- Nee --> D{Raycast raakt\nGround layer?}
    D -- Nee --> Z
    D -- Ja --> E{Geldig NavMesh\npunt gevonden?}
    E -- Nee --> Z
    E -- Ja --> F[agent.SetDestination]
    F --> G[TapMarker spawnen\nop bestemming]
    G --> H[TapMarker animeert\nen keert terug naar pool]
    F --> I[Agent loopt naar bestemming]
    I --> J{Beweging\nvia script?}
    J -- Nee --> K{velocity\ngroter dan 0.01?}
    K -- Ja --> L[Animator Walk = true]
    K -- Nee --> M[Animator Walk = false]
    J -- Ja --> N[Wacht op aankomst]
    N --> O[Warp naar exacte positie\nisStopped = true]
    O --> P{Aanroeper}
    P -- MoveToInteraction --> Q[StartInteraction]
    P -- MoveToTable --> R[TryServeCustomersAtTable]
```

---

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

## CustomerSeating by Nikki van Wijngaarden

Een drag-and-drop systeem waarmee customers kunt op pakken en neer zetten bij een tavel, waarna ze gaan zitten op de stoel dichts bij waar je ze neer hebt gezet. Met visual feedback op de customer bij het oppakken en bij het hoveren boven een stoel.

#gifje?

## Flowchart - CustomerSeating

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

    E --> M([Speler laat los])
    M --> N[Raycast op TableLayer]
    N --> O{Tafel geraakt?}
    O -- Nee --> P[ReturnToOrigin]
    O -- Ja --> Q{HasFreeSeat?}
    Q -- Nee --> P
    Q -- Ja --> R[TrySeatCustomer\ndichtstbijzijnde vrije stoel]
    R --> S{Stoel gevonden?}
    S -- Nee --> P
    S -- Ja --> T[occupied = true\nSnapToSeat]
    T --> U[Draai naar tafel\ncanBeDragged = false\nhasBeenSeated.Invoke]

    P --> V[OnDragEnd animatie\nClearHighLight\n_draggedCustomer = null]
    U --> V
```

---

## Class Diagram

```mermaid
classDiagram
    class CustomerDragManager {
        -SeatHoverManager _seatHoverManager
        -LayerMask customerLayer
        -LayerMask tableLayer
        -LayerMask groundLayer
        -Camera _camera
        -CustomerSeating _draggedCustomer
        -StartDrag(screenpos)
        -Drag(screenpos)
        -EndDrag(screenpos)
    }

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

    class CustomerVisualFeedback {
        -float dragScaleMultiplier
        -float scaleSpeed
        -Vector3 _OrginalScale
        +OnDragStart()
        +OnDragEnd()
    }

    class Table {
        -List~Transform~ seats
        -bool[] _occupied
        +HasFreeSeat() bool
        +TrySeatCustomer(customer, dropPosition) bool
        +IsSeatOccupied(seat) bool
        +FreeSeat(seat)
    }

    class SeatHoverManager {
        -LayerMask seatLayer
        -SeatHighLight _currentHighLight
        +UpdateHover(screenPosition)
        +ClearHighLight()
    }

    class SeatHighLight {
        -GameObject highLightVisual
        -Table _table
        -Transform _seat
        +CanHighLight() bool
        +Show()
        +Hide()
    }

    CustomerDragManager --> CustomerSeating : sleept
    CustomerDragManager --> SeatHoverManager : gebruikt
    CustomerDragManager --> Table : raycasts
    CustomerSeating --> Table : referentie
    CustomerSeating --> CustomerVisualFeedback : GetComponent
    SeatHoverManager --> SeatHighLight : beheert
    SeatHighLight --> Table : IsSeatOccupied
    Table --> CustomerSeating : SnapToSeat
```


## Water Shader by Student Y

Contrary to popular belief, Lorem Ipsum is not simply random text. It has roots in a piece of classical Latin literature from 45 BC, making it over 2000 years old. Richard McClintock, a Latin professor at Hampden-Sydney College in Virginia, looked up one of the more obscure Latin words, consectetur, from a Lorem Ipsum passage, and going through the cites of the word in classical literature, discovered the undoubtable source. Lorem Ipsum comes from sections 1.10.32 and 1.10.33 of "de Finibus Bonorum et Malorum" (The Extremes of Good and Evil) by Cicero, written in 45 BC. This book is a treatise on the theory of ethics, very popular during the Renaissance. The first line of Lorem Ipsum, "Lorem ipsum dolor sit amet..", comes from a line in section 1.10.32.

![](https://user-images.githubusercontent.com/1262745/189135129-34d15823-0311-46b5-a041-f0bbfede9e78.png)

## Some textured and rigged model by Student Y

Contrary to popular belief, Lorem Ipsum is not simply random text. It has roots in a piece of classical Latin literature from 45 BC, making it over 2000 years old. Richard McClintock, a Latin professor at Hampden-Sydney College in Virginia, looked up one of the more obscure Latin words, consectetur, from a Lorem Ipsum passage, and going through the cites of the word in classical literature, discovered the undoubtable source. Lorem Ipsum comes from sections 1.10.32 and 1.10.33 of "de Finibus Bonorum et Malorum" (The Extremes of Good and Evil) by Cicero, written in 45 BC. This book is a treatise on the theory of ethics, very popular during the Renaissance. The first line of Lorem Ipsum, "Lorem ipsum dolor sit amet..", comes from a line in section 1.10.32.

![example](https://user-images.githubusercontent.com/1262745/189135129-34d15823-0311-46b5-a041-f0bbfede9e78.png)

## Some beautifull script by Student Z

Contrary to popular belief, Lorem Ipsum is not simply random text. It has roots in a piece of classical Latin literature from 45 BC, making it over 2000 years old. Richard McClintock, a Latin professor at Hampden-Sydney College in Virginia, looked up one of the more obscure Latin words, consectetur, from a Lorem Ipsum passage, and going through the cites of the word in classical literature, discovered the undoubtable source. Lorem Ipsum comes from sections 1.10.32 and 1.10.33 of "de Finibus Bonorum et Malorum" (The Extremes of Good and Evil) by Cicero, written in 45 BC. This book is a treatise on the theory of ethics, very popular during the Renaissance. The first line of Lorem Ipsum, "Lorem ipsum dolor sit amet..", comes from a line in section 1.10.32.

![example](https://user-images.githubusercontent.com/1262745/189135129-34d15823-0311-46b5-a041-f0bbfede9e78.png)

## Some other Game object by Student Z

Contrary to popular belief, Lorem Ipsum is not simply random text. It has roots in a piece of classical Latin literature from 45 BC, making it over 2000 years old. Richard McClintock, a Latin professor at Hampden-Sydney College in Virginia, looked up one of the more obscure Latin words, consectetur, from a Lorem Ipsum passage, and going through the cites of the word in classical literature, discovered the undoubtable source. Lorem Ipsum comes from sections 1.10.32 and 1.10.33 of "de Finibus Bonorum et Malorum" (The Extremes of Good and Evil) by Cicero, written in 45 BC. This book is a treatise on the theory of ethics, very popular during the Renaissance. The first line of Lorem Ipsum, "Lorem ipsum dolor sit amet..", comes from a line in section 1.10.32.

![example](https://user-images.githubusercontent.com/1262745/189135129-34d15823-0311-46b5-a041-f0bbfede9e78.png)
