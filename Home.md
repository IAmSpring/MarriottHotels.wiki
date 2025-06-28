# Marriott Hotels AI Platform

Welcome to the Marriott Hotels AI Platform documentation! This wiki provides comprehensive information about our next-generation hotel management system that combines cutting-edge AI technology with exceptional hospitality services.

## 🌟 Quick Links
- [Technical Documentation](https://github.com/IAmSpring/MarriottHotels/tree/main/docs/architecture)
- [Development Setup](https://github.com/IAmSpring/MarriottHotels/tree/main/docs/devops)
- [API Reference](https://github.com/IAmSpring/MarriottHotels/tree/main/docs/backend)
- [Contributing Guidelines](https://github.com/IAmSpring/MarriottHotels/blob/main/README.md)

## 📱 Demo Videos
- [Marriott Hotel Platform Demo](https://github.com/IAmSpring/MarriottHotels/blob/main/docs/Marriott%20Hotel%20Platform.mov)
- [Platform Documentation Overview](https://github.com/IAmSpring/MarriottHotels/blob/main/docs/Marriott%20Hotel%20Documentation.mov)
- [Admin Dashboard Walkthrough](https://github.com/IAmSpring/MarriottHotels/blob/main/docs/Marriott%20Hotel%20Admin.mov)
- [Feature Walkthrough](https://github.com/IAmSpring/MarriottHotels/blob/main/docs/Marriott%20Hotel%20Walkthrough.mov)

## 🎯 Overview

The Marriott Hotels AI Platform represents a revolutionary approach to hotel management and guest services, combining traditional hospitality excellence with cutting-edge artificial intelligence.

### Core Features

#### 🤖 AI-Powered Services
- **AI Concierge Assistant**: 24/7 natural language guest support
- **Voice-Enabled Interactions**: Seamless voice commands and queries
- **Smart Recommendations**: Personalized guest experience suggestions
- **Automated Booking Management**: AI-assisted reservation handling

#### 🏨 Hotel Management
- **Dynamic Room Management**: Real-time availability and pricing
- **Intelligent Booking System**: Automated scheduling and confirmation
- **Resource Optimization**: AI-driven resource allocation
- **Guest Experience Tracking**: Personalized preference management

#### 🎛️ Admin Dashboard
- **Comprehensive Control Center**: All-in-one management interface
- **Real-time Analytics**: Advanced metrics and reporting
- **Staff Management**: Scheduling and task assignment
- **Inventory Control**: Automated stock management

### Technical Architecture

```mermaid
graph TD
    A["Frontend React App"] --> B["Next.js Server"]
    B --> C["GraphQL API"]
    B --> D["REST API"]
    C --> E["Prisma ORM"]
    D --> E
    E --> F["SQLite Database"]
    B --> G["AI Services"]
    G --> H["OpenAI Integration"]
    G --> I["Voice Processing"]
    J["Admin Dashboard"] --> B
    K["Authentication"] --> B
```

### Technology Stack

#### Frontend
- **Framework**: React with Next.js
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **State Management**: React Context + Custom Hooks

#### Backend
- **Server**: Node.js with Next.js API Routes
- **API**: GraphQL + REST endpoints
- **Database**: SQLite with Prisma ORM
- **Authentication**: NextAuth.js

#### AI Integration
- **Language Model**: OpenAI GPT
- **Voice Processing**: Custom Pipeline
- **Natural Language Understanding**: Custom Intent Processing

#### Testing & Quality
- **E2E Testing**: Cypress
- **Type Safety**: TypeScript
- **Code Quality**: ESLint + Prettier

## 🚀 Getting Started

To get started with the Marriott Hotels AI Platform, check out:
1. [Development Setup Guide](https://github.com/IAmSpring/MarriottHotels/tree/main/docs/devops/environment-management.md)
2. [Local Environment Configuration](https://github.com/IAmSpring/MarriottHotels/tree/main/docs/infrastructure/infrastructure-setup.md)
3. [Contributing Guidelines](https://github.com/IAmSpring/MarriottHotels/blob/main/README.md)

## 📚 Documentation Structure

Our documentation is organized into the following main sections:

- **[Technical Documentation](https://github.com/IAmSpring/MarriottHotels/tree/main/docs/architecture)**
  - [Architecture Overview](https://github.com/IAmSpring/MarriottHotels/blob/main/docs/architecture/system-overview.md)
  - [Component Documentation](https://github.com/IAmSpring/MarriottHotels/blob/main/docs/architecture/component-structure.md)
  - [API Reference](https://github.com/IAmSpring/MarriottHotels/blob/main/docs/backend/api-design.md)
  - [Database Schema](https://github.com/IAmSpring/MarriottHotels/blob/main/docs/backend/database-schema.md)

- **[User Guides](https://github.com/IAmSpring/MarriottHotels/tree/main/docs/features)**
  - [Admin Dashboard Guide](https://github.com/IAmSpring/MarriottHotels/blob/main/docs/features/chatbot-implementation.md)
  - [Booking Management](https://github.com/IAmSpring/MarriottHotels/blob/main/docs/backend/server-architecture.md)
  - [AI Assistant Usage](https://github.com/IAmSpring/MarriottHotels/blob/main/docs/ai/assistant-architecture.md)
  - [Voice Command Reference](https://github.com/IAmSpring/MarriottHotels/blob/main/docs/ai/voice-processing.md)

- **[Development](https://github.com/IAmSpring/MarriottHotels/tree/main/docs/devops)**
  - [Setup Guide](https://github.com/IAmSpring/MarriottHotels/blob/main/docs/devops/environment-management.md)
  - [Best Practices](https://github.com/IAmSpring/MarriottHotels/blob/main/docs/devops/ci-cd-pipeline.md)
  - [Testing Guidelines](https://github.com/IAmSpring/MarriottHotels/blob/main/docs/testing/testing-strategy.md)
  - [Deployment Procedures](https://github.com/IAmSpring/MarriottHotels/blob/main/docs/deployment/production-pipeline.md)

- **[API Reference](https://github.com/IAmSpring/MarriottHotels/tree/main/docs/backend)**
  - [GraphQL Schema](https://github.com/IAmSpring/MarriottHotels/blob/main/docs/backend/api-design.md)
  - [REST Endpoints](https://github.com/IAmSpring/MarriottHotels/blob/main/docs/backend/server-architecture.md)
  - [Authentication](https://github.com/IAmSpring/MarriottHotels/blob/main/docs/backend/authentication.md)
  - [Rate Limiting](https://github.com/IAmSpring/MarriottHotels/blob/main/docs/backend/server-architecture.md)
