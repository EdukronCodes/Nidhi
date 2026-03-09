# Deployment Process: Azure Enterprise Standard

This document outlines the end-to-end process for deploying Generative AI and Multi-Agent systems on Microsoft Azure using production-grade practices.

---

## Phase 1: Azure Infrastructure Setup

### 1. Resource Group & Regional Selection
- Create a dedicated **Resource Group** (e.g., `rg-nidhi-marketing-ai`).
- Choose a region with high availability for Azure OpenAI (e.g., `East US` or `Sweden Central`).

### 2. Azure OpenAI Service
- Provision the **Azure OpenAI Service**.
- Deploy the models:
  - `gpt-4o` for reasoning and generation.
  - `text-embedding-3-small` for vectorization.
- **Important**: Note down the Endpoint URL and API Key (store these in Azure Key Vault).

### 3. Identity and Access (RBAC)
- Enable **Managed Identity** for the App Service.
- Grant the App Service "Cognitive Services OpenAI User" role to avoid hardcoding keys.

---

## Phase 2: Application Packaging

### 1. Dockerization
- Create a `Dockerfile`:
```dockerfile
FROM python:3.10-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "80"]
```
- Build the image: `docker build -t marketing-ai-assistant:v1 .`

### 2. Azure Container Registry (ACR)
- Create an ACR instance.
- Tag and push the image:
  ```bash
  az acr login --name nidhi_acr
  docker tag marketing-ai-assistant:v1 nidhi_acr.azurecr.io/marketing-ai:v1
  docker push nidhi_acr.azurecr.io/marketing-ai:v1
  ```

---

## Phase 3: Hosting & Scaling

### 1. Azure App Service for Containers
- Deploy a **Web App for Containers** (B1 or P1v2 plan).
- Configure "Continuous Deployment" directly from the ACR.

### 2. Configuration & Environment Variables
- Set `AZURE_OPENAI_ENDPOINT` and `AZURE_OPENAI_API_KEY` in the App Service "Configuration" tab.
- Link the App Service to **Azure Key Vault** for secure secret fetching.

---

## Phase 4: CI/CD Pipeline (GitHub Actions)

Deploy automatically on every push to the `main` branch:
1. **Checkout**: Get the latest code.
2. **Build & Push**: Build the Docker image and push to ACR.
3. **Deploy**: Update the App Service with the new image tag.
4. **Health Check**: Ping the `/health` endpoint to ensure the service is live.

---

## Phase 5: Monitoring & Post-Deployment

### 1. Application Insights
- Enable **App Insights** to track LLM latency, token usage, and exceptions.
- Set up **Alerts** if the 4xx or 5xx error rate exceeds 5%.

### 2. Vector DB Persistence
- If using FAISS, store the index file in **Azure Blob Storage** to ensure it persists across container restarts.

### 3. Security Hardening
- Use **Azure API Management (APIM)** to throttle requests and add an extra layer of authentication (OAuth2).
- Restrict network access to the App Service using **VNET Integration**.
