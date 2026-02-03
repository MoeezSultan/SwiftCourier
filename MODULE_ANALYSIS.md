# SwiftEx Logistics - Detailed Module Analysis

## Overview
The SwiftEx Logistics system consists of 4 primary modules working in concert to manage parcel sorting, routing, tracking, and delivery operations.

---

# MODULE 1: INTELLIGENT PARCEL SORTING MODULE

## Purpose
Manage the intake and classification of parcels into priority-based storage structures for efficient dispatch.

## Files
- **include/Parcel.h** & **src/Parcel.cpp** - Core parcel entity
- **include/ParcelStack.h** & **src/ParcelStack.cpp** - Priority-based LIFO storage
- **include/TrackingEvent.h** & **src/TrackingEvent.cpp** - Event audit trail
- **src/main.cpp** (Option 1: Add Parcel)
- **src/SwiftExLogistics.cpp** (addParcel() method)

## Architecture

### Data Structure: Parcel Entity
```
Parcel struct:
├── parcelID: string (e.g., "PKG1", "PKG2")
├── destination: string (target location)
├── priority: string (Overnight, 1-Day, 3+ Days)
├── weight: float (kg)
├── currentStatus: string (tracking state)
├── currentLocation: string (current position)
├── eventHistory: TrackingEvent* (linked list of events)
├── next: Parcel* (for stack/queue node linking)
├── deliveryAttempts: int (tracks delivery retry count)
├── isReturned: bool (flagged if returned to GPO)
├── isDelivered: bool (flagged if successfully delivered)
```

### Data Structure: TrackingEvent Chain (Linked List)
```
TrackingEvent* (linked list):
├── timestamp: string (YYYY-MM-DD HH:MM:SS format)
├── event: string (description of event)
├── location: string (where event occurred)
├── status: string (parcel state at that time)
└── next: TrackingEvent* → [next event] → [next] → NULL
```

### Data Structure: ParcelStack (LIFO)
```
Priority-based Stack using Linked List:
  top → [Parcel1*]
         next → [Parcel2*]
                next → [Parcel3*]
                       next → NULL

Three separate stacks maintained:
1. overnightStack   (highest priority)
2. oneDayStack      (medium priority)
3. threePlusStack   (lower priority)
```

## Implementation Logic

### Step 1: Parcel Creation (addParcel)
```
1. Display available destinations (5 locations)
2. User selects destination (input validation: 1-5)
3. Display priority options:
   - 1: Overnight
   - 2: 1-Day
   - 3: 3+ Days
   (input validation: 1-3)
4. Input weight (kg) with validation > 0
5. Check parcel count limit (max 100)
6. Create new Parcel object:
   - Generate unique ID: "PKG" + parcelIDCounter++
   - Initialize with "Parcel Received" event at GPO
7. Store in allParcels[] master array
8. Push to appropriate priority stack:
   if (priority == "Overnight")     → overnightStack.push(parcel)
   else if (priority == "1-Day")    → oneDayStack.push(parcel)
   else                             → threePlusStack.push(parcel)
```

### Step 2: Stack Operations

#### Push Operation (O(1) - Constant Time)
```
push(Parcel* parcel):
  parcel->next = top        // Link new parcel to current top
  top = parcel              // Update top pointer
  count++                   // Increment counter
```
- Time Complexity: **O(1)** - Single pointer assignment
- Space Complexity: **O(1)** - No extra space needed

#### Pop Operation (O(1) - Constant Time)
```
pop():
  if isEmpty() return nullptr
  
  temp = top                // Get top parcel
  top = top->next          // Move to next parcel
  temp->next = nullptr     // Clear linking
  count--                   // Decrement counter
  return temp
```
- Time Complexity: **O(1)** - Single pointer operations
- Space Complexity: **O(1)**

#### Display Operation (O(n) - Linear Time)
```
display():
  traverse top → parcel1 → parcel2 → ... → NULL
  
  For each parcel, print:
  - ID, destination, weight, current status
```
- Time Complexity: **O(n)** where n = parcels in stack
- Space Complexity: **O(1)**

### Step 3: Event Tracking (Linked List)

When an event occurs, a new TrackingEvent node is appended:
```
addEvent(event, location, status):
  1. Get current timestamp using time(0) → tm → strftime()
  2. Create new TrackingEvent with timestamp
  3. Traverse to end of eventHistory linked list
  4. Append new event to the tail
  5. Update parcel's currentStatus and currentLocation
```
- Time Complexity: **O(k)** where k = number of events for this parcel
- Space Complexity: **O(1)** - adds one node

## Input Validation Strategy
```
For each input:
1. cin >> choice
2. if (!cin)  // Check stream state
3. {
     cin.clear()         // Clear error flag
     cin.ignore(10000, '\n')  // Skip bad input
     "Invalid input" message
   }
4. Range validation: 1-5 for destinations, 1-3 for priority
5. Weight validation: weight > 0
6. Parcel limit check: parcelCount < maxParcels (100)
```

## Algorithms Used
- **Stack (LIFO)**: Utilized for priority-based storage
- **Linked List**: Used for event history chain and stack node linking
- **Input Validation**: Stream error checking + range validation
- **Time Stamping**: strftime() for ISO 8601 timestamp format

## Time Complexity Summary
| Operation | Time | Space |
|-----------|------|-------|
| Add Parcel (create + push to stack) | O(1) | O(1) |
| Stack Push | O(1) | O(1) |
| Stack Pop | O(1) | O(1) |
| Display Stack | O(n) | O(1) |
| Add Tracking Event | O(k) | O(1) |
| Display Timeline | O(k) | O(1) |

Where: n = parcels in stack, k = events for a parcel

---

# MODULE 2: PARCEL ROUTING MODULE

## Purpose
Determine optimal delivery paths between locations considering real-time road blockage, maintaining graph connectivity, and calculating shortest routes.

## Files
- **include/RoutingEngine.h** & **src/RoutingEngine.cpp**
- **src/main.cpp** (Option 8: Routing Menu)

## Architecture

### Data Structure: Graph (Adjacency List Representation)
```
Graph with 7 locations (nodes):
0. GPO (main hub)
1. Anarkali
2. Shalimar Garden
3. Mall Road
4. Mughalpura
5. Garhi Shahu
6. Cantt

Edges (bidirectional, weighted by distance in km):
Edge struct:
├── destination: int (target location index)
├── weight: int (distance in km)
├── isBlocked: bool (can be dynamically blocked)
└── next: Edge* (singly linked list)

AdjList adjList[7]:
adjList[0] → Edge(1,10) → Edge(2,35) → Edge(3,12) → NULL
adjList[1] → Edge(0,10) → NULL
adjList[2] → Edge(0,35) → Edge(4,5) → NULL
adjList[3] → Edge(0,12) → Edge(4,14) → Edge(5,10) → NULL
adjList[4] → Edge(3,14) → Edge(2,5) → Edge(5,2) → NULL
adjList[5] → Edge(3,10) → Edge(4,2) → NULL
adjList[6] → (not connected in current setup)
```

### Data Structure: PathInfo
```
PathInfo struct:
├── path[MAX_LOCATIONS]: int (array of location indices)
├── length: int (number of stops in path)
├── totalDistance: int (sum of all edge weights)
└── isValid: bool (path exists and is unblocked)
```

### Data Structure: BlockedRoads (Linked List)
```
BlockedRoad* (singly linked list):
BlockedRoad struct:
├── location1: string
├── location2: string
└── next: BlockedRoad*

blockedRoadsList → [Anarkali ↔ Shalimar] 
                 → [Mall Road ↔ Mughalpura] 
                 → NULL
```

## Implementation Logic

### Algorithm 1: Find All Paths (DFS - Depth First Search)

**Purpose**: Discover all possible routes from source to destination

```
findAllPathsDFS(current, dest, visited[], path[], pathLen, allPaths[], pathCount, currentDist):
  
  1. Mark current node as visited
  2. Add current to path array
  3. Increment pathLen
  
  4. If current == destination:
     - Store this path in allPaths[pathCount]
     - Record path[], length, totalDistance
     - Increment pathCount
     - Return
  
  5. Else:
     - For each Edge in adjList[current]:
       - If edge.destination NOT visited AND NOT blocked:
         - Recursive call: findAllPathsDFS(edge.destination, ...)
     
  6. Backtrack: Mark current as NOT visited (for other path exploration)
```

**Time Complexity**: **O(V + E)** in best case (DAG), **O(V! × E)** in worst case (complete graph)
- V = 7 vertices (locations)
- E ≈ 8-10 edges
- Explores all simple paths without cycles (backtracking enables multiple paths)

**Space Complexity**: **O(V)** for recursion call stack + visited[] array

### Algorithm 2: Find Best Route (Shortest Path with Sorting)

**Purpose**: Return the shortest valid route from all discovered paths

```
findBestRoute(source, destination):
  
  1. Validate locations exist
  2. Initialize:
     - allPaths[] array (max 10 paths)
     - pathCount = 0
     - visited[] = all false
  
  3. Call findAllPathsDFS() to discover all paths
  
  4. If pathCount == 0:
     - No valid routes exist
     - Return empty PathInfo with isValid = false
  
  5. Bubble Sort all discovered paths by totalDistance:
     ```
     for i = 0 to pathCount-2:
       for j = 0 to pathCount-i-2:
         if (allPaths[j].totalDistance > allPaths[j+1].totalDistance):
           swap(allPaths[j], allPaths[j+1])
     ```
  
  6. Return allPaths[0] (shortest path)
```

**Time Complexity**: 
- DFS: **O(V + E)** to **O(V! × E)** depending on graph structure
- Sorting: **O(p² log p)** where p = number of paths (max 10)
- **Total: O(V! × E) + O(p²)** ≈ **O(1)** for this specific graph (constant paths)

**Space Complexity**: **O(V + p)** where p = 10 max paths

### Algorithm 3: Block/Unblock Road

**Purpose**: Dynamically update graph connectivity

#### Block Road Operation (O(E))
```
blockRoad(loc1, loc2):
  
  1. Get index of loc1 and loc2
  2. Traverse adjList[loc1] edges:
     - Find edge to loc2
     - Set edge.isBlocked = true
  
  3. Traverse adjList[loc2] edges:
     - Find edge to loc1
     - Set edge.isBlocked = true
  
  4. Create new BlockedRoad node
  5. Prepend to blockedRoadsList (O(1))
```

**Time Complexity**: **O(E)** where E = average edges per node (2-3)
**Space Complexity**: **O(1)**

#### Unblock Road Operation (O(E + B))
```
unblockRoad(loc1, loc2):
  
  1. Get indices of loc1 and loc2
  2. Traverse adjList[loc1], find and unblock edge
  3. Traverse adjList[loc2], find and unblock edge
  4. Search blockedRoadsList for matching BlockedRoad:
     - Compare (loc1, loc2) or (loc2, loc1)
     - Delete matching node from linked list
```

**Time Complexity**: **O(E + B)** where B = number of blocked roads
**Space Complexity**: **O(1)**

### Algorithm 4: Display All Routes (Sorting)

```
displayAllRoutes(source, destination):
  
  1. Find all paths via DFS
  2. Bubble sort paths by distance
  3. For each path:
     - Print path: loc1 → loc2 → ... → locN
     - Print total distance
     - Mark route 1 as "SHORTEST"
```

**Time Complexity**: **O(p² + p·n)** where p = paths, n = avg path length
**Space Complexity**: **O(p·n)**

## Algorithms Used
- **Depth First Search (DFS)**: Explores all simple paths in graph
- **Backtracking**: Enables discovery of multiple paths to same destination
- **Bubble Sort**: O(p²) sorting of discovered paths by distance
- **Adjacency List Graph**: Efficient for sparse graphs (E ≈ V)
- **Linked List**: Both for edge lists and blocked roads tracking

## Graph Characteristics
```
Vertices: 7
Edges: 8 (bidirectional)
Type: Undirected, Weighted, Sparse
Connectivity: Connected component (GPO connected to all active locations)
Dynamic: Supports edge blocking/unblocking
```

## Time Complexity Summary
| Operation | Time | Space |
|-----------|------|-------|
| Add Road | O(E) | O(1) |
| Find All Paths (DFS) | O(V+E) to O(V!×E) | O(V) |
| Find Best Route | O(V!×E) + O(p²) | O(V+p) |
| Sort Paths | O(p²) | O(1) |
| Block Road | O(E) | O(1) |
| Unblock Road | O(E+B) | O(1) |
| Display Routes | O(p·n) | O(p·n) |

---

# MODULE 3: PARCEL TRACKING SYSTEM

## Purpose
Maintain real-time audit trail of parcel lifecycle and enable query-based tracking by location or ID, with persistent historical storage.

## Files
- **include/Parcel.h** & **src/Parcel.cpp**
- **include/TrackingEvent.h** & **src/TrackingEvent.cpp**
- **src/SwiftExLogistics.cpp** (trackParcelByLocation, trackParcelByID, searchDeliveredHistory, searchFailedDeliveries)
- **src/main.cpp** (Options 5, 6, 10, 11)
- **delivered_history.txt** (persistent storage)
- **failed_deliveries.txt** (persistent storage)

## Architecture

### Tracking Event Chain (Linked List)
```
Each Parcel maintains a linked list of events:

Parcel* p
  └─→ eventHistory
      ├─→ TrackingEvent { timestamp, event, location, status }
      │   └─→ next
      │       ├─→ TrackingEvent { timestamp, event, location, status }
      │       │   └─→ next
      │       │       └─→ TrackingEvent { ... }
      │       │           └─→ next = NULL
```

### File Format: Delivered/Failed History
```
CSV Format (comma-separated):
parcelID,destination,priority,weight,status,location

Example rows:
PKG1,Anarkali,Overnight,5.2,Delivered,Anarkali
PKG2,Shalimar Garden,1-Day,3.5,Delivered,Shalimar Garden
```

## Implementation Logic

### Feature 1: Track Parcel by Location

```
trackParcelByLocation():
  
  1. Display 5 available locations
  2. User selects location (1-5)
  3. Get selectedLocation = locations[choice-1]
  4. Call selectedLoc->showDeliveredParcels()
     - Reads delivered_history.txt
     - Filters rows matching selected location
     - Displays filtered results
```

**Time Complexity**: **O(n)** where n = rows in delivered_history.txt
**Space Complexity**: **O(1)** (streaming read)

### Feature 2: Track Parcel by ID

```
trackParcelByID():
  
  1. Display "Enter Parcel ID: "
  2. Input: id (e.g., "PKG1")
  3. Linear search in allParcels[] array:
     ```
     for i = 0 to parcelCount-1:
       if (allParcels[i]->parcelID == id):
         Call allParcels[i]->displayTimeline()
         return
     ```
  4. If not found in active records:
     - Display message: "Check Search Delivered History for archived parcels"
     - This is expected (parcels deleted after delivery)
```

**Time Complexity**: **O(n)** where n = parcels in allParcels[] (max 100)
**Space Complexity**: **O(1)**

### Feature 3: Display Timeline (for a Parcel)

```
displayTimeline():
  
  Print header with parcel metadata:
  - ID, Destination, Priority
  - Current Status, Current Location
  - Delivery Attempts
  
  Traverse eventHistory linked list:
  for each TrackingEvent:
    Print:
    - [timestamp]
    - Event: {event description}
    - Location: {location}
    - Status: {status}
```

**Timeline Example**:
```
===============================================
        PARCEL TRACKING TIMELINE
===============================================
Parcel ID: PKG1
Destination: Anarkali | Priority: Overnight
Current Status: Delivered
Current Location: Anarkali
Delivery Attempts: 1
-----------------------------------------------
1. [2025-12-28 10:15:30]
   Event: Parcel Received
   Location: GPO
   Status: Received at GPO
   |
2. [2025-12-28 10:16:45]
   Event: Loaded for Dispatch
   Location: GPO
   Status: Ready for Transit
   |
3. [2025-12-28 10:17:20]
   Event: Assigned to Courier
   Location: Anarkali
   Status: Assigned to Courier-C1
   |
4. [2025-12-28 10:18:05]
   Event: Out for Delivery
   Location: In Transit
   Status: On the way
   |
5. [2025-12-28 10:20:00]
   Event: Delivered Successfully
   Location: Anarkali
   Status: Delivered
===============================================
```

**Time Complexity**: **O(k)** where k = events for this parcel
**Space Complexity**: **O(1)** (output only)

### Feature 4: Search Delivered History

```
searchDeliveredHistory():
  
  1. Input parcel ID to search
  2. Open delivered_history.txt for reading
  3. Read file line-by-line:
     ```
     while (getline(inFile, line)):
       if (line contains input parcelID):
         Print matching line
         found = true
         break
     ```
  4. If not found, display "Parcel not found"
  5. Close file
```

**Time Complexity**: **O(n)** where n = lines in delivered_history.txt
**Space Complexity**: **O(1)** (single line buffer)

### Feature 5: Search Failed Deliveries

```
searchFailedDeliveries():
  
  Same as Feature 4, but opens failed_deliveries.txt instead
  
  Enables users to find parcels that exceeded 3 delivery attempts
```

**Time Complexity**: **O(n)** where n = lines in failed_deliveries.txt
**Space Complexity**: **O(1)**

## Data Persistence Strategy

### When Parcel Delivered Successfully
```
1. In deliverParcelsBackground():
   if (delivered->deliveryAttempts <= 3):
     saveDeliveredParcel(delivered)

2. saveDeliveredParcel():
   - Open delivered_history.txt in append mode
   - Write CSV: parcelID,destination,priority,weight,status,location
   - Close file
   - Delete parcel from allParcels[]
   - Free memory
```

### When Parcel Delivery Failed
```
1. In deliverParcelsBackground():
   if (delivered->deliveryAttempts > 3):
     saveFailedParcel(delivered)

2. saveFailedParcel():
   - Open failed_deliveries.txt in append mode
   - Write CSV: parcelID,destination,priority,weight,Failed,GPO
   - Close file
   - Delete parcel from allParcels[]
   - Free memory
```

## Algorithms Used
- **Linear Search**: For trackParcelByID and history search
- **String Matching**: line.find(id) for searching files
- **Linked List Traversal**: For event timeline display
- **File I/O**: ifstream/ofstream for persistence

## Memory Model
```
Active Parcels in Memory:
├─ allParcels[0] → Parcel { eventHistory → [...] }
├─ allParcels[1] → Parcel { eventHistory → [...] }
└─ ...

After Delivery/Failure:
- Parcel pointer saved to file
- Parcel deleted from allParcels[]
- Memory freed
- History retained in file (CSV)
```

## Time Complexity Summary
| Operation | Time | Space |
|-----------|------|-------|
| Track by Location | O(n) | O(1) |
| Track by ID | O(n) | O(1) |
| Display Timeline | O(k) | O(1) |
| Add Event | O(k) | O(1) |
| Search History (delivered) | O(n) | O(1) |
| Search History (failed) | O(n) | O(1) |
| Save to File | O(1) | O(1) |

Where: n = parcels/lines in file, k = events for a parcel

---

# MODULE 4: COURIER OPERATIONS ENGINE

## Purpose
Manage courier assignments, parcel delivery execution with retry logic, route handling, and priority-based delivery delays.

## Files
- **include/Courier.h** & **src/Courier.cpp**
- **include/Location.h** & **src/Location.cpp**
- **src/SwiftExLogistics.cpp** (dispatchParcels, deliverParcels, deliverParcelsBackground)
- **src/main.cpp** (Options 3, 4, 7)

## Architecture

### Courier Entity
```
Courier struct:
├── courierID: string (e.g., "C1", "C2")
├── name: string (e.g., "Overnight Courier")
├── priorityType: string (Overnight, 1-Day, 3+ Days)
├── parcelsDelivered: int (delivery counter)
├── isActive: bool
└── assignedQueue: ParcelQueue* (FIFO queue of parcels)
```

### Location Entity
```
Location struct:
├── locationName: string (e.g., "Anarkali")
├── overnightCourier: Courier* (for overnight priority)
├── oneDayCourier: Courier*   (for 1-day priority)
├── threePlusCourier: Courier* (for 3+ days priority)
├── pickupQueue: ParcelQueue* (parcels waiting to be assigned)
└── warehouseQueue: ParcelQueue* (parcels in warehouse)
```

### System Structure
```
SwiftExLogistics:
├── locations[5] (5 cities)
│   ├─ Location[0] "Anarkali"
│   │  ├─ overnightCourier → assignedQueue
│   │  ├─ oneDayCourier → assignedQueue
│   │  └─ threePlusCourier → assignedQueue
│   ├─ Location[1] "Shalimar Garden"
│   │  └─ (similar structure)
│   └─ ...Location[4]
├── overnightStack (GPO priority-3 stack)
├── oneDayStack (GPO priority-2 stack)
├── threePlusStack (GPO priority-1 stack)
└── transitQueue (parcels in transit from GPO)
```

## Implementation Logic

### Step 1: Dispatch Parcels from GPO

**Purpose**: Transfer parcels from priority stacks at GPO to location-specific courier queues

```
dispatchParcels():
  
  totalDispatched = 0
  
  --- Process Overnight Parcels ---
  while (!overnightStack.isEmpty()):
    p = overnightStack.pop()  // O(1) - get from top
    p.addEvent("Loaded for Dispatch", "GPO", "Ready for Transit")
    transitQueue.enqueue(p)    // O(1) - add to transit
    
    // Route to destination courier
    for i = 0 to 4:
      if (locations[i].locationName == p.destination):
        tp = transitQueue.dequeue()  // O(1)
        locations[i].overnightCourier.assignParcel(tp)  // Enqueue to courier
        totalDispatched++
        break
  
  --- Process 1-Day Parcels ---
  (Same logic with oneDayStack and oneDayCourier)
  
  --- Process 3+ Days Parcels ---
  (Same logic with threePlusStack and threePlusCourier)
  
  Print: "Total Dispatched: {totalDispatched}"
```

**Time Complexity**: 
- Popping all parcels: **O(n)** where n = total parcels
- Location matching: **O(n × 5)** = **O(n)**
- **Total: O(n)** amortized

**Space Complexity**: **O(1)** (no extra data structures)

### Step 2: Deliver Parcels (Background Threading)

**Purpose**: Non-blocking background delivery processing

```
deliverParcels() [Main thread]:
  1. clearScreen()
  2. Spawn background thread:
     thread deliveryThread(&SwiftExLogistics::deliverParcelsBackground, this)
  3. Call deliveryThread.detach()
  4. Return immediately to main menu
  5. Main thread continues (non-blocking)
```

**Threading Model**: 
- Uses `std::thread` (C++11)
- `detach()` allows independent execution
- Main menu responsive while delivery happens

**Time Complexity**: **O(1)** - only thread creation/detach

### Step 3: Delivery Processing (Background)

```
deliverParcelsBackground():
  
  // For each of 5 locations
  for i = 0 to 4:
    // For each of 3 couriers at this location
    if (!locations[i].overnightCourier.assignedQueue.isEmpty()):
      delivered = locations[i].overnightCourier.deliverNextParcel(
        router, &overnightStack, &oneDayStack, &threePlusStack
      )
      
      if (delivered != nullptr):
        if (delivered.deliveryAttempts > 3):
          saveFailedParcel(delivered)
        else:
          saveDeliveredParcel(delivered)
        
        // Remove from active memory
        Remove delivered from allParcels[]
        delete delivered
    
    // Similar for oneDayCourier and threePlusCourier
```

**Loop Analysis**:
- Outer loop: 5 locations
- Inner: 3 couriers per location = 15 total
- Per courier: dequeue and delivery attempt

**Time Complexity**: **O(15 × d)** = **O(d)** where d = max deliveries per courier
**Space Complexity**: **O(1)**

### Algorithm: Deliver Next Parcel

```
deliverNextParcel(router, stacks...):
  
  1. Check if courier queue empty:
     if assignedQueue.isEmpty(): return nullptr
  
  2. Dequeue next parcel:
     parcel = assignedQueue.dequeue()  // O(1) FIFO
  
  3. Find optimal route:
     bestRoute = router.findBestRoute("GPO", parcel.destination)
  
  4. Check if route exists:
     if (!bestRoute.isValid):
       // All roads blocked, route to return stack
       parcel.isReturned = true
       parcel.addEvent("All Routes Blocked", "GPO", "Returned to GPO")
       
       // Push back to appropriate stack
       if (parcel.priority == "Overnight"):
         overnightStack.push(parcel)
       else if (parcel.priority == "1-Day"):
         oneDayStack.push(parcel)
       else:
         threePlusStack.push(parcel)
       
       return nullptr  // Reattempt later
  
  5. Record delivery attempt:
     parcel.addEvent("Out for Delivery", "In Transit", "On the way")
     parcel.deliveryAttempts++
  
  6. Delivery simulation with priority-based delay:
     ```
     if (parcel.deliveryAttempts <= 3):
       parcel.addEvent("Delivered Successfully", destination, "Delivered")
       parcel.isDelivered = true
       parcelsDelivered++
       
       // Priority-based sleep (simulates real delivery time)
       if (priority == "Overnight"):
         sleep(1)      // 1 second
       else if (priority == "1-Day"):
         sleep(2)      // 2 seconds
       else:
         sleep(3)      // 3 seconds (slowest)
       
       return parcel  // Success
     ```
  
  7. Max attempts exceeded:
     ```
     else:
       parcel.isReturned = true
       parcel.addEvent("Return to Sender", "GPO", "Max Attempts Reached")
       return parcel  // Return for failure logging
     ```
```

**Time Complexity**: **O(1 + path_search)** 
- Dequeue: O(1)
- Route finding: O(V! × E) but typically O(1) for this graph
- Sleep: O(1) (external)
- **Total: O(1)** amortized

**Space Complexity**: **O(1)**

## Retry Logic
```
Delivery Attempts Counter:
- Initial: deliveryAttempts = 0
- Each delivery try: deliveryAttempts++
- Max retries allowed: 3
- If deliveryAttempts > 3:
  → Failed delivery
  → Save to failed_deliveries.txt
  → Return to sender (GPO)
```

## Priority-Based Delay
```
Simulates real-world delivery time hierarchy:

Overnight (highest priority):
  sleep(1)  → 1 second

1-Day (medium):
  sleep(2)  → 2 seconds

3+ Days (lowest):
  sleep(3)  → 3 seconds

Implemented via unistd.h sleep() function
```

## Failure Handling

### Case 1: All Routes Blocked
```
When router.findBestRoute() returns invalid PathInfo:
1. Set parcel.isReturned = true
2. Add event: "All Routes Blocked"
3. Push back to original priority stack
4. Return nullptr (will retry next cycle)
5. Parcel remains in active memory for retry
```

### Case 2: Max Delivery Attempts Exceeded
```
When parcel.deliveryAttempts > 3:
1. Set parcel.isReturned = true
2. Add event: "Return to Sender"
3. Return parcel object
4. Caller saves to failed_deliveries.txt
5. Memory freed, parcel removed from allParcels[]
```

## Algorithms Used
- **Queue (FIFO)**: Courier assignment queue for order preservation
- **Stack (LIFO)**: Return to sender pushes back to priority stacks
- **Graph Routing**: DFS path finding for delivery routes
- **Threading**: std::thread for non-blocking delivery
- **Sleep/Delay**: Priority-based timing simulation

## Time Complexity Summary
| Operation | Time | Space |
|-----------|------|-------|
| Assign Parcel to Courier | O(1) | O(1) |
| Dequeue for Delivery | O(1) | O(1) |
| Find Route | O(1) | O(1) |
| Deliver Next Parcel | O(1) | O(1) |
| Dispatch All Parcels | O(n) | O(1) |
| Background Delivery (full cycle) | O(d) | O(1) |

Where: n = total parcels, d = deliveries per cycle

---

# INTEGRATION: HOW MODULES WORK TOGETHER

## Complete Parcel Lifecycle

```
┌─────────────────────────────────────────────────────────────┐
│ 1. PARCEL CREATION (Sorting Module)                         │
├─────────────────────────────────────────────────────────────┤
│ User selects: Destination, Priority, Weight                 │
│ → Parcel object created with ID "PKG1", "PKG2", etc.        │
│ → Added to allParcels[] master array                        │
│ → Pushed to priority stack (Overnight/1-Day/3+Days)         │
│ → First event recorded: "Parcel Received" at GPO            │ 
│ COMPLEXITY: O(1)                                            │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 2. PARCEL DISPATCH (Courier Operations Module)              │
├─────────────────────────────────────────────────────────────┤
│ User selects: Dispatch Parcels                              │
│ → For each priority level:                                  │
│   • Pop from priority stack                                 │
│   • Add event: "Loaded for Dispatch"                        │
│   • Enqueue to transit queue                                │
│   • Match destination to location                           │
│   • Assign to location's courier (matching priority)        │
│ → Each location's 3 couriers now have assigned parcels      │
│ COMPLEXITY: O(n) where n = total parcels                    │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 3. PARCEL DELIVERY (All 4 Modules)                          │
├─────────────────────────────────────────────────────────────┤
│ User selects: Deliver Parcels                               │
│                                                             │
│ Background Thread Spawned:                                  │
│ ─────────────────────────────────────────────────────────   │
│ For each location's 3 couriers:                             │
│   • Dequeue parcel from courier queue                       │
│   • [ROUTING MODULE] Find best route (GPO → destination)    │
│   • If routes blocked: Return to priority stack, retry      │
│   • If route valid: Increment deliveryAttempts              │
│   • Simulate delivery with priority delay (sleep)           │
│   • [TRACKING MODULE] Add event: "Delivered Successfully"   │
│   • [SORTING MODULE] Check if parcel.deliveryAttempts > 3   │
│                                                             │
│ After Delivery:                                             │
│   • If successful (attempts ≤ 3):                           │
│     - Save to delivered_history.txt                         │
│   • If failed (attempts > 3):                               │
│     - Save to failed_deliveries.txt                         │
│   • Delete from allParcels[]                                │
│   • Free memory                                             │
│                                                             │
│ Main Menu: Returns immediately (non-blocking)               │
│ COMPLEXITY: O(d) where d = deliveries per cycle             │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 4. PARCEL TRACKING & ARCHIVAL (Tracking Module)             │
├─────────────────────────────────────────────────────────────┤
│ User can:                                                   │
│ • Track by Location: Filter delivered_history.txt           │
│ • Track by ID: Search allParcels[] or history files         │
│ • View Delivered: Search delivered_history.txt              │
│ • View Failed: Search failed_deliveries.txt                 │
│ • Display Timeline: Show event chain for active parcel      │
│                                                             │
│ Persistent Files:                                           │
│ • delivered_history.txt: CSV of successful deliveries       │
│ • failed_deliveries.txt: CSV of failed parcels              │
│ • parcel_counter.txt: Auto-increment ID counter             │
│                                                             │
│ COMPLEXITY: O(n) for file searches                          │
└─────────────────────────────────────────────────────────────┘
```

## Data Flow Diagram


                    ┌────────────────────┐
                    │   USER INPUT       │
                    │ (Main Menu)        │
                    └────────────────────┘
                            ↓
              ┌─────────────┼──────────────┐
              ↓             ↓              ↓
          [Option 1]    [Option 3]     [Option 4]
          Add Parcel    Dispatch       Deliver
              ↓             ↓              ↓
         ┌────────┐    ┌──────────┐   ┌────────────┐
         │ Sorting│    │ Sorting  │   │  Courier   │
         │ Module │    │& Courier │   │ Operations │
         │        │    │ Operations   │            │
         └────┬───┘    └────┬─────┘   └──────┬─────┘
              │             │                 │
              ↓             ↓                 ↓
         ┌──────────┐  ┌─────────┐   ┌─────────────────┐
         │ Priority │  │ Courier │   │  Routing Module │
         │ Stacks   │  │ Queues  │   │  (DFS Pathfind) │
         └────┬─────┘  └────┬────┘   └────────┬────────┘
              │             │                 │
              └─────────────┼─────────────────┘
                            ↓
                    ┌────────────────────┐
                    │ Tracking Module    │
                    │ (Event Chain)      │
                    └────────────────────┘
                            ↓
                    ┌────────────────────┐
                    │ File Persistence   │
                    │ (CSV Storage)      │
                    └────────────────────┘
```

## Key Design Patterns

### 1. Producer-Consumer Pattern
- **Producer**: dispatchParcels() populates courier queues
- **Consumer**: deliverParcels() consumes from queues

### 2. Event Sourcing Pattern
- Every state change recorded as TrackingEvent
- Event chain forms audit trail
- No data loss, complete history preserved

### 3. Priority Queue Pattern
- Three priority stacks instead of single sorted queue
- LIFO ensures FCFS within priority level
- Better performance than priority-based sorting

### 4. Background Worker Pattern
- Delivery happens in background thread
- Main thread remains responsive
- Non-blocking user experience

### 5. Persistent State Pattern
- Critical data (delivery results) saved to files
- Survives application restart
- Query accessible via search functions

---

# OVERALL SYSTEM COMPLEXITY

## Global Time Complexities

| Scenario | Time |
|----------|------|
| Create N parcels | O(N) |
| Dispatch N parcels to couriers | O(N) |
| Deliver D parcels | O(D × (routing + delivery)) |
| Display all tracking history | O(N × K) where K = events per parcel |
| Search file with M lines | O(M) |
| Find shortest route with DFS | O(V+E) to O(V!×E) |

Where: N = total parcels, D = deliveries, V = 7 vertices, E ≈ 8 edges, M = file lines

## Space Complexities

| Structure | Space |
|-----------|-------|
| allParcels[] | O(N) |
| Event history per parcel | O(K) |
| Priority stacks | O(N) |
| Courier queues | O(N) |
| Graph adjacency list | O(V+E) |
| Call stack (DFS) | O(V) |

## Scalability Considerations

### Current Constraints
- Max parcels: 100 (allParcels array)
- Max paths found: 10 (stored in array)
- Max locations: 7
- Max blocked roads: Unlimited (linked list)

### Bottlenecks
- Linear search for parcel by ID: O(N) → Could use hash table
- Bubble sort of paths: O(p²) → Could use merge sort O(p log p)
- File search: O(M) → Could use indexed database

### Optimization Opportunities
1. Use hash table (unordered_map) for parcel ID lookup: O(1)
2. Implement priority queue (heap) instead of sorting: O(log p)
3. Use database instead of CSV files: O(log M)
4. Implement parcel ID compression: Reduce memory per parcel
5. Add caching for frequently searched parcels

---

# CONCLUSION

The SwiftEx Logistics system demonstrates a well-integrated design of four distinct modules:

1. **Intelligent Sorting**: Manages intake and priority classification
2. **Routing**: Finds optimal delivery paths with dynamic obstruction handling
3. **Tracking**: Maintains complete audit trail with persistent storage
4. **Courier Operations**: Executes deliveries with retry logic and threading

Each module uses appropriate data structures (Stacks, Queues, Linked Lists, Graphs) and algorithms (DFS, Sorting, Linear Search) optimized for their purpose. The integration creates a complete logistics pipeline from parcel creation to archived delivery.

**Overall Time Complexity**: O(N + D × (V+E)) for typical operations
**Overall Space Complexity**: O(N + V + E)

Where: N = parcels, D = deliveries, V = locations, E = roads
