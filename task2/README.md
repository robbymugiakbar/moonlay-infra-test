# Task 2 - Multi-Service Docker App with HTTPS

## Setup & Run

### 1. Generate SSL Certificate
```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout nginx/certs/key.pem \
  -out nginx/certs/cert.pem \
  -subj "//C=ID/ST=Jakarta/L=Jakarta/O=Moonlay/CN=myapp.local"
```

### 2. Configure hosts
Add to `/etc/hosts` (Mac/Linux) or `C:\Windows\System32\drivers\etc\hosts` (Windows):
```
127.0.0.1 myapp.local
```

### 3. Create .env file
```bash
cp .env.example .env
```

### 4. Start services
```bash
docker-compose up -d
```

### 5. Check logs
```bash
docker-compose logs -f
```

## Testing
```bash
# Health check
curl -k https://myapp.local:8443/healthz

# Expected: {"status":"healthy","database":"connected"}

# API endpoint
curl -k https://myapp.local:8443/api/data
```

## Cleanup
```bash
docker-compose down -v
```