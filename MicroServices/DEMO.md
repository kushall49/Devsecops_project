Demo Guide

Prerequisites
- Java 17 JDK installed and `java` on PATH
- Maven installed and `mvn` on PATH
- Docker Desktop installed and running
- (Optional) kubectl configured for Kubernetes demo

Quick run (local Docker)
1. Build the services (from repo root):

```
mvn -f DevSecOps/MicroServices/order-service/pom.xml clean package -DskipTests
mvn -f DevSecOps/MicroServices/payment-service/pom.xml clean package -DskipTests
```

2. Start with docker-compose:

```
docker compose -f DevSecOps/MicroServices/docker-compose.yml up --build -d
```

3. Wait a few seconds, then run the test script (Windows):

```
DevSecOps/MicroServices/test-apis.bat
```

Manual curl examples

```
curl -X GET http://localhost:8080/actuator/health
curl -X GET http://localhost:8081/actuator/health

curl -X POST http://localhost:8080/orders -H "Content-Type: application/json" -d '{"product":"Gaming Laptop","amount":1499.99}'
curl -X GET http://localhost:8080/orders
curl -X GET http://localhost:8081/payments
```

Postman
- Import `postman_collection.json` in this folder to run the sample requests.

Kubernetes (optional)
```
kubectl apply -f DevSecOps/k8s/
```

Troubleshooting
- If `mvn` is not recognized: install Maven and add to PATH.
- If Docker commands fail: start Docker Desktop and verify `docker info` succeeds.
- If ports 8080/8081 are in use, stop conflicting services or update `application.properties` and `docker-compose.yml`.

Expected demo flow
1. Show health endpoints for both services.
2. Create an order via POST and show it listed by GET /orders.
3. Show payments endpoint and any payment records.
4. Show `docker ps` to confirm running containers.

Files added for the demo
- `postman_collection.json` — Postman collection with sample requests
- `PRESENTATION.md` — short slide outline and demo script

CI/CD (GitHub Actions)
- A workflow is included at `.github/workflows/ci-cd.yml` that:
	- Builds both services with Maven
	- Builds and pushes container images to GitHub Container Registry (GHCR)
	- Optionally deploys to Kubernetes when `KUBE_CONFIG_DATA` secret is set

Setup notes for CI/CD
- No additional secrets are required to push to GHCR when using `GITHUB_TOKEN`, but you may need to enable package write permissions for workflows.
- To enable automatic Kubernetes deployment, add a repository secret named `KUBE_CONFIG_DATA` containing your kubeconfig file encoded in base64.


Contact me if you want me to run these steps interactively on your machine (I can provide exact commands and help troubleshoot errors).
