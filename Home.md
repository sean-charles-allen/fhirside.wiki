# FhirSide Wiki

Welcome to the **FhirSide** documentation!  FhirSide is an educational FHIR (Fast Healthcare Interoperability Resources) sandbox designed to help developers learn and experiment with healthcare data interoperability standards.

## 🎯 What is FhirSide? 

FhirSide is a lightweight, educational API that implements core FHIR R4 resources using .NET 8. 0 and the Firely SDK.  It provides a safe sandbox environment where you can:

- **Learn FHIR concepts** without connecting to production healthcare systems
- **Experiment with FHIR resources** like Patient, Encounter, Observation, and MedicationRequest
- **Practice RESTful FHIR interactions** using familiar HTTP methods
- **Understand healthcare data structures** through hands-on experience

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/your-org/FhirSide. git
cd FhirSide

# Run with Docker
docker-compose up

# Or run with . NET CLI
dotnet run --project src/FhirSide.Api
```

Access the Swagger UI at `http://localhost:5000/swagger`

## 📚 Wiki Pages

| Page | Description |
|------|-------------|
| [[Getting Started Guide]] | Installation, setup, and your first API call |
| [[Architecture Overview]] | Clean architecture, project structure, and design patterns |
| [[FHIR Resources Guide]] | Detailed documentation for each supported resource |
| [[API Usage Examples]] | Practical code examples with curl, Postman, and C# |
| [[Development Guide]] | Contributing, testing, and extending FhirSide |
| [[FHIR Concepts]] | Educational content about FHIR fundamentals |
| [[Troubleshooting & FAQ]] | Common issues and solutions |

## 🏥 Supported FHIR Resources

| Resource | Description |
|----------|-------------|
| **Patient** | Demographics and administrative information |
| **Encounter** | Healthcare events and visits |
| **Observation** | Vital signs, lab results, and clinical findings |
| **MedicationRequest** | Prescription and medication orders |

## 🛠️ Technology Stack

- **. NET 8.0** - Modern, cross-platform runtime
- **Firely SDK** - Official . NET FHIR library
- **ASP.NET Core** - Web API framework
- **Swagger/OpenAPI** - Interactive API documentation
- **Docker** - Containerized deployment

## 📖 Why Use FhirSide?

1. **Educational Focus**: Designed specifically for learning, not production use
2. **In-Memory Storage**: No database setup required—data resets on restart
3. **Clean Architecture**: Learn best practices for healthcare application design
4. **Comprehensive Examples**: Real-world scenarios with sample data
5. **Open Source**: Explore, modify, and contribute

## 🤝 Contributing

We welcome contributions! See our [[Development Guide]] for information on setting up your development environment and submitting changes.

## 📄 License

FhirSide is open source software.  See the LICENSE file for details. 

---

*FhirSide is for educational purposes only and should not be used for real patient data or production healthcare systems.*