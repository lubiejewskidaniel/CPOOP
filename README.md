<p align="center"><img src="cpoop-banner.png" alt="CPOOP — Community Pharmacies Online Ordering Platform" width="100%"></p>

<h1 align="center">Community Pharmacies Online Ordering Platform</h1>
<p align="center"><strong>Full-Stack Engineering · Transactional Systems · Geospatial Discovery</strong></p>
<p align="center">An academic web application exploring location-based pharmacy discovery, inventory-aware shopping and reliable order creation through a Firestore transaction.</p>
<p align="center"><a href="#system-architecture">Architecture</a> &nbsp;·&nbsp; <a href="#transactional-checkout">Checkout</a> &nbsp;·&nbsp; <a href="#role-based-experience">User roles</a> &nbsp;·&nbsp; <a href="#local-development">Local development</a></p>

| Engineering focus | Application model | Technology |
| :--- | :--- | :--- |
| Stock consistency and atomic order creation | Three role-based user areas | Next.js · Firebase · Leaflet |

> Academic prototype for demonstrating software engineering concepts. It is not a live dispensing service, a clinical decision tool or a production-ready pharmacy platform.

## Engineering problem

A location-based ordering application must do more than display a product catalogue. A user needs to discover available products and nearby pharmacies, while the system must handle changing stock quantities between browsing and checkout.

CPOOP separates the shopping experience from the transactional operation that creates an order. The interface provides stock-aware quantity controls, while the checkout implementation re-reads the relevant product documents and applies order and stock writes in a single Firestore transaction.

## Core capabilities

| Capability | Implementation |
| :--- | :--- |
| Product discovery | Search by product name, category and town |
| Pharmacy discovery | Interactive map view using Leaflet |
| Shopping basket | Quantity management, stock-aware UI and calculated totals |
| Transactional checkout | Client-side Firestore transaction for stock validation, stock updates and order creation |
| Role-based experience | Regular User, Pharmacy Admin and Super Admin areas |
| Modern React | Next.js App Router, Client Components and a featured-products example demonstrating Server Components and Server Actions |

## System architecture

```mermaid
flowchart TD
    U[User] --> N[Next.js App Router]
    N --> C[Products and pharmacy discovery]
    C --> M[Leaflet map]
    N --> B[Basket and checkout]
    N --> R[Role-based application areas]
    N --> P[React providers and context]
    P --> A[Firebase Authentication]
    C --> F[(Cloud Firestore)]
    B --> T[Firestore transaction]
    T --> F
    R --> F
```

*Conceptual application architecture. Firebase supplies identity and data services; role-specific UI is not by itself a security boundary.*

## Transactional checkout

The central engineering feature is implemented in [CartClient.jsx](components/cart/CartClient.jsx). Rather than relying on the stock quantity shown when an item was added to the basket, checkout reads the current product documents within a Firestore transaction.

```mermaid
flowchart TD
    A[Authenticated checkout request] --> B[Start Firestore transaction]
    B --> C[Read each product document]
    C --> D{All requested quantities available?}
    D -->|No| E[Abort transaction and report error]
    D -->|Yes| F[Update product quantities]
    F --> G[Create order document]
    G --> H[Commit all writes atomically]
```

The intended design avoids partial order creation when a stock check fails, provided the relevant data writes are correctly authorised and constrained. This is an important distinction between client-side feedback and persisted data consistency. It does not establish independently verified concurrency or security guarantees.

## Role-based experience

| Role | Application area |
| :--- | :--- |
| Regular User | Discover pharmacies and products, manage a basket and view orders |
| Pharmacy Admin | Pharmacy-specific administrative functionality |
| Super Admin | Platform-level administrative area |

The repository implements role-specific views. Production authorisation and pharmacy-level data isolation must be enforced and verified independently of the client interface.

## Technology stack

| Layer | Technologies |
| :--- | :--- |
| Application | Next.js 16 (App Router), React 19, JavaScript |
| Interface | CSS Modules |
| State | React context and client-side state |
| Identity | Firebase Authentication |
| Persistence | Cloud Firestore |
| Geospatial interface | Leaflet |
| Quality tooling | ESLint |

## Repository structure

| Path | Responsibility |
| :--- | :--- |
| [app/](app/) | App Router pages, featured-product example and route structure |
| [components/](components/) | Feature-oriented UI and application behaviour |
| [components/cart/](components/cart/) | Basket, quantity management and checkout transaction |
| [components/map/](components/map/) | Map presentation |
| [components/admin/](components/admin/) | Pharmacy administration interface |
| [components/superAdmin/](components/superAdmin/) | Super admin interface |
| [context/](context/) | Shared client-side state |
| [lib/firebase.js](lib/firebase.js) | Firebase client initialisation |

## Local development

Use a Node.js version supported by the installed Next.js release and npm.

```bash
git clone https://github.com/lubiejewskidaniel/CPOOP.git
cd CPOOP
npm ci
```

Create a separate Firebase project for development, configure Authentication and Firestore, and provide your own client configuration in a local `.env.local` file:

```env
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=
```

The original submission did not include the environment file in the GitHub repository. Development requires suitable test data and access rules in the separate Firebase project. Do not connect to a live pharmacy or customer database.

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Existing quality and build commands:

```bash
npm run lint
npm run build
```

## Demonstration access

Contact the repository owner for authorised demonstration access, or configure your own isolated test environment with synthetic pharmacy, product, inventory and order records. Do not use real patient or customer information.

## Validation and boundaries

The repository includes the transactional checkout implementation and ESLint configuration. The following are proposed verification scenarios, not claimed test results:

- Confirm that insufficient stock aborts checkout without an order or partial stock update.
- Test concurrent checkout attempts against limited stock using isolated synthetic records.
- Verify that quantity, price and ownership manipulation is rejected at an appropriate trusted boundary.
- Verify access restrictions for each role and pharmacy, including direct database requests.
- Test order visibility and recovery following interrupted or repeated checkout attempts.

Before any production use, independently validate Firestore access rules, trusted price and quantity validation, role authorisation, data protection and operational requirements. This academic prototype has not been established as clinically or commercially production-ready. No automated test results, payment processing capabilities or compliance certification are claimed here.

---

<p align="center"><strong>Daniel Lubiejewski</strong><br>Software Engineer · First-Class BSc (Hons) Computing · MSc Software Engineering Student</p>
<p align="center"><a href="https://github.com/lubiejewskidaniel">GitHub</a> &nbsp;·&nbsp; <a href="https://www.daniellubiejewski.com">Portfolio</a></p>
