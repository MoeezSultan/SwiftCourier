# SwiftCourier
# 📦 SwiftEx Logistics: Intelligent Multi-Threaded Courier Engine

**SwiftEx Logistics** is a high-performance C++ console application designed to simulate a modern supply chain ecosystem. The system handles parcel lifecycles from reception at a General Post Office (GPO) to regional hub delivery using advanced Data Structures, Graph Theory, and Multi-threading.

---

## 🚀 Key Technical Features

### 1. Advanced Data Structures
The engine is built on custom-implemented data structures to ensure $O(1)$ and $O(\log n)$ efficiency where possible:
* **LIFO Stacks:** Used at the GPO to prioritize parcels (Overnight, 1-Day, and 3-Day).
* **FIFO Queues:** Managed at regional hubs for sequential parcel dispatch and delivery.
* **Graphs (Adjacency Lists):** Represents the city map. Each location is a node, and roads are weighted edges (distance in km).
* **Singly Linked Lists:** Powering the `TrackingEvent` system to maintain a dynamic audit trail/history for every parcel.



### 2. Smart Routing Engine
The system uses a **Depth-First Search (DFS)** algorithm to:
* Find all possible routes between the GPO and destinations.
* Calculate the shortest path based on real-time road conditions.
* Allow dynamic **Road Blocking/Unblocking**, forcing the engine to recalculate alternative paths on the fly.

### 3. Asynchronous Delivery (Multi-threading)
Unlike standard CLI apps, SwiftEx uses `std::thread` to process deliveries in the background. This allows the user to continue browsing the menu and tracking other parcels while the "couriers" are delivering in real-time.

---

## 🛠️ System Modules

| Module | Responsibility | Data Structure |
| :--- | :--- | :--- |
| **Routing Engine** | Pathfinding & Road Management | Graph (Adjacency List) |
| **Parcel Manager** | Lifecycle & Metadata | Linked List (History) |
| **GPO Controller** | Priority Sorting | LIFO Stacks |
| **Regional Hubs** | Local Fleet Management | FIFO Queues |



---

## 💻 How to Run

### Prerequisites
* A C++ compiler (GCC/Clang) supporting C++11 or higher.
* Unix-like terminal or Windows CMD (with ANSI support for colors).

### Compilation
Since the project uses multi-threading, you must link the `pthread` library:

```bash
g++ -pthread main.cpp src/*.cpp -o SwiftExLogistics
