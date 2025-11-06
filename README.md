# Moonlay IT Infrastructure Technical Test

Name: Robi Mugi Akbar  
Date: November 2025

## Project Structure
```
moonlay-infra-test/
├── README.md
├── task1/
│   ├── FINDINGS.md
│   └── service_error.log
├── task2/
│   ├── docker-compose.yml
│   ├── .env.example
│   ├── README.md
│   └── ...
└── task3/
    ├── ANALYSIS.md
    ├── docker-compose-task3.yml
    └── docker-compose-task3-fixed.yml
```

## Tasks Completed
- Task 1: Log Analysis & Fix
- Task 2: Docker App with HTTPS
- Task 3: Resource Usage Investigation

## Quick Start

### Task 1
```bash
cd task1
cat FINDINGS.md
```

### Task 2
```bash
cd task2
docker-compose up -d
curl -k https://myapp.local:8443/healthz
```

### Task 3
```bash
cd task3
docker-compose -f docker-compose-task3-fixed.yml up -d
docker stats
```

## Environment
- Docker: 24.x
- Docker Compose: 2.x
- OS: Windows