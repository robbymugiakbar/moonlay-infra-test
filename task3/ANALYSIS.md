# Task 3 - Resource Usage Analysis

## Observed Metrics

### Docker Stats Output
```
CONTAINER ID   NAME                  CPU %     MEM USAGE / LIMIT     
5261c464cb2a   task3-db-1            0.13%     31.37MiB / 7.238GiB   
8a4d0445e5ba   task3-web-1           0.00%     4.727MiB / 7.238GiB 
4e45dcb01322   task3-stress-test-1   764.74%   756KiB / 7.238GiB

```

## Culprit Identification

Container: `stress-test`

### Why This Container?
1. Command: `--cpu 4 --timeout 300s` spawns 4 CPU workers
2. Image: `polinux/stress` - designed for stress testing
3. CPU Usage: ~400% (4 full cores)
4. Duration: 300 seconds continuous load

### Evidence
```bash
$ docker logs stress-test
stress: info: [1] dispatching hogs: 4 cpu, 0 io, 0 vm, 0 hdd
```

## Impact Assessment
- Consumes 4 CPU cores completely
- Degrades performance of web and db services
- Can cause response timeouts
- Unsuitable for production environment

## Mitigation Strategies

### 1. Implement CPU Limits
```yaml
stress-test:
  image: polinux/stress
  command: ["--cpu", "2", "--timeout", "60s"]
  deploy:
    resources:
      limits:
        cpus: '1.0'
        memory: 512M
      reservations:
        cpus: '0.5'
        memory: 256M
```

### 2. Use Docker Compose Profiles
```yaml
stress-test:
  profiles: ["testing"]
  # Only runs with: docker-compose --profile testing up
```

Run separately:
```bash
docker-compose --profile testing up stress-test
```

## Additional Recommendations
1. Remove from production compose files
2. Run during maintenance windows only
3. Implement monitoring/alerting for CPU thresholds
4. Use Kubernetes resource quotas if applicable
5. Consider horizontal scaling for critical services

## Verification
After applying limits:
```bash
docker-compose -f docker-compose-task3-fixed.yml up -d
docker stats --no-stream
```

Expected: CPU capped at 100% (1 core limit)