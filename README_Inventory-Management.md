# Inventory Management System with Mobile Integration

A proposed full-stack inventory tracking system with a mobile app. It is the CIS 462 Group 2 project at Grand Valley State University.

**Team:** Aliah Vega, Connor Buckley, Taylor Jager, Josh Scotto
**Faculty advisor:** Sorio Boit
**Proposal date:** September 17, 2025
**Status:** proposal stage. This repository currently holds the project plan, and the features below are planned, not built.

## Problem

Many businesses lose money to outdated inventory systems, manual tracking errors and delayed stock updates, which cause overstocking or unexpected shortages. Without real-time visibility and proactive alerts, decisions suffer and the supply chain is disrupted.

## Objectives

- Inventory is accurate and up to date.
- The system sends accurate reorder alerts.
- Inventory processes are streamlined.

## Planned features

| Tier | Features |
|---|---|
| Core | Dashboard UI, database, barcode scanning, automated sorting |
| Advanced | Predictive analytics, per-user permissions, user authentication |
| Stretch | Integration with other business tools, multi-location management, IoT integration |

Also planned: real-time synchronization across devices, automated reorder alerts when supplies run low, role-based access (view, edit, approve), and BI dashboards for stock levels, usage trends and supply chain performance.

## Tech stack

| Area | Choice | Why |
|---|---|---|
| Frontend | React / React Native (JavaScript) | One codebase for iOS and Android |
| Backend | Python and PHP | Python for data processing, PHP for APIs and database integration |
| Database | Firebase | Serverless, fast cross-platform sync |
| Cloud | AWS (Firebase) | Scalability, security and reliability |
| Monitoring and testing | Wireshark, Expo Go, Android Studio | Network analysis and device emulation |
| Collaboration | GitHub (private repo and wiki), OneDrive, Discord | Code, documents and communication |

## Team roles

- **Aliah Vega:** monitoring and testing, cross-platform reliability and performance.
- **Connor Buckley:** front-end implementation in React.
- **Taylor Jager:** backend implementation in Python and PHP.
- **Josh Scotto:** Firebase management, user authentication and screen implementation.

## Related products

Katana (cloud inventory software), QuickBooks (real-time tracking and low-stock alerts), Brightpearl (product and sales analysis, accounting) and Sortly (inventory for small businesses).

## Ethics and professionalism

- **Security:** Firebase data validation, SSL encryption and access controls.
- **Accessibility:** the app will follow WCAG standards.
- **Privacy:** sensitive data is encrypted in transit and at rest through Firebase.

## Getting started

There is no code to run yet. When the app is added, document here how to install dependencies, configure the Firebase project and start the app in Expo Go.
