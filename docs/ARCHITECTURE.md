# AI Health Companion Architecture

## Product Overview

The system is designed as a multimodal AI health assistant.

The core interaction is:

```
User Input
    |
    |
Text / Image
    |
AI Understanding Layer
    |
Personalized Recommendation
```

The application supports three primary capabilities:

1. AI Vision Food Analysis
2. AI Health Conversation
3. AI Health Planning

Travel scenarios are built as an extension layer.

---

# High Level Architecture

```

                 Flutter Mobile App
                         |
                         |
                 Spring Boot Backend
                         |
        ---------------------------------
        |                               |
 User Service                  AI Gateway Service
        |                               |
        |                         Python AI Service
        |                               |
        |              --------------------------------
        |              |              |              |
     MySQL       Vision Model       LLM        Health Knowledge Base
        |
     Redis Cache

```

---

# Application Modules

## Mobile Application

Responsibilities:

- User interaction
- Camera capture
- Chat interface
- Food analysis display
- Health dashboard

Main modules:

```
mobile
 |
 ├── auth
 ├── chat
 ├── vision
 ├── health
 ├── records
 └── profile
```

---

# Backend Service

Spring Boot handles business logic.

Modules:

## User Module

Stores:

- User profile
- Health goals
- Preferences

## Food Record Module

Stores:

- Food images
- Recognition results
- Nutrition information
- User feedback

## Conversation Module

Stores:

- AI conversations
- Context history
- User memory

## Recommendation Module

Generates:

- Personalized suggestions
- Health reports

---

# AI Service

Python service handles AI capabilities.

Modules:

## Vision Analysis

Input:

Image

Output:

- Food recognition
- Ingredient analysis
- Nutrition estimation

---

## Health Assistant

Provides:

- Daily nutrition advice
- Goal-based recommendations
- Conversational assistance

---

## Agent Layer

Future multi-agent architecture:

```
User
 |
AI Router
 |
----------------------------
|             |             |
Food Agent  Health Agent  Travel Agent
```

---

# Data Flow Example

## Food Analysis

```
User takes photo
        |
Flutter uploads image
        |
Backend receives request
        |
AI Vision Model analyzes image
        |
Nutrition engine evaluates result
        |
LLM generates personalized advice
        |
Result stored in user history
```

---

# Future Extensions

- Apple Health integration
- Wearable devices
- Continuous glucose monitoring data
- Travel assistant mode
- Personalized AI health coach
