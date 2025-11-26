# Designing a Performance Test


## 1. Define Goals and Scope
* Performance Objectives
  * Response Time
  * Throughput (TPS/RPS)
  * Resource Utilization
* Identify Critical Scenarios
  * Select the most frequently used or resource-intensive user journeys and API endpoints to test
  * Web App
    * User Login, product search, checkout process, dashboard loading
  * API
    * GET requests for high-volume data
    * POST requests for creating resources, authentication endpoints
* Define Load Model
  * Determine the expected user load, including peak load, average load, and the ramp-up rate !!

## 2. Performance Test Types
* Load Test
* Stress Test
* Soak (Endurance) Test
* Spike Test

## 3. Tooling and Environment Setup
* Tool Selection
* Environment
  * production-like environment (hardware, network, configuration, and data volume) for accurate results
* Monitoring Tools: Set up monitoring on all tiers
  * Application/Web Server: Response times, thread counts
  * Database Server: Query execution times, connection pools, CPU/I/O
  * OS Level: CPU utilization, memory usage, network I/O

## 4. Test Script Design (The Core Work)
* Web app
* API

## 5. Execute and Analyze Results
* Execute the Test
* Analyze Key Metrics
  * Response Time
  * Errors/Failures
  * Server Health
* Identify Bottlenecks
  * use monitoring data to trace the slowdown to the specific component (database query, slow code block, memory leak, network configuration, etc.)
* Reporting
