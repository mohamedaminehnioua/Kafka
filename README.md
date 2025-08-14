# 🚀 Kafka Streams Demo Projects

A collection of **real-time stream processing** applications built with **Apache Kafka**, **Kafka Streams**, **Spring Boot**, and **Docker**. These projects demonstrate common streaming patterns and real-world use cases for processing continuous data streams.

## 📋 Table of Contents

- [Overview](#overview)
- [Projects](#projects)
  - [Click Counter App](#click-counter-app)
  - [Weather Stream App](#weather-stream-app)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Architecture](#architecture)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Contributing](#contributing)

## 🔍 Overview

This repository contains two microservices that showcase different aspects of stream processing:

- **Real-time event counting and aggregation**
- **Data transformation and filtering**
- **REST API integration with stream data**
- **Multi-topic data flow patterns**

Each project is self-contained with its own Spring Boot application, configuration, and documentation.

## 📂 Projects

### 🖱️ Click Counter App

**Path**: [`./click-counter-app`](./click-counter-app)

A complete **event-driven click tracking system** that demonstrates:

- **Event Production**: Web interface generates click events with random user IDs
- **Stream Processing**: Real-time aggregation of clicks by user using Kafka Streams
- **Data Consumption**: REST API exposing click analytics
- **Topics**: `clicks` → `click-counts`

**Key Features**:
- Simple HTML interface for generating click events
- Real-time user click counting and aggregation
- REST endpoints for querying click statistics
- Windowed and stateful stream processing

**API Endpoints**:
- `GET /clicks/count/all` - Get click counts for all users
- `GET /clicks/count/{userId}` - Get click count for specific user

### 🌤️ Weather Stream App

**Path**: [`./weatherStreamApp`](./weatherStreamApp)

A **weather data processing pipeline** that showcases:

- **Data Ingestion**: Consumes weather metrics from Kafka topics
- **Stream Transformations**: Filters, conversions, and aggregations
- **Data Enrichment**: Temperature unit conversions (Celsius to Fahrenheit)
- **Windowed Processing**: Station-based average calculations

**Key Features**:
- Real-time weather data filtering (temperature > 30°C)
- Temperature unit conversion
- Station-based aggregations (average temperature and humidity)
- Continuous stream processing with time-based windows

## 📋 Prerequisites

Before running the applications, ensure you have:

- **Java 17+** - Required for Spring Boot applications
- **Maven 3.6+** - For building and running the projects
- **Docker & Docker Compose** - For Kafka infrastructure
- **Git** - For cloning the repository

### System Requirements

- **RAM**: Minimum 4GB (8GB recommended)
- **Disk**: At least 2GB free space
- **OS**: Windows, macOS, or Linux

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Kafka-main
```

### 2. Start Kafka Infrastructure

```bash
docker-compose up -d
```

This will start:
- **Kafka Broker** (port 9092)
- **Zookeeper** (port 2181)
- **Kafka UI** (if configured)

### 3. Verify Kafka is Running

```bash
docker-compose ps
```

### 4. Run Individual Applications

#### Click Counter App
```bash
cd click-counter-app
mvn spring-boot:run
```

#### Weather Stream App
```bash
cd weatherStreamApp
mvn spring-boot:run
```

### 5. Access Applications

- **Click Counter**: http://localhost:8080
- **Weather Stream**: Check console logs for processing output

## 🏗️ Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Web Interface │───▶│  Kafka Topics   │───▶│ Stream Processor│
│                 │    │                 │    │                 │
│ - Click events  │    │ - clicks        │    │ - Aggregations  │
│ - Weather data  │    │ - weather-data  │    │ - Filtering     │
└─────────────────┘    │ - click-counts  │    │ - Transformations│
                       │ - station-avgs  │    └─────────────────┘
                       └─────────────────┘            │
                                │                     │
                                ▼                     ▼
                       ┌─────────────────┐    ┌─────────────────┐
                       │   Consumers     │    │   REST APIs     │
                       │                 │    │                 │
                       │ - Log output    │    │ - /clicks/count │
                       │ - Monitoring    │    │ - Analytics     │
                       └─────────────────┘    └─────────────────┘
```

## 🛠️ Technologies Used

| Technology | Version | Purpose |
|------------|---------|---------|
| **Java** | 17+ | Primary programming language |
| **Spring Boot** | Latest | Application framework |
| **Kafka Streams** | Latest | Stream processing |
| **Apache Kafka** | Latest | Message broker |
| **Maven** | 3.6+ | Build tool |
| **Docker** | Latest | Containerization |
| **Thymeleaf** | Latest | Web templates |

## 📁 Project Structure

```
Kafka-main/
├── 📄 README.md                    # This file
├── 📄 docker-compose.yaml          # Kafka infrastructure
├── 📁 click-counter-app/           # Click tracking application
│   ├── 📄 pom.xml                  # Maven dependencies
│   ├── � README.md                # App-specific documentation
│   ├── 📁 src/main/java/           # Java source code
│   ├── 📁 src/main/resources/      # Configuration files
│   └── 📁 imgs/                    # Screenshots
└── 📁 weatherStreamApp/            # Weather processing application
    ├── 📄 pom.xml                  # Maven dependencies
    ├── 📄 README.md                # App-specific documentation
    ├── 📁 src/main/java/           # Java source code
    └── 📁 imgs/                    # Screenshots
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

⭐ **Star this repo** if you find it helpful!
