# Demo Presentation Notes

Slide 1 — Title
- DevSecOps MicroServices — Demo

Slide 2 — Architecture
- Two Spring Boot services: `order-service` (8080) and `payment-service` (8081)
- Docker Compose network: `devsecops-network`

Slide 3 — Run steps (commands)
- Build JARs: `mvn -f .../order-service/pom.xml clean package -DskipTests`
- Start: `docker compose -f .../docker-compose.yml up --build -d`
- Test: run `test-apis.bat` or use Postman collection

Slide 4 — Demo flow
1. Show `actuator/health` for both services
2. POST create order, then GET `/orders`
3. Show `/payments` endpoint
4. Show `docker ps` and logs if needed

Slide 5 — Expected outputs
- Healthy status from actuator
- POST returns created order (or 201)
- GET `/orders` lists created orders

Slide 6 — Troubleshooting & next steps
- Install Maven / start Docker Desktop
- Optionally deploy to Kubernetes with `kubectl apply -f k8s/`

End — Questions
