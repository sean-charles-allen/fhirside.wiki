# Architecture Overview

FhirSide follows **Clean Architecture** principles to ensure maintainability, testability, and separation of concerns.  This document explains the architectural decisions and project structure.

## Clean Architecture Principles

FhirSide implements Clean Architecture (also known as Onion Architecture or Hexagonal Architecture) with the following goals:

1. **Independence of Frameworks**: The business logic doesn't depend on external frameworks
2. **Testability**: Business rules can be tested without UI, database, or external services
3. **Independence of UI**: The API layer can be changed without affecting business logic
4. **Independence of Database**: Business rules don't know about data storage

### Dependency Rule

Dependencies flow **inward**.  Outer layers depend on inner layers, never the reverse.

```
┌─────────────────────────────────────────────────────────┐
│                      API Layer                          │
│  (Controllers, Middleware, Swagger Configuration)       │
├─────────────────────────────────────────────────────────┤
│                    Core Layer                           │
│  (Domain Models, Services, Interfaces, Business Logic)  │
├─────────────────────────────────────────────────────────┤
│                 Infrastructure Layer                    │
│  (Firely SDK, In-Memory Storage, External Services)     │
└─────────────────────────────────────────────────────────┘
```

## Project Structure

```
FhirSide/
├── src/
│   ├── FhirSide.Api/                 # API Layer
│   │   ├── Controllers/              # FHIR resource controllers
│   │   ├── Middleware/               # Custom middleware
│   │   ├── Configuration/            # Startup and DI configuration
│   │   └── Program.cs                # Application entry point
│   │
│   └── FhirSide.Core/                # Core Layer
│       ├── Interfaces/               # Service contracts
│       ├── Services/                 # Business logic implementation
│       ├── Models/                   # Domain models and DTOs
│       └── Extensions/               # Extension methods
│
├── tests/
│   ├── FhirSide.Api.Tests/           # API integration tests
│   └── FhirSide.Core.Tests/          # Unit tests for core logic
│
├── docker-compose.yml                # Docker composition
├── Dockerfile                        # Container definition
└── .editorconfig                     # Code style configuration
```

## Layer Details

### API Layer (`FhirSide.Api`)

The API layer handles HTTP requests and responses. It's the outermost layer and depends on the Core layer.

**Responsibilities:**
- HTTP request/response handling
- Input validation
- FHIR content negotiation
- Swagger/OpenAPI documentation
- Dependency injection configuration

**Key Components:**

```csharp
// Controllers/PatientController. cs
[ApiController]
[Route("fhir/[controller]")]
public class PatientController : ControllerBase
{
    private readonly IPatientService _patientService;

    public PatientController(IPatientService patientService)
    {
        _patientService = patientService;
    }

    [HttpGet("{id}")]
    public async Task<ActionResult<Patient>> GetById(string id)
    {
        var patient = await _patientService.GetByIdAsync(id);
        if (patient == null)
            return NotFound();
        return Ok(patient);
    }
}
```

### Core Layer (`FhirSide.Core`)

The Core layer contains business logic and domain models.  It has no dependencies on external frameworks (except Firely SDK for FHIR types).

**Responsibilities:**
- Business rules and validation
- Service interfaces and implementations
- Domain models and mapping
- FHIR resource operations

**Key Components:**

```csharp
// Interfaces/IPatientService.cs
public interface IPatientService
{
    Task<Patient? > GetByIdAsync(string id);
    Task<Patient> CreateAsync(Patient patient);
    Task<Patient? > UpdateAsync(string id, Patient patient);
    Task<bool> DeleteAsync(string id);
    Task<Bundle> SearchAsync(PatientSearchParameters parameters);
}

// Services/PatientService.cs
public class PatientService : IPatientService
{
    private readonly IFhirRepository<Patient> _repository;

    public PatientService(IFhirRepository<Patient> repository)
    {
        _repository = repository;
    }

    public async Task<Patient> CreateAsync(Patient patient)
    {
        // Business logic and validation
        patient.Id = GenerateId();
        patient.Meta = CreateMeta();
        return await _repository.AddAsync(patient);
    }
}
```

### Tests Layer

The tests layer contains both unit tests and integration tests. 

**Unit Tests (`FhirSide.Core.Tests`):**
- Test business logic in isolation
- Mock dependencies
- Fast execution

**Integration Tests (`FhirSide. Api.Tests`):**
- Test full request/response cycle
- Use in-memory test server
- Validate FHIR compliance

## Firely SDK Integration

FhirSide uses the [Firely . NET SDK](https://github.com/FirelyTeam/firely-net-sdk), the official .NET implementation of FHIR.

### Why Firely SDK? 

1. **Official Support**: Maintained by Firely, the company behind FHIR tooling
2. **Complete FHIR Model**: All R4 resources with proper typing
3. **Serialization**: Built-in JSON and XML serialization
4. **Validation**: FHIR resource validation support

### Integration Points

```csharp
// Using Firely SDK types throughout the application
using Hl7.Fhir. Model;
using Hl7.Fhir.Serialization;

// Serialization configuration
services.AddControllers()
    .AddJsonOptions(options =>
    {
        options.JsonSerializerOptions.Converters.Add(
            new FhirJsonConverterFactory());
    });

// Working with FHIR resources
var patient = new Patient
{
    Name = new List<HumanName>
    {
        new HumanName()
            .WithGiven("John")
            . AndFamily("Smith")
    }
};
```

## In-Memory Data Storage

FhirSide uses in-memory storage for simplicity and educational purposes. 

### Design Decisions

| Decision | Rationale |
|----------|-----------|
| No database | Reduces setup complexity for learners |
| Thread-safe collections | Supports concurrent requests |
| Data resets on restart | Prevents stale test data |
| Seeded sample data | Provides immediate examples |

### Implementation

```csharp
// Repository pattern with in-memory storage
public class InMemoryFhirRepository<T> : IFhirRepository<T> 
    where T : Resource
{
    private readonly ConcurrentDictionary<string, T> _resources = new();
    private int _idCounter = 0;

    public Task<T> AddAsync(T resource)
    {
        var id = Interlocked.Increment(ref _idCounter). ToString();
        resource.Id = id;
        _resources[id] = resource;
        return Task. FromResult(resource);
    }

    public Task<T? > GetByIdAsync(string id)
    {
        _resources.TryGetValue(id, out var resource);
        return Task.FromResult(resource);
    }
}
```

## Service Layer Design Patterns

### Repository Pattern

Abstracts data access behind interfaces:

```csharp
public interface IFhirRepository<T> where T : Resource
{
    Task<T?> GetByIdAsync(string id);
    Task<T> AddAsync(T resource);
    Task<T? > UpdateAsync(string id, T resource);
    Task<bool> DeleteAsync(string id);
    Task<IEnumerable<T>> GetAllAsync();
}
```

### Service Pattern

Encapsulates business logic:

```csharp
public interface IObservationService
{
    Task<Observation> CreateAsync(Observation observation);
    Task<Bundle> SearchByPatientAsync(string patientId);
    Task<Bundle> SearchByCodeAsync(string code);
}
```

### Dependency Injection

All services are registered in the DI container:

```csharp
// Program.cs or Startup.cs
services.AddSingleton(typeof(IFhirRepository<>), typeof(InMemoryFhirRepository<>));
services.AddScoped<IPatientService, PatientService>();
services. AddScoped<IEncounterService, EncounterService>();
services.AddScoped<IObservationService, ObservationService>();
services.AddScoped<IMedicationRequestService, MedicationRequestService>();
```

## Request/Response Flow

```
HTTP Request
     │
     ▼
┌─────────────────┐
│   Middleware    │  (Logging, Error Handling, FHIR Content-Type)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Controller    │  (Route handling, model binding)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Service      │  (Business logic, validation)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Repository    │  (Data access)
└────────┬────────┘
         │
         ▼
HTTP Response
```

## Next Steps

- [[Development Guide]] - Learn how to contribute to the codebase
- [[FHIR Resources Guide]] - Understand the implemented resources
- [[API Usage Examples]] - See the architecture in action