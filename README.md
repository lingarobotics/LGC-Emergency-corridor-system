# LGC Emergency Corridor System (ECS)

### Creating awareness before the siren arrives.

---

## Project Motto

**Saving every possible second—without compromising public safety—through informed cooperation between emergency services and society.**

---

## Vision

LGC Emergency Corridor System (ECS) is founded on a simple belief:

### Saving even a single second can contribute to saving a life.

Emergency response is not solely the responsibility of ambulance services, hospitals, or emergency personnel. It is a collective effort involving citizens, infrastructure, technology, and awareness.

ECS aims to reduce avoidable emergency response delays by creating real-time awareness among citizens before an ambulance reaches their vicinity. By enabling timely notifications and responsible public cooperation, the system seeks to improve emergency mobility while maintaining the safety of both citizens and ambulance occupants.

The goal is not merely to track ambulances.

The goal is to build a system where technology helps society cooperate more effectively during emergencies.

Every notification sent, every obstacle avoided, and every second saved contributes toward a faster emergency response.

Because when lives depend on time, even a single second becomes valuable.

---

# Overview

LGC Emergency Corridor System (ECS) is a real-time ambulance awareness and citizen notification platform designed to reduce emergency response delays through predictive alerts and route-based public awareness.

Unlike traditional systems that focus primarily on traffic signal prioritization, ECS focuses on empowering citizens with timely information, allowing roads to clear before the ambulance reaches the affected area.

The system combines:

* IoT-based ambulance movement detection
* Real-time backend processing
* Route prediction
* Mobile notifications
* Citizen awareness

to create a digital emergency corridor.

---

# Problem Statement

Ambulances frequently lose valuable time navigating through traffic, especially in densely populated urban environments.

In many situations, citizens become aware of an approaching ambulance only after hearing the siren or visually spotting the vehicle.

By that time, valuable seconds may already have been lost.

Current solutions often focus on:

* Traffic signal prioritization
* Emergency vehicle routing
* Infrastructure-level traffic management

While these solutions are important, they do not directly address public awareness and cooperative response.

ECS introduces a proactive awareness model.

Traditional Response:

```text
Ambulance Arrives
↓
Citizens Notice
↓
Citizens React
```

ECS Response:

```text
Ambulance Starts
↓
Route Identified
↓
Citizens Informed Early
↓
Citizens Cooperate
↓
Response Delay Reduced
```

The objective is to create a digital emergency corridor through awareness, prediction, and timely communication.

---

# Core Idea

The system continuously monitors ambulance movement.

As the ambulance progresses along its route:

1. Position updates are received
2. Route is identified
3. Future movement is predicted
4. Nearby citizens are determined
5. Alerts are generated
6. Citizens receive notifications

The result is earlier awareness and faster road clearance.

---

# High-Level Architecture

```text
Physical World
      ↓
IoT Detection Layer
      ↓
Communication Layer
      ↓
Spring Boot Backend
      ↓
Notification Engine
      ↓
Citizen Mobile Application
```

---

# System Components

## 1. Ambulance Detection Layer

A prototype ambulance vehicle is used during development and demonstration.

The vehicle travels through a simulated road network.

Movement is detected using checkpoints positioned throughout the route.

Example:

```text
Hospital
   ↓
Checkpoint A
   ↓
Checkpoint B
   ↓
Checkpoint C
```

Each checkpoint crossing generates a movement event.

---

## 2. IoT Communication Layer

### ESP32 Controller

ESP32 acts as the bridge between the physical world and software systems.

Responsibilities:

* Detect checkpoint events
* Process sensor signals
* Generate movement events
* Transmit updates to backend APIs
* Maintain communication reliability

Example Event:

```json
{
  "ambulanceId": "AMB001",
  "checkpointId": "CP_B",
  "timestamp": "2027-02-10T10:30:15"
}
```

---

## 3. Backend Intelligence Layer

### Technology Stack

Backend:

* Java 21
* Spring Boot
* Spring Security
* Spring Data JPA
* PostgreSQL
* WebSocket
* JWT Authentication

The backend acts as the system brain.

Responsibilities:

* Receive ambulance updates
* Track route progression
* Predict future movement
* Identify affected areas
* Generate citizen alerts
* Maintain audit logs
* Deliver notifications

---

# Route Prediction Engine

The Route Engine determines:

```text
Current Position
↓
Current Route
↓
Likely Next Route
↓
Affected Areas
```

Example:

```text
Checkpoint A Triggered
Checkpoint B Triggered
```

System predicts:

```text
Route A Confirmed
```

and alerts only citizens located on that route.

---

# Citizen Notification Engine

The notification engine transforms movement events into awareness alerts.

Example:

```text
🚑 Ambulance Approaching

Distance:
1.2 km

Estimated Arrival:
45 seconds

Please move aside safely.
```

Types of Alerts:

* Emergency Service Started
* Ambulance Approaching
* Route Updated
* Emergency Broadcast

---

# Citizen Mobile Application

The mobile application serves as the citizen-facing platform.

Responsibilities:

* Receive alerts
* Display ambulance status
* Show estimated arrival time
* Provide safety instructions
* Display route information

Technology:

* React
* TypeScript
* Progressive Web App (PWA)
* Firebase Cloud Messaging (Optional)

---

# Why Mobile Notifications?

Citizens already carry smartphones.

Instead of requiring:

* Dedicated hardware
* External alert devices
* Specialized receivers

the system leverages existing devices.

Benefits:

* Practical deployment
* Lower infrastructure cost
* Better scalability
* Faster adoption

---

# Prototype Demonstration Architecture

```text
Prototype Ambulance
        ↓
Checkpoint Detection
        ↓
ESP32
        ↓
Spring Boot Backend
        ↓
Notification Engine
        ↓
Citizen Mobile Application
```

---

# Demonstration Flow

### Step 1

Ambulance begins service.

Backend records:

```text
Emergency Service Started
```

---

### Step 2

Vehicle crosses checkpoint.

Backend receives update.

---

### Step 3

Route prediction engine identifies likely path.

---

### Step 4

Affected area is determined.

---

### Step 5

Notification generated.

---

### Step 6

Citizen mobile application receives alert.

---

# Database Design

## Ambulance

```text
ambulance_id
status
current_checkpoint
last_updated
```

---

## Checkpoints

```text
checkpoint_id
name
sequence
location
```

---

## Citizens

```text
citizen_id
name
device_token
location
```

---

## Notifications

```text
notification_id
citizen_id
message
status
sent_at
```

---

## Event Logs

```text
event_id
ambulance_id
checkpoint_id
timestamp
```

---

# Educational Outcomes

## Robotics & Automation

* Sensor Integration
* IoT Systems
* Embedded Controllers
* Real-Time Event Handling

## Software Engineering

* Backend Development
* REST APIs
* Authentication
* Database Design
* WebSocket Communication

## Systems Engineering

* Event-Driven Architecture
* Real-Time Processing
* Notification Systems
* Distributed Components

---

# Future Enhancements

## GPS-Based Tracking

Replace checkpoint detection with live GPS coordinates.

---

## Live Map Integration

Support:

* Google Maps
* OpenStreetMap

---

## Hospital Integration

Connect directly with emergency dispatch systems.

---

## Smart Signal Integration

Future extension:

```text
Ambulance Tracking
↓
Traffic Signal Priority
```

---

## AI-Based Route Prediction

Predict congestion and recommend optimal emergency routes.

---

## Multi-Ambulance Support

Handle multiple emergency vehicles simultaneously.

---

# Expected Benefits

* Faster emergency response
* Increased public awareness
* Reduced ambulance delays
* Improved emergency coordination
* Better societal cooperation
* Scalable emergency notification system

---

# Project Status

Current Phase:

Research, Architecture Design, and Prototype Planning

Planned Prototype:

IoT + Spring Boot + Mobile Notification Integration

---

# Author

Ramalingam Jayavelu

Founder – LGC Systems

B.E. Robotics & Automation Engineering

---

## Closing Statement

ECS is not merely an ambulance tracking platform.

It is an awareness-driven emergency response system designed to help society cooperate more effectively during critical moments.

Through real-time detection, intelligent processing, and timely citizen notifications, ECS seeks to reduce avoidable delays and create safer emergency corridors.

Because saving even a single second can contribute to saving a life.
