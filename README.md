# AI Health Companion

An AI-powered health lifestyle assistant that helps users understand food, manage nutrition, and build healthier daily habits through multimodal AI.

## Product Vision

The product is not a traditional calorie tracker or travel planner.

It is an AI companion that understands users' goals and provides personalized assistance through conversation and visual understanding.

Target users:

- People who want to lose weight
- People who care about blood sugar management
- People who want healthier eating habits
- Travelers who need help understanding local food and menus

## Core Philosophy

```
See → Understand → Advise → Record → Improve
```

Users can simply take a photo or chat with the AI. The system understands the context and provides suitable recommendations.

## Core Features

### 1. AI Vision Food Analysis

Users can upload photos of:

- Food
- Restaurant menus
- Packaged products
- Local dishes during travel

AI provides:

- Food recognition
- Ingredient analysis
- Estimated calories
- Macronutrients
- Glycemic impact reference
- Health suggestions

### 2. AI Health Conversation

A personalized AI assistant that understands user goals and history.

Examples:

- "Can I eat this while losing weight?"
- "I ate noodles today, what should I eat tonight?"
- "Recommend a healthier choice from this menu."

### 3. AI Health Planning

Users define their goals:

- Weight loss
- Blood sugar management
- Healthy lifestyle
- Travel eating balance

AI generates personalized suggestions based on user preferences and records.

### 4. Travel Food Assistant

Travel is an application scenario, not the core product.

Features include:

- Menu translation
- Local food understanding
- Food recommendations
- Travel diet assistance

## System Architecture

```
Flutter Mobile App
          |
Spring Boot Backend
          |
Python AI Service
          |
LLM + Vision Model
          |
Nutrition Knowledge Base
```

## Tech Stack

### Mobile

- Flutter
- Dart

### Backend

- Spring Boot
- MySQL
- Redis
- Docker

### AI

- Python
- LLM API
- Vision Model
- LangGraph
- Prompt Engineering

## Development Roadmap

### Phase 1 - MVP

Goal: Build the first usable AI health assistant.

- Food image recognition
- Nutrition analysis
- AI health chat
- User health goals

### Phase 2

Personalized health experience.

- Food diary
- Health reports
- Personalized recommendations
- User memory

### Phase 3

Advanced AI assistant.

- Travel food mode
- Menu translation
- Multi-agent workflow
- Wearable device integration
