# Elevator System - Low Level Design

## Overview

This Java project is a synchronous, single-process Low-Level Design (LLD) implementation of a multi-elevator control system. It models multiple elevators and floors, an external panel (UP/DOWN requests), internal elevator panels (destination selection), and a pluggable scheduler for assigning elevators to calls. The focus is on clear object-oriented design and correct scheduling behaviour — not on persistence, concurrency, or distribution.

## Features

- Support for multiple elevators and configurable floors.
- External panel per floor (UP / DOWN requests).
- Internal panel inside each elevator (destination selection).
- Pluggable scheduling strategy via the `Scheduler` interface.
- Two scheduler implementations provided: `FCFSScheduler` and `SSTFScheduler`.
- Basic safeguards: weight sensor (overload) and maintenance mode.

## System Design

- Design approach: Object-Oriented Design (OOD) following core SOLID ideas:
  - Single Responsibility: each class has focused responsibilities.
  - Open/Closed: new schedulers can be added without changing core system logic.
  - Liskov Substitution: scheduler implementations are interchangeable via the `Scheduler` interface.
  - Interface Segregation & Dependency Inversion: `ElevatorSystem` depends on the `Scheduler` abstraction.
- Pattern used: Strategy Pattern to select scheduling algorithm at runtime.
- Deliberate constraints: the system avoids overengineering (no complex state pattern, no threading, no distributed system concepts).

## Algorithms

1. FCFS (First Come First Serve)
   - Requests are handled in the order they arrive. The scheduler enqueues requests in a FIFO queue and assigns them to available elevators in arrival order.
   - Advantage: simple and fair by arrival time.

2. SSTF (Shortest Seek Time First)
   - For each incoming request the scheduler picks the elevator with the smallest absolute floor distance:

     distance = abs(currentFloor - requestFloor)

   - Tie-breakers: prefer an idle elevator; if still tied, use a deterministic rule (e.g., lowest elevator id).
   - Advantage: minimizes immediate travel distance for the current assignment.

## Class Structure

- `ElevatorSystem`
  - Central coordinator. Receives requests from panels, holds the `List<Elevator>`, and delegates assignment to a `Scheduler`.

- `Elevator`
  - Represents a single elevator. Key fields: `id`, `currentFloor`, `direction` (IDLE/UP/DOWN), `status` (IDLE/MOVING/MAINTENANCE), `weightSensor`, and a collection of `stops`.
  - Key methods: `addStop(int floor)`, `moveOneStep()`, `openDoor()`, `closeDoor()`.

- `Request`
  - Encapsulates a call. External requests include `floor` and `direction` (UP/DOWN); internal requests carry a `destinationFloor`. Includes sequence/timestamp for FCFS.

- `Scheduler` (interface)
  - Abstracts elevator selection policy. Core method: `Elevator assignElevator(List<Elevator> elevators, Request request)`.

- `FCFSScheduler`
  - Implements FCFS using a `Queue<Request>` and assignment in arrival order.

- `SSTFScheduler`
  - Implements SSTF by computing distances from each elevator to the request floor and selecting the minimal one (respecting maintenance/exclusion rules).

- `ExternalPanel`
  - Per-floor (or centralized) interface that creates external `Request` objects and submits them to `ElevatorSystem`.

- `InternalPanel`
  - Inside an elevator; forwards destination requests to its parent `Elevator` which manages stops.

Support classes: `WeightSensor` (overload checks), `Door` (open/close actions).

## Data Structures

- `List<Elevator>` (e.g., `ArrayList`)
  - Reason: small, fixed or bounded number of elevators; simple indexed traversal and iteration are sufficient.

- `Queue<Request>` (e.g., `LinkedList`) for FCFS and for buffering requests
  - Reason: supports FIFO semantics and temporary buffering when no elevator is immediately assignable.

- Optional `TreeSet<Integer>` or `PriorityQueue<Integer>` for elevator stops
  - Reason: `TreeSet` keeps ordered unique stops (useful for monotonic travel), `PriorityQueue` supports custom next-stop ordering. Both help deduplicate and efficiently fetch the next stop.

## Edge Cases

- Elevator overload
  - Detected by `WeightSensor`. Elevator refuses boarding and additional internal requests until weight is safe; external request remains in queue.

- Maintenance mode
  - Elevators in `MAINTENANCE` status are excluded from assignment. Outstanding stops can be redistributed or kept queued depending on policy.

- No elevator available
  - Incoming requests are enqueued. Scheduler retries assignment when elevators become available. Requests are not dropped.

- Multiple elevators same distance
  - Deterministic tie-breaker: prefer idle elevators; if still tied, pick the lowest `id` to keep behavior predictable.

## Simplifications

- The system is synchronous and single-threaded for clarity and deterministic behavior.
- No database or persistent storage is used.
- No threading, concurrency primitives, or asynchronous callbacks are used.
- No distributed system concepts are modelled.
- Avoids overengineering: simple status flags (IDLE/MOVING/MAINTENANCE) are used instead of a full state-machine framework.

## How to Run

From the project root (single-package layout):

```bash
# compile
javac *.java

# run the sample scenario implemented in Main
java Main
```

Notes:
- If classes are in named packages, compile and run with the package-qualified class names and correct classpath.
- `Main` demonstrates instantiation of `ElevatorSystem` with either `FCFSScheduler` or `SSTFScheduler`.

## Example Flow

1. A passenger on floor 3 presses UP on the external panel. `ExternalPanel` creates `Request(floor=3, direction=UP)` and submits it to `ElevatorSystem`.
2. `ElevatorSystem` delegates assignment to the active `Scheduler`.
   - `SSTFScheduler` computes distances and selects the closest non-maintenance elevator.
   - `FCFSScheduler` enqueues and assigns by arrival order.
3. The assigned `Elevator` receives the stop and calls `moveOneStep()` in the synchronous simulation until it reaches floor 3, then `openDoor()`.
4. Passenger boards and uses `InternalPanel` to select destination floor 7; elevator adds stop 7 and continues.

Illustrative console output:

```
[ExternalPanel] Call registered: floor=3, direction=UP
[Scheduler:SSTF] Selected Elevator-1 (currentFloor=1, distance=2)
[Elevator-1] Moving 1 -> 3
[Elevator-1] Arrived at 3; Doors open
[InternalPanel] Passenger selects 7
[Elevator-1] Added stop 7
[Elevator-1] Moving 3 -> 7
[Elevator-1] Arrived at 7; Doors open
```

---

This README is intended for academic or interview evaluation: it documents the design decisions, algorithms, and simplifications applied in a focused, testable LLD implementation of a multi-elevator system.
