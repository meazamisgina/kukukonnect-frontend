# KukuKonnect Frontend

KukuKonnect is a real-time web application for monitoring and managing environmental conditions in poultry coops.

The application provides farmer and agrovet interfaces for viewing sensor data, monitoring historical conditions, managing environmental thresholds, and interacting with connected IoT devices.

## Key Features

* **Real-Time Sensor Monitoring** - Displays live temperature and humidity data received from connected IoT devices.
* **Environmental History** - Provides historical sensor data and visualizations for monitoring coop conditions over time.
* **Threshold Management** - Allows configured temperature and humidity thresholds to be viewed and updated.
* **IoT Integration** - Connects to MQTT sensor streams to receive real-time environmental data.
* **Farmer & Agrovet Workflows** - Provides separate application layouts and navigation for farmers and agrovets.
* **User Management** - Supports viewing, updating, and deleting user accounts according to application permissions.
* **Authentication** - Includes signup, login, OTP verification, password setup, password reset, and account management flows.
* **Progressive Web App** - Configured as a PWA for an app-like experience across supported devices.
* **Responsive Dashboard** - Provides dashboard views with environmental information and data visualizations.
* **API Integration** - Uses application API routes to communicate with backend services.
* **Automated Testing** - Includes Jest and React Testing Library tests for components, hooks, API utilities, authentication flows, and MQTT-related functionality.

## System Architecture

The frontend forms the application and monitoring layer of the KukuKonnect system.

The application communicates with backend services for application data and uses MQTT for real-time sensor communication.

```text
                    ┌──────────────────────┐
                    │   KukuKonnect UI     │
                    │      Next.js         │
                    │   React + TypeScript  │
                    └──────────┬───────────┘
                               │
                ┌──────────────┴──────────────┐
                │                             │
          Application Data              Live Sensor Data
                │                             │
                ▼                             ▼
        Backend API Routes              MQTT / HiveMQ
                │                             │
                ▼                             ▼
        Django REST API                ESP32 Sensors
                │                             │
                ▼                             ▼
           PostgreSQL                 Temperature /
                                     Humidity Readings
```

The application uses two primary data flows:

* **Application data** is retrieved and managed through API routes and backend services.
* **Live sensor data** is received through MQTT subscriptions and displayed in the monitoring interface.

## Real-Time IoT Integration

The application includes an MQTT client for receiving sensor data from connected ESP32 devices.

The MQTT integration:

1. Connects the application to the configured MQTT broker.
2. Subscribes to the sensor data topic.
3. Receives incoming sensor messages.
4. Parses temperature and humidity readings.
5. Updates the application's sensor state.
6. Makes current environmental conditions available to the dashboard.

MQTT connection handling also includes error handling and cleanup when the relevant application component is unmounted.

## Application Areas

### Dashboard

The dashboard provides current environmental information from connected sensors and visualizes sensor readings for monitoring coop conditions.

### History

The history section provides access to previously recorded environmental readings and presents the data through charts and lists.

### Threshold Management

The application provides interfaces for retrieving and updating temperature and humidity thresholds associated with devices.

### User Management

Authorized users can manage application users through the user management interface, including viewing and deleting users.

### Account Management

Users can manage their profile information, change passwords, and delete their accounts.

### Authentication

The application includes:

* User registration
* Login
* OTP verification
* Password setup
* Forgot password
* Password reset
* Authenticated account operations

## Technology Stack

### Frontend

* Next.js 15
* React 19
* TypeScript
* Tailwind CSS
* Recharts
* Framer Motion
* Lucide React

### IoT & Real-Time Communication

* MQTT
* HiveMQ
* ESP32 sensor integration

### Progressive Web App

* `next-pwa`
* Service Worker
* Web App Manifest

### Testing

* Jest
* React Testing Library
* Testing Library Jest DOM
* User Event

### Development & Deployment

* Node.js
* npm
* Git
* GitHub Actions
* Vercel

## API Integration

The frontend contains application API routes for communicating with backend services, including:

* Authentication
* User registration
* User management
* Sensor data
* Historical sensor data
* Environmental thresholds
* Password management
* OTP verification

These routes provide the application layer between the frontend interface and backend services.

## Testing

The project includes automated tests using Jest and React Testing Library.

Tests cover application components, hooks, API utilities, authentication flows, account operations, sensor data handling, and MQTT-related functionality.

The repository also includes a GitHub Actions workflow that runs dependency installation, tests, and a production build before deployment.

## Getting Started

### Prerequisites

* Node.js 18+
* npm
* Git

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/meazamisgina/kukukonnect-frontend.git
cd kukukonnect-frontend
```

2. **Navigate to the application**

```bash
cd kukukonnect
```

3. **Install dependencies**

```bash
npm install
```

4. **Configure environment variables**

Create a `.env.local` file containing the environment variables required by the application and its backend services.

5. **Run the development server**

```bash
npm run dev
```

The application will be available locally at:

```text
http://localhost:3000
```

## Available Scripts

```bash
npm run dev
```

Starts the Next.js development server.

```bash
npm run build
```

Creates a production build.

```bash
npm start
```

Starts the production server.

```bash
npm test
```

Runs the Jest test suite.

```bash
npm run lint
```

Runs the project's linting configuration.

## Project Structure

```text
kukukonnect-frontend/
└── kukukonnect/
    ├── public/
    │   ├── manifest.json
    │   ├── sw.js
    │   └── workbox-*.js
    │
    └── src/
        ├── app/
        │   ├── account/
        │   ├── api/
        │   ├── dashboard/
        │   ├── history/
        │   ├── hivemq/
        │   ├── hooks/
        │   ├── login/
        │   ├── reset-password/
        │   ├── set-password/
        │   ├── shared-components/
        │   ├── signup/
        │   ├── users/
        │   ├── utils/
        │   ├── verify-otp/
        │   └── welcome/
        │
        └── lib/
            └── utils.ts
```

## CI/CD

The repository includes a GitHub Actions workflow that runs on pushes and pull requests targeting the `main` and `dev` branches.

The workflow:

1. Installs Node.js dependencies.
2. Runs the test suite.
3. Builds the Next.js application.
4. Deploys the application to Vercel from the `main` branch.

## Related Project

KukuKonnect consists of a frontend application, backend services, and connected IoT hardware working together as one system.

The frontend repository contains the web/PWA application and real-time monitoring interface, while the [backend repository](https://github.com/meazamisgina/kukukonnect-backend) contains the Django API and data layer.
