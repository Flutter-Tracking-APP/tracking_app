# 🚚 Flowrist Driver – Delivery Tracking App

<h3 align="center">Smart Delivery Management & Real-Time Location Tracking 📍</h3>

<p align="center">
  A Flutter-based companion application for Flowrist, designed to help delivery drivers manage orders, navigate delivery routes, and track their delivery activities.
</p>

<p align="center">
  <b>Built with Flutter • Dart • BLoC • Clean Architecture</b>
</p>

---

## 📱 App Screenshots

Explore the Driver Tracking application through the following screenshots:

<!-- Replace the image URLs with your actual GitHub screenshot links -->

<table>
  <tr>
    <td align="center">
      <b>Login Screen</b><br/>
      <img src="https://github.com/Flutter-Tracking-APP/tracking_app/blob/docs/readme/assets/screenshots/Screenshot%202026-12-07%20163509.png" width="300" alt="Driver Login Screen"/>
    </td>
    <td align="center">
      <b>Apply Screen</b><br/>
      <img src="https://github.com/Flutter-Tracking-APP/tracking_app/blob/docs/readme/assets/screenshots/Screenshot%202026-12-07%20164535.png" width="300" alt="Driver Apply Screen"/>
    </td>
    <td align="center">
      <b>Forget Password Screen</b><br/>
      <img src="https://github.com/Flutter-Tracking-APP/tracking_app/blob/docs/readme/assets/screenshots/Screenshot%202026-12-07%20163523.png" width="300" alt="Forget Password Screen"/>
    </td>
    <td align="center">
      <b>Profile Screen</b><br/>
      <img src="https://github.com/Flutter-Tracking-APP/tracking_app/blob/docs/readme/assets/screenshots/Screenshot%202026-12-07%20163554.png" width="300" alt="Profile Screen"/>
    </td>
  </tr>
  <tr>
    <td align="center">
      <b>Home screens</b><br/>
      <img src="https://github.com/Flutter-Tracking-APP/tracking_app/blob/docs/readme/assets/screenshots/Screenshot%202026-12-07%20163610.png" width="300" alt="Home Screen"/>
    </td>
    <td align="center">
      <b>Order Result Screens</b><br/>
      <img src="https://github.com/Flutter-Tracking-APP/tracking_app/blob/docs/readme/assets/screenshots/Screenshot%202026-12-07%20163632.png" width="300" alt="Order Result Screen"/>
    </td>
    
  </tr>
</table>

---

## 📖 About The Project

**Flowrist Driver** is a companion mobile application developed using Flutter and Dart as part of the Flowrist Flower Delivery System.

The application is designed for delivery drivers, providing an interface to access delivery orders and support the delivery process through location-based services and map integration.

It works alongside the main Flowrist customer application, helping connect customer orders with the delivery workflow.

The project focuses on clean architecture, scalable code, efficient state management, REST API integration, and location services.

## ✨ Features

- 🔐 **Authentication:** Secure driver login and authentication.
- 🏠 **Dashboard:** Access the main driver application interface.
- 📦 **Order Management:** View and manage assigned delivery orders.
- 📋 **Order Details:** Access relevant information about delivery orders.
- 🗺️ **Maps Integration:** Interactive maps powered by OpenStreetMap.
- 📍 **Location Tracking:** Location-based functionality to support delivery activities.
- 🧭 **Route Navigation:** Route calculation and navigation support using OSRM.
- 👤 **Driver Profile:** Access and manage driver information.
- 🔔 **Notifications:** Stay informed about relevant delivery updates.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Framework | Flutter |
| Programming Language | Dart |
| State Management | BLoC / Cubit |
| Architecture | Clean Architecture |
| Design Principles | SOLID Principles |
| Design Pattern | Repository Pattern |
| Dependency Injection | GetIt, Injectable |
| Networking | Dio, Retrofit |
| Navigation | GoRouter |
| Maps | Flutter Map |
| Map Provider | OpenStreetMap |
| Routing Engine | OSRM |
| Notifications | Firebase Cloud Messaging |
| Secure Storage | Flutter Secure Storage |
| Serialization | json_serializable |
| Code Generation | build_runner |
| Version Control | Git & GitHub |

## 🏗️ Project Architecture

The application follows **Clean Architecture**, ensuring separation of concerns, maintainability, testability, and scalability.

The codebase is divided into three main layers:

### 1. Presentation Layer

Responsible for the user interface and application interaction.

- Screens and reusable widgets.
- Cubits and states.
- UI state management.
- Driver interactions and delivery workflows.

### 2. Domain Layer

Contains the core business logic of the application.

- Entities.
- Use Cases.
- Repository Contracts.
- Delivery-related business rules.

### 3. Data Layer

Responsible for data management and communication with external services.

- Data Sources.
- API Services.
- Data Models.
- Repository Implementations.
- JSON Serialization.

## 🔌 Backend Integration

The application communicates with backend services through RESTful APIs.

Key technologies and practices include:

- Dio for HTTP requests.
- Retrofit for API service generation.
- JSON serialization and deserialization.
- Repository Pattern for data handling.
- Authentication and secure token management.
- Centralized network configuration and error handling.

## 🗺️ Maps & Location Services

Location-based services support the delivery workflow and help drivers work with delivery destinations.

- **Flutter Map:** Interactive map rendering.
- **OpenStreetMap:** Map data provider.
- **OSRM:** Route calculation and routing support.
- **Location Services:** Location-based functionality for delivery activities.

## 🔗 Integration with Flowrist

Flowrist Driver is part of the larger **Flowrist Flower Delivery System**.

The system consists of:

- **Flowrist Customer App:** Allows customers to browse flowers, place orders, and follow their orders.
- **Flowrist Driver App:** Supports drivers with delivery-related workflows and location services.

Together, these applications support the customer ordering and delivery experience.

## 🔔 Push Notifications

Firebase Cloud Messaging (FCM) can be used to deliver relevant notifications and keep drivers informed about delivery updates, depending on the implemented backend notification workflows.

## 💉 Dependency Injection

GetIt and Injectable are used to manage dependencies and provide a scalable dependency injection setup.

This helps reduce tight coupling and makes application components easier to test and maintain.

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Flutter SDK
- Dart SDK
- Android Studio or Visual Studio Code
- Git

### Installation

**1. Clone the repository**

```bash
git clone <repository-url>
```

**2. Navigate to the project directory**

```bash
cd <project-folder>
```

**3. Install dependencies**

```bash
flutter pub get
```

**4. Generate required files**

```bash
dart run build_runner build --delete-conflicting-outputs
```

**5. Run the application**

```bash
flutter run
```

## 👨‍💻 My Contributions

As a Flutter Developer, my contributions included:

- Developing responsive and reusable Flutter UI components.
- Implementing application features using BLoC and Cubit.
- Applying Clean Architecture principles and SOLID concepts.
- Integrating REST APIs using Dio and Retrofit.
- Implementing dependency injection using GetIt and Injectable.
- Working with Flutter Map and OpenStreetMap.
- Integrating routing services using OSRM.
- Implementing secure local storage.
- Collaborating with team members using Git and GitHub.

## 👥 Team Members

- Add team member names here.

## 📂 Project Structure

```text
lib/
├── config/
│   ├── di/
│   ├── routes/
│   └── theme/
│
├── core/
│   ├── api/
│   ├── base/
│   ├── constants/
│   ├── errors/
│   ├── storage/
│   └── utils/
│
├── features/
│   ├── auth/
│   ├── home/
│   ├── orders/
│   ├── order_details/
│   ├── tracking/
│   └── profile/
│
└── main.dart
```

*Note: Adjust the structure above to match the actual repository folders and features.*

## 📌 Project Status

Developed as a companion application within the Flowrist Flower Delivery System.

---

<p align="center">
  <b>Made with ❤️ using Flutter & Dart</b>
</p>
