---
title: "Load Balancer Basics"
date: 2025-12-07T10:00:00-08:00
draft: false
tags: ["system-design", "scalability", "load-balancing"]
categories: ["System Design"]
description: "Understanding the fundamentals of load balancing in distributed systems"
---

## What is a Load Balancer?

A load balancer is a critical component in distributed systems that distributes incoming network traffic across multiple servers. This ensures no single server bears too much load, improving both performance and reliability.

## Why Do We Need Load Balancers?

1. **Scalability**: Distribute traffic across multiple servers to handle more requests
2. **High Availability**: If one server fails, traffic is routed to healthy servers
3. **Performance**: Reduce response time by routing requests to the least busy server
4. **Maintenance**: Take servers offline for updates without downtime

## Load Balancing Algorithms

### Round Robin
The simplest algorithm - distributes requests sequentially across servers.

```
Request 1 → Server A
Request 2 → Server B
Request 3 → Server C
Request 4 → Server A (cycle repeats)
```

**Pros**: Simple, fair distribution
**Cons**: Doesn't account for server capacity or current load

### Least Connections
Routes traffic to the server with the fewest active connections.

**Pros**: Better for long-lived connections
**Cons**: Requires tracking connection state

### IP Hash
Uses the client's IP address to determine which server receives the request.

**Pros**: Session persistence without sticky sessions
**Cons**: Uneven distribution if IP addresses aren't well distributed

## Common Placement

```
Internet
    ↓
Load Balancer (Layer 7 - HTTP)
    ↓
Application Servers
    ↓
Load Balancer (Layer 4 - TCP)
    ↓
Database Servers (Read Replicas)
```

## Layer 4 vs Layer 7 Load Balancing

**Layer 4 (Transport Layer)**
- Works with TCP/UDP
- Faster, simpler
- No content inspection
- Example: AWS Network Load Balancer

**Layer 7 (Application Layer)**
- Works with HTTP/HTTPS
- Can route based on URL, headers, cookies
- Slower but more flexible
- Example: AWS Application Load Balancer, Nginx

## Key Considerations

- **Health Checks**: Load balancers need to monitor server health
- **Session Persistence**: Some applications need sticky sessions
- **SSL Termination**: Load balancers can handle SSL/TLS encryption
- **Geographic Distribution**: Use DNS-based load balancing for global traffic

## Real-World Examples

- **Netflix**: Uses multiple layers of load balancing (DNS → AWS ELB → Zuul)
- **Google**: Uses Maglev for software-based load balancing
- **CloudFlare**: Provides global load balancing via their CDN

## Resources

- [AWS Elastic Load Balancing](https://aws.amazon.com/elasticloadbalancing/)
- [Nginx Load Balancing](https://nginx.org/en/docs/http/load_balancing.html)
- [HAProxy Documentation](http://www.haproxy.org/)
