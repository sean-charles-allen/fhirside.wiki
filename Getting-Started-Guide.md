# Getting Started Guide

This guide will walk you through setting up FhirSide on your local machine and making your first FHIR API call.

## Prerequisites

Before you begin, ensure you have the following installed:

### Required Software

| Software | Version | Download |
|----------|---------|----------|
| .NET SDK | 8.0 or later | [Download . NET](https://dotnet. microsoft.com/download/dotnet/8. 0) |
| Docker | Latest | [Download Docker](https://www.docker. com/get-started) |
| Git | Latest | [Download Git](https://git-scm.com/downloads) |

### Verify Installation

```bash
# Check . NET version
dotnet --version
# Expected: 8.0. x or higher

# Check Docker version
docker --version
# Expected: Docker version 24.x or higher

# Check Git version
git --version
```

## Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-org/FhirSide.git
cd FhirSide
```

### Step 2: Restore Dependencies

```bash
dotnet restore
```

### Step 3: Build the Project

```bash
dotnet build
```

If the build succeeds, you'll see output similar to:

```
Build succeeded. 
    0 Warning(s)
    0 Error(s)
```

## Running FhirSide

You can run FhirSide either locally with the .NET CLI or using Docker.

### Option A: Run Locally with .NET CLI

```bash
# Navigate to the API project
cd src/FhirSide.Api

# Run the application
dotnet run
```

The API will start on:
- HTTP: `http://localhost:5000`
- HTTPS: `https://localhost:5001`

### Option B: Run with Docker

```bash
# Build and run with Docker Compose
docker-compose up --build

# Or run in detached mode
docker-compose up -d --build
```

To stop the Docker containers:

```bash
docker-compose down
```

### Option C: Run with Docker (without Compose)

```bash
# Build the Docker image
docker build -t fhirside:latest .

# Run the container
docker run -p 5000:8080 fhirside:latest
```

## Accessing the Swagger UI

Once FhirSide is running, open your browser and navigate to:

```
http://localhost:5000/swagger
```

You'll see the interactive Swagger UI where you can:
- Explore all available endpoints
- View request/response schemas
- Execute API calls directly from the browser

![Swagger UI Screenshot](images/swagger-ui. png)

## Making Your First API Call

Let's create your first Patient resource! 

### Using Swagger UI

1. Navigate to `http://localhost:5000/swagger`
2.  Expand the **Patient** section
3. Click on `POST /fhir/Patient`
4. Click **Try it out**
5.  Paste the following JSON:

```json
{
  "resourceType": "Patient",
  "name": [
    {
      "use": "official",
      "family": "Smith",
      "given": ["John", "Michael"]
    }
  ],
  "gender": "male",
  "birthDate": "1990-05-15"
}
```

6. Click **Execute**

### Using curl

```bash
curl -X POST http://localhost:5000/fhir/Patient \
  -H "Content-Type: application/fhir+json" \
  -d '{
    "resourceType": "Patient",
    "name": [
      {
        "use": "official",
        "family": "Smith",
        "given": ["John", "Michael"]
      }
    ],
    "gender": "male",
    "birthDate": "1990-05-15"
  }'
```

### Expected Response

```json
{
  "resourceType": "Patient",
  "id": "1",
  "meta": {
    "versionId": "1",
    "lastUpdated": "2025-11-26T10:30:00Z"
  },
  "name": [
    {
      "use": "official",
      "family": "Smith",
      "given": ["John", "Michael"]
    }
  ],
  "gender": "male",
  "birthDate": "1990-05-15"
}
```

### Retrieve the Patient

```bash
curl http://localhost:5000/fhir/Patient/1 \
  -H "Accept: application/fhir+json"
```

## Next Steps

Now that you have FhirSide running, explore these resources:

- [[Architecture Overview]] - Understand how the project is structured
- [[FHIR Resources Guide]] - Learn about each supported resource
- [[API Usage Examples]] - More complex API interaction examples
- [[FHIR Concepts]] - Deepen your understanding of FHIR

## Common Issues

If you encounter problems, check the [[Troubleshooting & FAQ]] page for solutions to common issues like:

- Port conflicts (5000 already in use)
- Docker container startup failures
- Build errors

---

*Need help? Open an issue on GitHub or check the Troubleshooting page.*