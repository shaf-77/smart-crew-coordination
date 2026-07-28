# Smart-Crew-Coordination

## Table of Contents

- [Problem Statement](#problem-statement)
- [Overview](#overview)
- [Solution](#solution)
- [Features](#features)
- [Communication Model](#communication-model)
- [Screenshots](#screenshots)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Future Enhancements](#future-enhancements)
- [Current Limitations](#current-limitations)
- [Team](#team)

## Problem Statement
Existing digital coordination systems for fishing crews fail in harsh marine environments due to poor usability, unreliable connectivity, and disruption of natural workflows, leading to low adoption.

## Overview
The Smart Crew Coordination System is a dual-interface coordination system for fishing crews, consisting of a Boat Operator Dashboard and a Crew Smartband Interface. It enables seamless task assignment, communication, and emergency alerts between operators and crew members.

## Solution
The system connects boat operators and crew members through synchronized interfaces. Operators can assign tasks and send alerts, while crew members receive updates, acknowledge tasks, send voice snippets, and trigger SOS alerts through a simple and intuitive interface.

## Features

### Boat Operator Dashboard
- Assign tasks using visual icons
- Send short voice messages
- Broadcast emergency alerts
- View task completion status
- Monitor crew activity logs
- Receive SOS alerts

### Crew Smartband Interface
- Receive task assignments
- Visual icon-based task display
- One-tap task completion
- Send short voice snippets
- Emergency SOS button
- Simple and easy-to-use interface

### Accessibility
- Visual icon-based communication for low-literacy users
- Minimal interaction for faster operation
- Easy to understand without relying on English text

## Communication Model

### Prototype
**Socket.IO** – Enables real-time synchronization between the Boat Operator Dashboard and Crew Smartband Interface.

### Real-World Deployment
**Bluetooth Mesh** – Offline communication for task assignments, acknowledgements, SOS alerts, and status updates.
**Wi-Fi Direct** – Offline local communication for short voice snippets between the operator and crew.

## Screenshots
### Boat Operator Dashboard
<img width="400" height="200" alt="INITIAL OPERATOR DASHBOARD" src="https://github.com/user-attachments/assets/756d1205-e7c7-4795-a0b0-8e3424a8f58d" />

*Assign tasks, monitor logs, and send emergency alerts.*

### Crew Smartband Interface
<img width="400" height="200" alt="INITIAL SB" src="https://github.com/user-attachments/assets/f2352b51-93c1-44b5-8a47-00a087d0ece3" />

*Receive tasks, send voice snippets, and trigger SOS alerts.*

### Task Assignment
<img width="400" height="200" alt="ASSIGN TASK OP" src="https://github.com/user-attachments/assets/ad0593ad-4161-42e8-90ce-8d0a72fab670" />
<img width="400" height="200" alt="TASK ASSIGN SB" src="https://github.com/user-attachments/assets/6d45b7bc-cf89-4150-90b9-45cad7fbefcb" />

*Visual icon-based task assignment for easy understanding.*

### Voice Snippet 
<img width="400" height="200" alt="VOICE OP" src="https://github.com/user-attachments/assets/18a77386-a427-4801-a8a3-b9bb45e930b0" />
<img width="400" height="200" alt="VOICE SB" src="https://github.com/user-attachments/assets/1b4c8fd2-5341-47e8-9481-440b466eb926" />

*Audio-based crew communication and instruction support.*

### Emergency Alert
<img width="400" height="200" alt="EMERGENCY OP" src="https://github.com/user-attachments/assets/085d4853-8a1b-40ef-a450-b470f0b80bf0" />
<img width="400" height="200" alt="EMERGENCY SB" src="https://github.com/user-attachments/assets/c6ada984-e715-412c-a601-440312d8cd1f" />

*Emergency alert sent by operator to crew member.*

### SOS Alert
<img width="400" height="200" alt="SOS SB" src="https://github.com/user-attachments/assets/0c2d73a4-7021-40fd-bd99-0232a7673aca" />

*Instant emergency notifications between crew to operator.*

### Activity Log
<img width="400" height="200" alt="LOG" src="https://github.com/user-attachments/assets/2e399121-e0ae-450f-ab34-4c1f70604b02" />

*Track task completion and communication history.*


## Project Structure

```
Smart-Crew-Coordination/
│
├── public/
│   ├── operator.html
│   └── smartband.html
│
├── server.js
├── package.json
├── package-lock.json
└── README.md
```

## Tech Stack

### Frontend
- HTML5
- CSS3
- Vanilla JavaScript

### Backend
- Node.js
- Express.js

### Real-Time Synchronization (Prototype)
- Socket.IO

### Proposed Communication (Real-World Deployment)
- Bluetooth Mesh (Tasks, acknowledgements, SOS, status updates)
- Wi-Fi Direct (Short voice snippets)

### Development Tools
- Git
- GitHub
- VS Code

## Future Enhancements

- Integrate Bluetooth Mesh for offline communication.
- Enable Wi-Fi Direct for voice snippet transmission.
- Add GPS-based crew location tracking.
- Integrate weather and sea-condition alerts.
- Support multiple regional languages.
- Implement AI-powered voice command recognition.
- Add cloud synchronization for trip history and analytics.

## Current Limitations

- The Smartband interface is currently implemented as a web-based prototype.
- Communication is simulated using Socket.IO.
- Bluetooth Mesh and Wi-Fi Direct are proposed for real-world deployment.
- GPS tracking and weather integration are not included.
- AI-powered voice recognition is not yet implemented.

## Team

- Shaubin Fathima
- Aasiya Hadiya 
- MP Maleeha Fathima
- Fathima Saniya

