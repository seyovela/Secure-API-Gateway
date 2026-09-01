# Secure API Gateway

A production-oriented API Gateway designed for microservice-based applications, providing centralized security, rate limiting, request logging, and response-time monitoring.

## 🚀 Overview

The Secure API Gateway acts as a single entry point between clients and downstream microservices.

It provides centralized request processing and security through a set of reusable filters:

- JWT-based authentication
- IP-based rate limiting
- HTTP request logging
- Response-time monitoring
- Standardized JSON error responses
- Centralized API security

## 🏗️ Architecture

```text
                        Client
                          │
                          │ HTTP Request
                          ▼
                ┌─────────────────────┐
                │    API Gateway      │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │    LoggingFilter    │
                │  Method + URL Log   │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │  RateLimitFilter    │
                │   IP-based Limit    │
                └──────────┬──────────┘
                           │
                    Limit exceeded?
                       │       │
                      Yes      No
                       │       │
                       ▼       ▼
                   HTTP 429   │
                               ▼
                    ┌─────────────────────┐
                    │ JwtAuthentication   │
                    │       Filter        │
                    └──────────┬──────────┘
                               │
                         Token valid?
                           │       │
                          No      Yes
                           │       │
                           ▼       ▼
                       HTTP 401   │
                                  ▼
                    ┌─────────────────────┐
                    │ ResponseTimeFilter  │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ Downstream Services │
                    └─────────────────────┘
