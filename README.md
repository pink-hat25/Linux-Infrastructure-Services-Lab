# Linux Infrastructure Services Lab

A hands-on Linux System Administration project that simulates the deployment of core infrastructure services in a local laboratory environment.

The project follows a common Linux administration workflow by configuring remote access, DNS, and web services.

## Objectives

- Configure OpenSSH Server for remote administration.
- Deploy and configure Bind9 as an authoritative DNS server.
- Deploy and configure Nginx as a web server.
- Understand the relationship between SSH, DNS, and web services in a Linux environment.

## Services

- OpenSSH Server
- Bind9 DNS Server
- Nginx Web Server

## Workflow

```
Administrator
      │
      ▼
 OpenSSH Server
      │
      ▼
 Bind9 DNS Server
      │
      ▼
 Nginx Web Server
      │
      ▼
 Browser
```

The workflow starts with SSH for remote administration, followed by DNS configuration using Bind9, and finally web service deployment with Nginx.

## Repository Structure

```
configs/
├── bind9/
├── nginx/
└── ssh/
```

## Technologies

- Linux
- OpenSSH
- Bind9
- Nginx

## Skills Demonstrated

- Linux Service Management
- OpenSSH Configuration
- Bind9 DNS Configuration
- DNS Zone Management
- Nginx Virtual Host Configuration
- Basic Linux Troubleshooting

## Screenshots

### OpenSSH Server

![OpenSSH](screenshots/SSH-status.png)

### Bind9 DNS Server

![Bind9](screenshots/BIND-test.png)

### Nginx Web Server

![Nginx](screenshots/Nginx-status.png)

### Browser Test

![Browser](screenshots/Browser.png)
