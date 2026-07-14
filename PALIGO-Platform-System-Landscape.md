# PALIGO Platform System Landscape

## Purpose of this Document

This document describes the overall system architecture of the PALIGO platform and the most important technical and operational relationships between its services.

Its purpose is to provide new team members, external partners and technical or operational roles (e.g. Product Management, Release Management and Operations) with a general understanding of:

- Platform components
- Responsibilities
- Data flows
- Deployment structure
- Environments
- Technical dependencies

This document intentionally focuses on the current operational architecture and does **not** aim to provide complete technical implementation details.


## Platform Overview

The PALIGO platform consists of multiple independent but interconnected services. Each service has a clearly defined responsibility within the overall platform architecture. Communication between services is primarily API-based. Most services maintain their own databases and are independently deployable.

The platform currently exists in two environments:

- **Stage** (Testing / Staging)
- **Production**

Each environment has its own deployments, configuration and databases. The following sections describe the most important services and their responsibilities.

The following diagram provides a high-level overview of the PALIGO platform and illustrates how its main components interact. It is intended to help new team members quickly understand the platform architecture, the responsibilities of each service, and the primary communication paths between them.

The diagram focuses on the most important systems, data flows and dependencies. It is **not** intended to document every API call, implementation detail or technical workflow.

The following conventions are used throughout the diagram:

- **Green nodes** represent external actors interacting with the platform.
- **Colored boxes** represent platform services or applications.
- **Database icons** represent the primary data storage of each service.
- **Arrows** illustrate the primary communication and data flow between systems.

This overview serves as the starting point for understanding the PALIGO platform before diving into the detailed documentation of each individual service.

<img alt="grafik" src="https://github.com/user-attachments/assets/bc619f28-6f02-4305-a8fd-c725009eb1c3" />




## Storefront / Portal

**Stage URL:** https://mp-stage.paligo.com/

**Production URL:** https://paligo.de/

The Storefront is the primary customer-facing application of the PALIGO platform. Customers interact directly with the platform through the Storefront.

Typical functionality includes:

- Product search
- Product and content display
- Price calculation
- User registration and login
- Shopping cart
- Checkout
- Order placement

The Storefront mainly contains frontend logic and consumes data from other services via APIs.

<img alt="grafik(1)" src="https://github.com/user-attachments/assets/a0dfbd13-4868-4810-874f-b4588764ba7a" />

Most displayed information originates from:

- Directus (product data and content)
- Pricing Service (price calculation)
- Middleware (business logic and integrations)
- Keycloak (authentication)

The Storefront stores only a limited amount of business data itself and mainly acts as the presentation layer of the platform. It represents the primary entry point into the PALIGO ecosystem and depends on multiple backend services.


## Merchant Module

**Stage URL:** https://partner-stage.paligo.com/

**Production URL:** https://partner.paligo.de/

The Merchant Module is the administration portal for suppliers participating in the PALIGO platform.
Suppliers use the Merchant Module to manage:

- Products
- Delivery areas
- Delivery costs
- Availability
- Product assortments
- Master data

The Merchant Module serves as the central interface between suppliers and the platform.

<img alt="grafik(2)" src="https://github.com/user-attachments/assets/19978afb-44a6-4dbf-8d46-6cb3d0daaf75" />

Its data is consumed by several other services including:

- Pricing
- Storefront
- Middleware
- Odoo

The Merchant Module maintains its own database and plays an important role in supplier management and operational platform administration.

## Pricing Service
**Stage URL:** https://price-stage.paligo.com/demo

**Production URL:** Not defined

The Pricing Service is responsible for calculating product prices displayed within the Storefront.

<img alt="grafik(3)" src="https://github.com/user-attachments/assets/0fc23944-0766-41f3-8b12-abfa3a90984b" />

The current pricing calculation consists of:

- Merchant product price
- Merchant delivery costs (fixed or ZIP-code based)
- PALIGO category-based markup

The Pricing Service performs all pricing calculations centrally and provides calculated prices to other services such as the Merchant Module and Storefront.


## Middleware

**Stage URL:** Not defined

**Production URL:** Not defined

The Middleware represents the central integration and processing layer of the PALIGO platform.

Its responsibilities include:

- Processing API requests
- Routing and transforming data
- Integrating platform services
- Executing business logic
- Coordinating communication between frontend and backend systems

The Middleware connects several core platform components including:

- Storefront
- Odoo
- Directus
- Pricing
- Merchant Module

Many business-critical processes depend directly or indirectly on the Middleware. It maintains its own configuration and persistence layer and represents one of the central dependencies within the platform architecture.


## Odoo
**Stage URL:** https://erp-stage.paligo.com/

**Production URL:** https://erp.paligo.com/

Odoo is the central ERP system of the PALIGO platform.

<img alt="grafik(4)" src="https://github.com/user-attachments/assets/66a3d088-873e-48d2-8c33-e00163c4dfe0" />

It manages operational business processes including:

- Orders
- Purchase orders
- Customer information
- Business workflows
- Operational master data
- Parts of inventory and stock management

Odoo is one of the primary business data sources within the platform.

It communicates with several services, especially:

- Middleware
- Merchant Module
- Pricing
- Storefront

Odoo maintains its own database and processes business-critical operational information.


## Directus
**Stage URL:** https://directus-stage.paligo.com/

**Production URL:** https://content.paligo.com/

Directus serves as the Headless CMS of the PALIGO platform. It provides structured content and product-related information to other services.

<img alt="grafik(5)" src="https://github.com/user-attachments/assets/9350f108-8f0a-4f2b-bf50-296e21a8f9bd" />

Directus manages, among other things:

- Product data
- Categories
- Content
- Structured master data
- Configuration

The stored information is consumed by:

- Storefront
- Middleware
- Odoo
- Merchant Module

Directus maintains its own database and represents one of the primary content sources within the platform. Changes to Directus data or data models may affect dependent services, especially product presentation, category management and business processes.


## Keycloak
**Stage URL:** https://id-admin-stage.paligo.com/

**Production URL:** https://id.paligo.com/

Keycloak is the central identity and access management system of the PALIGO platform.

<img alt="grafik(6)" src="https://github.com/user-attachments/assets/6ceee488-d58e-447d-abec-c8d3b4e9231a" />

In simple terms, Keycloak answers two questions:

- Who is the user?
- What is the user allowed to do?

Instead of every application implementing its own authentication, all user authentication is handled centrally through Keycloak.

Its responsibilities include:

- Authentication
- User management
- Roles and permissions
- Access control
- Token generation
- Single Sign-On for multiple platform services

A simplified authentication flow looks like this:

1. The user opens the Storefront or Merchant Module.
2. The user signs in.
3. Keycloak validates the credentials.
4. Upon successful authentication, Keycloak issues an access token.
5. Other services use this token to identify the user and determine the user's permissions.

This centralized approach avoids duplicated authentication logic across the platform. Keycloak is therefore considered a critical platform component. If Keycloak becomes unavailable, users may no longer be able to authenticate or access protected functionality.

## Critical Dependencies
### Storefront 
depends on:
- Pricing (price calculation)
- Directus (products and content)
- Keycloak (authentication)
- Middleware (system integrations)

### Merchant Module 
depends on:
- Keycloak (authentication)
- Middleware
- Odoo (business processes)

### Pricing 
depends on:
- Merchant product data
- Delivery costs
- Product and category information

### Middleware

The Middleware connects multiple services and represents one of the most critical components of the platform.

Failures typically result in widespread system outages.

### Odoo

Business-critical for:

- Orders
- Operational workflows
- Business data

### Directus

Provides:

- Product information
- Categories
- Content

### Keycloak

Responsible for:

- Authentication
- User management
- Authorization