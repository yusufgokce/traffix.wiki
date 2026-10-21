Welcome to the Traffix wiki design page!

# Design
## User Stories & Acceptance
<!-- # User Stories & Acceptance Criteria

## Context
This section lists the user stories for Traffix, our parking lot management simulator, and the acceptance criteria we'll use to check that each one works. Stories come from our proposal personas (Dr. Imani, Bartholomew) and Lab 2. Each story is tagged Now, Next or Later to match our prioritization, and the Now stories make up the MVP.

**EPIC:** Help drivers find an open parking spot quickly without circling the lot.

## Content

### US-1: Guided to the nearest open spot (Now)
As a university instructor, I want to be guided to the nearest open spot so that I'm not late for my lecture.
- Given the lot is more than 50% full, When I enter the lot, Then guide lights lead me to the nearest open spot.
- Given I'm following the guide lights, When I reach the target spot, Then the spot is marked as taken for other drivers.

### US-2: See which lots are full (Now)
As a store manager without a designated parking, I want to know which lots are completely full so that I don't waste time and I can reroute to a different lot.
- Given I've entered my destination, When I request parking options, Then each nearby lot shows how many spots are open.
- Given a lot has no open spots, When it appears in the list, Then it's marked as full and placed below lots with space.

### US-3: Park close to the building (Now)
As a dad doing grocery shopping, I want to know the closest open spot to my target building so that I don't have to walk far with my kid.
- Given I've entered my destination, When I request parking options, Then open spots are sorted by distance to the building.
- Given I select a spot, When I confirm it, Then I get directions to that spot.

### US-4: Redirected when my spot is taken (Next)
As a traveller catching a flight, I want to be redirected if my spot gets taken so that I don't miss my flight.
- Given my target spot gets taken before I reach it, When the system detects it, Then I'm redirected to the next closest open spot within 5 seconds.
- Given I've been redirected, When the new route is ready, Then the guide lights update to show the new path.

### US-5: Accessible parking (Next)
As a student with limited mobility, I want to be guided to the nearest accessible spot so that I don't have to travel far to the building.
- Given I'm registered as disabled, When I enter the lot, Then I'm guided to the nearest open accessible spot.
- Given all accessible spots are taken, When I enter the lot, Then I'm guided to the open regular spot closest to the building.

### US-6: Live lot occupancy (Now)
As a parking lot operator, I want to see the live status of every spot so that I know when the lot is getting congested.
- Given the simulation is running, When a car parks or leaves, Then that spot's status updates on the grid within 5 seconds.
- Given 50% or fewer spots are open, When I view the lot, Then it's marked as congested.

### US-7: Park away from other cars (Later)
As a driver who wants space around my car, I want to find a spot with no cars beside it so that my car is less likely to get damaged.
- Given the lot is less than 50% full, When I request a spot, Then I'm shown spots with no cars in the spots on either side.
- Given no such spot exists, When I request a spot, Then I'm shown the nearest open spot instead.

## Decisions (if any)
- A lot counts as congested when 50% or fewer of its spots are open - team, Lab 2
- Spot availability in the MVP is simulated data, not real sensors - team, proposal
- Accessible spots show open/taken status like regular spots (from peer test) - team, Lab 2

## Next Steps
- [ ] Confirm which Now stories are in the first build (<owner>, <date>)
- [ ] Add acceptance criteria for ticketing drivers who ignore guide lights (<owner>, <date>) -->
## Architecture & Components
<!-- # Architecture & Components

## 1. System Overview

The Smart Parking App is designed to help drivers find available parking spaces near their destinations. The system allows users to view parking locations, check availability, compare prices where information is available, get directions, and temporarily reserve parking spaces.

The system consists of a user interface, parking search and map component, reservation management component, notification component, backend services, and a database. These components work together to provide drivers with a convenient and reliable parking experience.

## 2. Main System Components

### 2.1 User Interface

The user interface is the part of the application that drivers interact with. It allows users to enter their destination, view available parking spaces, check parking details, and make or cancel reservations.

### 2.2 Parking Search and Map Component

This component helps drivers find parking spaces near their destinations. It displays parking locations and, where data is available, information about availability, distance, estimated travel time, and prices. Users can use this information to select a suitable parking space.

### 2.3 Reservation Management Component

This component manages temporary parking reservations. It allows users to reserve an available space for a limited period. The system must check that a space is still available before confirming a reservation. Once confirmed, the space should be unavailable to other users for the reservation period. Expired or cancelled reservations should release the space.

### 2.4 Notification Component

This component informs users about important reservation updates, including successful bookings, cancellations, expiration, and changes in availability. Notifications help drivers respond when their selected parking space is no longer available.

### 2.5 Backend Services

The backend processes requests from the user interface and coordinates the parking search, reservation, and notification components. It applies the application's rules, checks availability, and communicates with the database.

### 2.6 Database

The database stores information needed by the application, including parking locations, space availability, reservation details, and relevant user information. The backend reads and updates this information when users search for or reserve parking spaces.

## 3. Component Interactions

The components interact in the following way:

1. A driver enters a destination through the user interface.
2. The parking search component requests suitable parking information from the backend.
3. The backend retrieves the relevant information from the database and returns available parking options.
4. The driver selects a parking space and requests a temporary reservation.
5. The backend checks the current availability and confirms the reservation only if the space can still be reserved.
6. The database is updated, and the notification component informs the driver of the result.
7. If a reservation expires or is cancelled, the system releases the space so another driver can reserve it.

## 4. Key Architectural Considerations

- **Reliability:** The system should avoid confirming the same parking space to multiple drivers.
- **Usability:** Parking information and reservation steps should be simple and clear.
- **Scalability:** The design should allow additional parking locations and users to be supported as the application grows.
- **Privacy and security:** User and reservation information should be protected from unauthorized access.
- **Availability accuracy:** Parking information should be updated when reliable availability data is available. If live data is unavailable, the application should clearly communicate the limitations.

## 5. Assumptions and Dependencies

The application depends on having parking-location and availability information. Map and navigation services may be required to display parking locations and provide directions. Real-time availability and notifications will depend on the data sources and services available to the project.

## 6. Next Steps

- [ ] Confirm the system components with the project team.
- [ ] Agree on the programming languages, frameworks, and database to be used.
- [ ] Confirm which mapping and navigation services the application will use.
- [ ] Review how parking reservations, availability updates, and notifications will work together.
- [ ] Check that the architecture aligns with the team's user stories and acceptance criteria.
- [ ] Review and update this document based on feedback from team members.
- [ ] Commit the completed `Architecture.md` file and submit a pull request for review. -->
## Data & Content
<!-- # Data & Content

## Context

This section describes the data and content needed for dynamic4Traffix, a parking lot management software simulator. The system will represent parking spaces, vehicles, parking sessions, and parking availability to help simulate how a parking lot operates.

## Content

### 1. Parking Spaces
- Each parking space should have a unique space ID.
- Each space should have a status, such as available or occupied.
- Spaces may include a location or section identifier to help users find them.
- The simulator should update space availability when vehicles enter or leave.

### 2. Vehicles
- Each vehicle should have a unique identifier.
- Vehicle information may include a license plate number and vehicle type.
- Vehicle records should be associated with their active parking sessions when applicable.

### 3. Parking Sessions
- Each parking session should have a unique session ID.
- A session should record the vehicle, assigned parking space, entry time, and exit time.
- The simulator may calculate parking duration using the entry and exit times.
- Active sessions should be distinguishable from completed sessions.

### 4. Parking Lot Information
- The system should represent the total number of parking spaces.
- It should display the number of available and occupied spaces.
- Parking availability should be updated when the status of a space changes.

### 5. Data Management
- Unique identifiers should be used to distinguish records.
- Data should remain consistent when vehicles enter, move through, or leave the simulated parking lot.
- Invalid operations, such as assigning an already occupied space, should be handled appropriately.
- The data structures and storage method will depend on the implementation selected by the development team.

## Decisions (if any)

- The proposed core data entities are Parking Spaces, Vehicles, and Parking Sessions — owner: Development Team, date: October 20, 2026.
- The team will confirm the final data structures and required vehicle information based on the project requirements.

## Next Steps

- [ ] Confirm the required data fields and features with the team (owner: Development Team, due date: TBD).
- [ ] Agree on the data structures and how parking availability will be updated (owner: Development Team, due date: TBD).
- [ ] Review this document through a GitHub Pull Request (owner: Document Author, due date: TBD). -->
## Risks & Constraints
<!-- # Risk Constraints

This document outlines the core operational risks, system constraints, and functional boundaries for The Dynamic 4 parking management and guidance system (CS1161 Lab 2).

---

## 1. System Constraints & Operational Limits

The parking assistance system operates under strict environmental and technical boundaries to ensure safety, reliability, and fairness:

* **Lot Congestion Threshold (50% Rule):** 
  * **Low Congestion (<50% full):** The system displays a comprehensive grid of all empty spots and allows drivers flexibility in choosing their location, including options for premium or isolated parking away from adjacent vehicles.
  * **High Congestion (>50% full):** The system automatically switches logic to active guidance, utilizing physical guide lights to route drivers directly to the nearest available open space to minimize circling and traffic blockages.
* **Real-Time Latency Limit:** 
  * The system MUST update spot status and redirect the driver within **5 seconds** if their target spot is taken, because outdated information causes more circling and congestion.
* **Accessibility and Priority Constraints:** 
  * Accessible (disabled) parking spaces are restricted, and the app allows users to register as disabled to direct them to the nearest accessible spot, or the closest regular spot if none are free.

---

## 2. Identified Risks & Mitigation Strategies

| Risk Category | Description / Failure Mode | Impact | Mitigation Strategy |
| :--- | :--- | :--- | :--- |
| **Data Latency / Outdated Status** | Outdated information causes more circling and congestion when a target spot is taken. | High (Causes driver frustration, circling, and gridlock) | Implement a strict 5-second timeout rule to update spot status and redirect the driver if their target spot is taken. |
| **Enforcement & Compliance Failure** | Vehicles park outside a guided spot or in an accessible spot without registration. | Medium-High (Degrades system reliability and fairness) | Flag vehicles parked outside a guided spot or in an accessible spot without registration so they can be ticketed, keeping the guidance system reliable and protecting accessible spots. |
| **Peak Load Congestion** | High-volume events (e.g., when so many people are there on the first Saturday of the month) overwhelm available lot capacity. | High (Complete gridlock and prolonged search times) | Transition automatically to showing available parking spots during peak periods and guiding users along designated paths. |
| **Hardware / Sensor Failure** | Grid display or LED guide lights fail to register vehicle presence accurately. | Medium (Loss of automated routing trust) | Fallback to user-selected destination choices via the mobile app interface and peer-reviewed routing patterns. |

---

## 3. Compliance and Enforcement Policy

To maintain the integrity of the guidance system, the following operational protocols are enforced:
1. **Dynamic Rerouting:** Guide lights flash yellow when a spot is taken, and immediately flash green once a new route is calculated.
2. **Access Control:** The app reserves parking spaces closer to the destination, and guide lights flash RED quickly to show abled drivers that the spot is not for them, ensuring disabled parking spots are shown only to disabled people.

## Next Steps
- [ ] Finalize the 5-second timeout rule for spot updates and dynamic guide light rerouting (Yusuf, 2026-11-02)
- [ ] Complete the prototype frames and test peer feedback implementation (Beverly, 2026-11-04)
``` -->