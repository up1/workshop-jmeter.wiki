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