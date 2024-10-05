# Microservices Architecture

Our current system operates on a monolithic architecture, but it is logically organized into well-defined modules, which positions us well for a transition to microservices. By extracting these modules, we aim to adopt a microservices architecture for improved scalability, maintainability, and faster deployment cycles. The estimated timeline for this migration is around **2.5 to 3 months**, broken down as follows:

## Phase 1: Microservices Architecture Setup (1 Month)

In the initial phase, we'll focus on setting up the foundational architecture for the microservices, ensuring that the core infrastructure is in place to support the extraction and deployment of services. Key tasks include:

- **API Gateway Implementation**: Design and deploy an API Gateway to handle routing, load balancing, authentication, and other cross-cutting concerns for microservices.
- **Messaging Protocols**: Establish messaging or event-driven communication between services using a robust protocol such as RabbitMQ, Kafka, or gRPC, ensuring reliable and scalable inter-service communication.
- **Containerization & Orchestration**: Research to use Docker for containerization and Kubernetes (or a similar platform) for orchestration to manage scaling, deployment, and high availability of the services.

## Phase 2: Service Extraction & Deployment (1.5 - 2 Months)

Once the architecture is in place, the second phase will involve gradually extracting individual services based on priority. This will be done in the following order:

1. **Authentication Service**
   - **Role**: This service will handle user authentication and Single Sign-On (SSO) across the platform.
   - **Reason for Priority**: A reliable and secure authentication system is critical as it provides access control for all other services.

2. **Catalog Service**
   - **Role**: Responsible for creating and managing the restaurant catalog, including restaurant details, menus, and availability.
   - **Reason for Priority**: Core to the user experience and platform functionality, as users rely on it to view restaurant options.

3. **Offer Service**
   - **Role**: Manages offers, promotions, and discount codes. This service will allow creation, updates, and redemption of offers.
   - **Reason for Priority**: Drives user engagement and loyalty through offers, impacting overall customer experience.

4. **Cart Service**
   - **Role**: Manages the user’s cart, enabling users to select items from restaurants and store them until checkout.
   - **Reason for Priority**: Essential for the user journey from selecting items to initiating payment.

5. **Payment Service**
   - **Role**: Handles payment processing, including capturing, authorizing, and refunding payments.
   - **Reason for Priority**: Secure and reliable payment processing is crucial to ensure smooth transactions and user trust.

6. **Order Management Service**
   - **Role**: Manages the lifecycle of an order from creation to status updates (e.g., confirmed, prepared, delivered).
   - **Reason for Priority**: Central to the user experience, order management must work seamlessly for a smooth operational flow.

7. **Logistics Service**
   - **Role**: Manages the auction model for delivery drivers, tracks logistics status updates, and coordinates with third-party delivery services.
   - **Reason for Priority**: Efficient delivery tracking and driver assignment are essential for customer satisfaction and operational efficiency.

8. **Payout & Invoice Service**
   - **Role**: Manages payouts to restaurants, including handling invoices and transfers.
   - **Reason for Priority**: Ensures accurate and timely payments to restaurant partners, critical for business relationships.

### Additional Considerations

- **Data Consistency & Transactions**: Implement strategies like the Saga pattern or distributed transactions to ensure consistency across services.
- **Monitoring & Observability**: Set up monitoring (e.g., Prometheus, Grafana) and logging (e.g., ELK Stack) early to track service health and performance.
- **Security**: Implement cross-service security protocols (e.g., OAuth2, JWT) to ensure secure communication between services.
- **CI/CD Pipelines**: Establish automated CI/CD pipelines for testing and deploying services individually, ensuring smooth and error-free rollouts.

By breaking the migration into these structured phases, we ensure a smooth transition with minimal disruption to the existing platform while optimizing for future scalability.

---

# Load Testing Report

## Initial Server Configurations

| Service         | Count | RAM   | CPU Cores |
|------------------|-------|-------|-----------|
| RDS              | 1     | 16 GB | 4 cores   |
| EC2              | 3     | 8 GB  | 4 cores   |
| Elasticsearch    | 1     | 8 GB  | 4 cores   |
| Redis            | 1     | 16 GB | 2 cores   |
| Load Balancer    | 1     | N/A   | N/A       |

## Approach

We conducted load testing using JMeter on the following APIs:

- **Listings API**: Returns recommended restaurants based on coordinates and order type.
- **Search API**: Lists merchants based on search queries and checks serviceability.
- **Merchant Info API**: Provides restaurant details such as cuisines, costs, and promotions.
- **Catalog API**: Returns restaurant menus and available offers.
- **Merchant Serviceability API**: Verifies if a rider can deliver from a specific restaurant.
- **Cart API**: Creates or updates a cart with user-provided item details.
- **Cart Info API**: Provides a complete breakdown of cart charges, taxes, and subtotals.
- **Generate Payments API**: Generates the payment gateway order for processing payments.

### Baseline Load

For **50,000 orders per month**, the following number of requests per minute were observed:

| API                   | Requests / Minute |
|-----------------------|-------------------|
| Listings API          | 600               |
| Search API            | 600               |
| Merchant Info API     | 150               |
| Serviceability API     | 150               |
| Menu API              | 150               |
| Generate Payments      | 60                |
| Cart Add API          | 180               |
| Cart Info API         | 180               |

## Load Testing Results

### 1M Orders

| Component  | Max CPU (%) | Max Memory (%) | Requests Sent/Min | Requests Processed/Min | Errors |
|------------|-------------|----------------|--------------------|-------------------------|--------|
| RDS        | 10%         | N/A            | 41K                | 7.26K                   | None   |
| EC2        | 30%         | 54%            | N/A                | N/A                     | None   |
| Elasticsearch| 40%      | 25%            | N/A                | N/A                     | None   |
| Redis      | 5.27%       | 45%            | N/A                | N/A                     | None   |

**Observation**: The system handled **1M orders efficiently** with low resource utilization and no errors.

### 2M Orders

| Component  | Max CPU (%) | Max Memory (%) | Requests Sent/Min | Requests Processed/Min | Errors |
|------------|-------------|----------------|--------------------|-------------------------|--------|
| RDS        | 18.9%       | N/A            | 83K                | 14.3K                   | None   |
| EC2        | 59%         | 58%            | N/A                | N/A                     | None   |
| Elasticsearch| 82%      | 28%            | N/A                | N/A                     | None   |
| Redis      | 14.6%       | 50%            | N/A                | N/A                     | None   |

### 4M Orders

| Component  | Max CPU (%) | Max Memory (%) | Requests Sent/Min | Errors                        |
|------------|-------------|----------------|--------------------|-------------------------------|
| RDS        | 34.26%      | N/A            | 165K               | 20% (Bad Gateway)             |
| EC2        | 81%         | 60%            | N/A                | Unable to connect to DB       |
| Elasticsearch| 99%      | 30%            | N/A                | None                          |
| Redis      | 13.8%       | 50%            | N/A                | None                          |

**Observation**: At **4M orders**, the system hit critical resource utilization leading to **Bad Gateway errors** and **database connection failures**.

### Summary

- **1M Orders**: The system was stable, with no errors.
- **2M Orders**: No errors were observed, but Elasticsearch's CPU usage approached critical levels.
- **4M Orders**: System failure occurred due to high CPU and memory utilization, particularly in Elasticsearch and RDS, requiring further scaling or optimization.

---

# Limitations with MySQL and Current Database Operations

## Current DB Operations Across MySQL, Redis, and Elasticsearch

We utilize MySQL, Redis, and Elasticsearch to manage different aspects of our data storage and operations. Here’s a breakdown:

### MySQL

- Entities like Merchants and Offers are stored in MySQL. Updates to relevant attributes trigger background jobs that update the Elasticsearch index, ensuring up-to-date search functionality.
- Categories, Items, Add-ons, and Variations are stored in a normalized structure in MySQL. For API responses, we transform this data into the required format, which is then cached in Redis for fast access. The cache is refreshed daily or whenever a menu synchronization is requested via the POS system.

### Read Operations

- We query the Read Replica of MySQL to distribute the load for read-heavy operations, while Elasticsearch handles search queries and Redis caches frequently requested data.

### Load Distribution

- Though we experience varying traffic levels (100 - 1,000 requests per second), the current architecture can effectively manage this load across all three data stores.
  
## Limitations

### 1. Scalability Concerns

- **MySQL Limitations**: 
  - Our MySQL instance faces performance issues under high read/write loads, especially with complex joins and transactions.
  - Limited horizontal scalability due to master-slave replication setup. Adding read replicas does not alleviate write pressure on the master instance.

### 2. Cache Invalidation Complexity

- **Redis**:
  - Managing cache invalidation is challenging; changes to the MySQL data may not reflect immediately in Redis, leading to stale data being served.
  - Implementing TTL (Time To Live) for cache entries can lead to unnecessary cache misses.

### 3. Elasticsearch Load Management

- **Elasticsearch**:
  - As traffic increases, Elasticsearch experiences higher CPU usage, particularly during heavy search operations, leading to performance degradation.
  - Querying large datasets can result in slower response times.

### 4. Data Consistency

- As we rely on asynchronous processes to update Elasticsearch and Redis, ensuring data consistency across all three systems can be problematic.
- Potential for race conditions where stale data may be presented to the user before synchronization occurs.

## Recommendations

- **Read Scaling**: Implement partitioning strategies in MySQL to better handle read/write loads and consider sharding as the traffic increases.
- **Optimized Caching**: Explore a more robust caching strategy with cache invalidation mechanisms and possibly implement a change data capture (CDC) system to keep Redis synchronized with MySQL.
- **Dedicated Search Cluster**: Establish a dedicated cluster for Elasticsearch to isolate search operations from other system loads and improve performance.
- **In-memory Database**: Evaluate the potential of integrating an in-memory database for fast data retrieval, especially for high-frequency read operations.

---

# Suggestions for Database Migration

## Migration Considerations

As we transition from a monolithic to a microservices architecture, we must carefully consider how to migrate our existing database and establish a structure conducive to independent microservices. Here are the key considerations:

### 1. Database Partitioning

- **Service-Oriented Database Design**: Each microservice should have its own dedicated database schema. For example, a **Merchant Service** could have its own schema with tables for merchants, offers, and related data.
- **Data Ownership**: Ensure that services own their data to maintain clear boundaries and prevent tightly coupled services.

### 2. Data Migration Strategy

- **Phased Migration**: Transition data in phases, starting with the most critical services, such as Authentication and Catalog. This will minimize risk and allow for testing and adjustments along the way.
- **Data Duplication**: Initially, consider allowing some data duplication to reduce dependencies between services, which can later be optimized.

### 3. API-First Approach

- **Define Clear APIs**: Every microservice should expose a clear API for its data access, adhering to RESTful or GraphQL standards. This will facilitate service communication and integration during the migration process.

### 4. Monitoring and Observability

- **Implement Monitoring Tools**: Ensure robust monitoring for data integrity, performance, and service health during and after the migration.
- **Logging and Tracing**: Set up centralized logging and distributed tracing to track requests across services and databases.

### 5. Testing

- **Thorough Testing**: Before fully migrating, conduct thorough testing in a staging environment to identify any issues related to data consistency, performance, or inter-service communication.

### Conclusion

By addressing these migration considerations and leveraging the lessons learned from our load testing and current limitations, we can establish a resilient microservices architecture with a well-structured database that supports scalability and maintainability.
