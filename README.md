# CNI Interoperability Platform

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7.18-6DB33F?style=flat&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Angular](https://img.shields.io/badge/Angular-17.1-DD0031?style=flat&logo=angular&logoColor=white)](https://angular.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-42.3.3-4169E1?style=flat&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![JWT](https://img.shields.io/badge/JWT-0.11.5-000000?style=flat&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![Java](https://img.shields.io/badge/Java-17-007396?style=flat&logo=java&logoColor=white)](https://www.java.com/)

A comprehensive API request management platform built for Tunisia's National Interoperability Project (PNI) at the **National Center of Informatics (CNI)** . The platform handles API service requests across multiple government entities with role-based access, multi-step validation workflows, and real-time monitoring.

## 📋 Overview

This project was developed as part of our final year engineering project at ISIMG (Higher Institute of Computer Science and Multimedia of Gabes) in collaboration with the National Center of Informatics (CNI). It aims to digitalize and streamline the process of managing API consumer requests within the Tunisian public administration.

## 🏗️ Project Structure

This is a parent repository containing two submodules:

| Submodule | Technology | Version | Description |
|-----------|------------|---------|-------------|
| [**Frontend**](./frontend) | Angular 17.1, TypeScript 5.3, Angular Material 17.2 | ^17.1.0 | User interface for administrators, validators, and API consumers |
| [**Backend**](./backend) | Spring Boot 2.7.18, Spring Security, JWT 0.11.5, Maven | 2.7.18 | REST API with authentication, authorization, and business logic |

## ✨ Features

### Sprint 1 - Authentication & User Management
- ✅ User authentication with JWT tokens (jjwt 0.11.5)
- ✅ Role-based access control (Admin, Validator, Consumer)
- ✅ User account management (CRUD operations)
- ✅ Spring Security integration

### Sprint 2 - API & Structure Management
- ✅ Manage API endpoints (add, edit, delete, view)
- ✅ Manage organizational structures
- ✅ View all registered structures
- ✅ PostgreSQL database with Hibernate 5.6

### Sprint 3 - Consumer Features
- ✅ Browse available APIs
- ✅ Submit API access requests
- ✅ Search and filter APIs
- ✅ Angular Material UI components

### Sprint 4 - Request Validation
- ✅ Multi-level validation workflow
- ✅ Approve/Reject/Revise request actions
- ✅ Automatic service contract generation
- ✅ Real-time request status tracking
- ✅ Email notifications for status updates

## 🎯 Target Users

| Role | Responsibilities |
|------|-----------------|
| **Admin** | Full system control, user management, API/structure management |
| **Validator (Level 1)** | First-level request validation |
| **Validator (Level 2)** | Final approval and contract generation |
| **Data Owner** | API ownership and documentation |
| **Consumer** | Browse APIs, submit access requests, track status |

## 🛠️ Tech Stack

### Backend
| Technology | Version | Purpose |
|------------|---------|---------|
| Java | 17 | Core programming language |
| Spring Boot | 2.7.18 | Framework for REST APIs |
| Spring Security | 2.7.18 | Authentication & Authorization |
| JJWT | 0.11.5 | JWT token handling |
| Hibernate | 5.6.0.Final | ORM framework |
| PostgreSQL | 42.3.3 | Relational database |
| Lombok | 1.18.20 | Boilerplate code reduction |
| Maven | - | Dependency management |

### Frontend
| Technology | Version | Purpose |
|------------|---------|---------|
| Angular | 17.1.0 | Frontend framework |
| TypeScript | 5.3.2 | Type-safe JavaScript |
| Angular Material | 17.2.1 | UI component library |
| Angular CDK | 17.2.1 | Component Dev Kit |
| Bootstrap | 5.3.2 | CSS framework |
| Chart.js | 4.4.2 | Data visualization |
| RxJS | 7.8.0 | Reactive programming |
| ngx-bootstrap | 12.0.0 | Bootstrap components |

### Tools & DevOps
- **Git & GitHub** - Version control with submodules
- **Postman** - API testing
- **Visual Studio Code** - Frontend IDE
- **Spring Tool Suite (STS)** - Backend IDE
- **Apache Maven** - Build tool
- **Karma & Jasmine** - Frontend testing

## 🚀 Getting Started

### Prerequisites

```bash
# Clone with submodules
git clone --recurse-submodules https://github.com/FirasBrr/cni-parent.git
cd cni-parent

# Or if already cloned
git submodule update --init --recursive