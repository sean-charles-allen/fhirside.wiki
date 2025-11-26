# API Usage Examples

This guide provides practical examples for interacting with the FhirSide API using curl, Postman, and C#.

## Prerequisites

- FhirSide running locally on `http://localhost:5000`
- curl, Postman, or a . NET development environment

## Base URL and Headers

**Base URL:** `http://localhost:5000/fhir`

**Common Headers:**
```
Content-Type: application/fhir+json
Accept: application/fhir+json
```

---

## Patient Operations

### Creating a New Patient

#### curl

```bash
curl -X POST http://localhost:5000/fhir/Patient \
  -H "Content-Type: application/fhir+json" \
  -H "Accept: application/fhir+json" \
  -d '{
    "resourceType": "Patient",
    "identifier": [
      {
        "system": "http://hospital. example.org/patients",
        "value": "MRN-12345"
      }
    ],
    "name": [
      {
        "use": "official",
        "family": "Johnson",
        "given": ["Sarah", "Marie"]
      }
    ],
    "gender": "female",
    "birthDate": "1985-03-22",
    "telecom": [
      {
        "system": "phone",
        "value": "+1-555-234-5678",
        "use": "mobile"
      },
      {
        "system": "email",
        "value": "sarah.johnson@email.com"
      }
    ],
    "address": [
      {
        "use": "home",
        "line": ["456 Oak Avenue"],
        "city": "Chicago",
        "state": "IL",
        "postalCode": "60601"
      }
    ]
  }'
```

#### Postman

1. **Method:** POST
2.  **URL:** `http://localhost:5000/fhir/Patient`
3.  **Headers:**
   - `Content-Type`: `application/fhir+json`
   - `Accept`: `application/fhir+json`
4. **Body (raw JSON):**
```json
{
  "resourceType": "Patient",
  "name": [
    {
      "use": "official",
      "family": "Johnson",
      "given": ["Sarah", "Marie"]
    }
  ],
  "gender": "female",
  "birthDate": "1985-03-22"
}
```

#### C#

```csharp
using Hl7.Fhir. Model;
using Hl7. Fhir.Rest;
using Hl7. Fhir. Serialization;

// Using Firely SDK's FhirClient
var client = new FhirClient("http://localhost:5000/fhir");

var patient = new Patient
{
    Name = new List<HumanName>
    {
        new HumanName()
        {
            Use = HumanName.NameUse.Official,
            Family = "Johnson",
            Given = new[] { "Sarah", "Marie" }
        }
    },
    Gender = AdministrativeGender.Female,
    BirthDate = "1985-03-22"
};

var createdPatient = await client.CreateAsync(patient);
Console.WriteLine($"Created patient with ID: {createdPatient.Id}");
```

```csharp
// Using HttpClient
using System.Net.Http;
using System.Text;
using System.Text.Json;

var httpClient = new HttpClient();
httpClient.BaseAddress = new Uri("http://localhost:5000/");
httpClient.DefaultRequestHeaders.Add("Accept", "application/fhir+json");

var patientJson = @"{
    ""resourceType"": ""Patient"",
    ""name"": [{
        ""use"": ""official"",
        ""family"": ""Johnson"",
        ""given"": [""Sarah"", ""Marie""]
    }],
    ""gender"": ""female"",
    ""birthDate"": ""1985-03-22""
}";

var content = new StringContent(patientJson, Encoding.UTF8, "application/fhir+json");
var response = await httpClient.PostAsync("fhir/Patient", content);
var result = await response.Content.ReadAsStringAsync();
Console.WriteLine(result);
```

### Retrieving a Patient

#### curl

```bash
# Get patient by ID
curl http://localhost:5000/fhir/Patient/1 \
  -H "Accept: application/fhir+json"

# Search patients by name
curl "http://localhost:5000/fhir/Patient?name=Johnson" \
  -H "Accept: application/fhir+json"

# Search by family name and gender
curl "http://localhost:5000/fhir/Patient?family=Johnson&gender=female" \
  -H "Accept: application/fhir+json"
```

#### C#

```csharp
// Get by ID
var patient = await client.ReadAsync<Patient>("Patient/1");
Console.WriteLine($"Patient: {patient.Name. First(). Family}");

// Search
var searchParams = new SearchParams()
    . Where("name=Johnson")
    . Where("gender=female");

var bundle = await client.SearchAsync<Patient>(searchParams);
foreach (var entry in bundle.Entry)
{
    var p = (Patient)entry.Resource;
    Console. WriteLine($"Found: {p.Name.First().Family}, {p.Name. First().GivenElement. First()}");
}
```

---

## Recording an Encounter

### Creating an Encounter

#### curl

```bash
curl -X POST http://localhost:5000/fhir/Encounter \
  -H "Content-Type: application/fhir+json" \
  -H "Accept: application/fhir+json" \
  -d '{
    "resourceType": "Encounter",
    "status": "finished",
    "class": {
      "system": "http://terminology.hl7. org/CodeSystem/v3-ActCode",
      "code": "AMB",
      "display": "ambulatory"
    },
    "type": [
      {
        "coding": [
          {
            "system": "http://snomed.info/sct",
            "code": "308335008",
            "display": "Patient encounter procedure"
          }
        ]
      }
    ],
    "subject": {
      "reference": "Patient/1",
      "display": "Sarah Johnson"
    },
    "period": {
      "start": "2025-11-26T10:00:00Z",
      "end": "2025-11-26T10:30:00Z"
    },
    "reasonCode": [
      {
        "coding": [
          {
            "system": "http://snomed.info/sct",
            "code": "185349003",
            "display": "Routine health check"
          }
        ],
        "text": "Annual physical examination"
      }
    ]
  }'
```

#### C#

```csharp
var encounter = new Encounter
{
    Status = Encounter. EncounterStatus. Finished,
    Class = new Coding
    {
        System = "http://terminology.hl7.org/CodeSystem/v3-ActCode",
        Code = "AMB",
        Display = "ambulatory"
    },
    Subject = new ResourceReference
    {
        Reference = "Patient/1",
        Display = "Sarah Johnson"
    },
    Period = new Period
    {
        Start = "2025-11-26T10:00:00Z",
        End = "2025-11-26T10:30:00Z"
    },
    ReasonCode = new List<CodeableConcept>
    {
        new CodeableConcept
        {
            Coding = new List<Coding>
            {
                new Coding
                {
                    System = "http://snomed.info/sct",
                    Code = "185349003",
                    Display = "Routine health check"
                }
            },
            Text = "Annual physical examination"
        }
    }
};

var createdEncounter = await client.CreateAsync(encounter);
Console. WriteLine($"Created encounter with ID: {createdEncounter.Id}");
```

---

## Adding Observations

### Recording Vital Signs

#### Blood Pressure

```bash
curl -X POST http://localhost:5000/fhir/Observation \
  -H "Content-Type: application/fhir+json" \
  -H "Accept: application/fhir+json" \
  -d '{
    "resourceType": "Observation",
    "status": "final",
    "category": [
      {
        "coding": [
          {
            "system": "http://terminology.hl7.org/CodeSystem/observation-category",
            "code": "vital-signs",
            "display": "Vital Signs"
          }
        ]
      }
    ],
    "code": {
      "coding": [
        {
          "system": "http://loinc.org",
          "code": "85354-9",
          "display": "Blood pressure panel"
        }
      ]
    },
    "subject": {
      "reference": "Patient/1"
    },
    "encounter": {
      "reference": "Encounter/1"
    },
    "effectiveDateTime": "2025-11-26T10:15:00Z",
    "component": [
      {
        "code": {
          "coding": [
            {
              "system": "http://loinc. org",
              "code": "8480-6",
              "display": "Systolic blood pressure"
            }
          ]
        },
        "valueQuantity": {
          "value": 118,
          "unit": "mmHg",
          "system": "http://unitsofmeasure. org",
          "code": "mm[Hg]"
        }
      },
      {
        "code": {
          "coding": [
            {
              "system": "http://loinc.org",
              "code": "8462-4",
              "display": "Diastolic blood pressure"
            }
          ]
        },
        "valueQuantity": {
          "value": 76,
          "unit": "mmHg",
          "system": "http://unitsofmeasure. org",
          "code": "mm[Hg]"
        }
      }
    ]
  }'
```

#### Heart Rate

```bash
curl -X POST http://localhost:5000/fhir/Observation \
  -H "Content-Type: application/fhir+json" \
  -H "Accept: application/fhir+json" \
  -d '{
    "resourceType": "Observation",
    "status": "final",
    "category": [
      {
        "coding": [
          {
            "system": "http://terminology.hl7.org/CodeSystem/observation-category",
            "code": "vital-signs",
            "display": "Vital Signs"
          }
        ]
      }
    ],
    "code": {
      "coding": [
        {
          "system": "http://loinc. org",
          "code": "8867-4",
          "display": "Heart rate"
        }
      ]
    },
    "subject": {
      "reference": "Patient/1"
    },
    "encounter": {
      "reference": "Encounter/1"
    },
    "effectiveDateTime": "2025-11-26T10:15:00Z",
    "valueQuantity": {
      "value": 72,
      "unit": "beats/minute",
      "system": "http://unitsofmeasure.org",
      "code": "/min"
    }
  }'
```

### Recording Lab Results

#### Blood Glucose

```bash
curl -X POST http://localhost:5000/fhir/Observation \
  -H "Content-Type: application/fhir+json" \
  -H "Accept: application/fhir+json" \
  -d '{
    "resourceType": "Observation",
    "status": "final",
    "category": [
      {
        "coding": [
          {
            "system": "http://terminology. hl7.org/CodeSystem/observation-category",
            "code": "laboratory",
            "display": "Laboratory"
          }
        ]
      }
    ],
    "code": {
      "coding": [
        {
          "system": "http://loinc.org",
          "code": "2339-0",
          "display": "Glucose [Mass/volume] in Blood"
        }
      ]
    },
    "subject": {
      "reference": "Patient/1"
    },
    "effectiveDateTime": "2025-11-26T08:00:00Z",
    "valueQuantity": {
      "value": 92,
      "unit": "mg/dL",
      "system": "http://unitsofmeasure.org",
      "code": "mg/dL"
    },
    "referenceRange": [
      {
        "low": {
          "value": 70,
          "unit": "mg/dL"
        },
        "high": {
          "value": 100,
          "unit": "mg/dL"
        },
        "text": "Normal fasting glucose"
      }
    ],
    "interpretation": [
      {
        "coding": [
          {
            "system": "http://terminology.hl7. org/CodeSystem/v3-ObservationInterpretation",
            "code": "N",
            "display": "Normal"
          }
        ]
      }
    ]
  }'
```

#### C# - Multiple Observations

```csharp
// Create vital signs for a patient
var vitals = new List<Observation>
{
    // Blood Pressure
    new Observation
    {
        Status = ObservationStatus.Final,
        Category = new List<CodeableConcept>
        {
            new CodeableConcept("http://terminology. hl7.org/CodeSystem/observation-category", "vital-signs")
        },
        Code = new CodeableConcept("http://loinc. org", "85354-9", "Blood pressure panel"),
        Subject = new ResourceReference("Patient/1"),
        Effective = new FhirDateTime("2025-11-26T10:15:00Z"),
        Component = new List<Observation.ComponentComponent>
        {
            new Observation.ComponentComponent
            {
                Code = new CodeableConcept("http://loinc.org", "8480-6", "Systolic BP"),
                Value = new Quantity(118, "mmHg", "http://unitsofmeasure.org", "mm[Hg]")
            },
            new Observation.ComponentComponent
            {
                Code = new CodeableConcept("http://loinc.org", "8462-4", "Diastolic BP"),
                Value = new Quantity(76, "mmHg", "http://unitsofmeasure.org", "mm[Hg]")
            }
        }
    },
    
    // Heart Rate
    new Observation
    {
        Status = ObservationStatus.Final,
        Category = new List<CodeableConcept>
        {
            new CodeableConcept("http://terminology.hl7.org/CodeSystem/observation-category", "vital-signs")
        },
        Code = new CodeableConcept("http://loinc. org", "8867-4", "Heart rate"),
        Subject = new ResourceReference("Patient/1"),
        Effective = new FhirDateTime("2025-11-26T10:15:00Z"),
        Value = new Quantity(72, "/min", "http://unitsofmeasure.org", "/min")
    }
};

foreach (var observation in vitals)
{
    var created = await client.CreateAsync(observation);
    Console.WriteLine($"Created observation: {created.Code. Coding. First().Display}");
}
```

---

## Submitting Medication Requests

### Creating a Prescription

#### curl

```bash
curl -X POST http://localhost:5000/fhir/MedicationRequest \
  -H "Content-Type: application/fhir+json" \
  -H "Accept: application/fhir+json" \
  -d '{
    "resourceType": "MedicationRequest",
    "status": "active",
    "intent": "order",
    "category": [
      {
        "coding": [
          {
            "system": "http://terminology. hl7.org/CodeSystem/medicationrequest-category",
            "code": "outpatient",
            "display": "Outpatient"
          }
        ]
      }
    ],
    "medicationCodeableConcept": {
      "coding": [
        {
          "system": "http://www.nlm. nih.gov/research/umls/rxnorm",
          "code": "314076",
          "display": "Lisinopril 10 MG Oral Tablet"
        }
      ]
    },
    "subject": {
      "reference": "Patient/1",
      "display": "Sarah Johnson"
    },
    "encounter": {
      "reference": "Encounter/1"
    },
    "authoredOn": "2025-11-26T10:30:00Z",
    "reasonCode": [
      {
        "coding": [
          {
            "system": "http://snomed.info/sct",
            "code": "38341003",
            "display": "Hypertensive disorder"
          }
        ]
      }
    ],
    "dosageInstruction": [
      {
        "sequence": 1,
        "text": "Take one tablet by mouth once daily in the morning",
        "timing": {
          "repeat": {
            "frequency": 1,
            "period": 1,
            "periodUnit": "d",
            "when": ["MORN"]
          }
        },
        "route": {
          "coding": [
            {
              "system": "http://snomed.info/sct",
              "code": "26643006",
              "display": "Oral route"
            }
          ]
        },
        "doseAndRate": [
          {
            "doseQuantity": {
              "value": 1,
              "unit": "tablet"
            }
          }
        ]
      }
    ],
    "dispenseRequest": {
      "numberOfRepeatsAllowed": 5,
      "quantity": {
        "value": 30,
        "unit": "tablets"
      },
      "expectedSupplyDuration": {
        "value": 30,
        "unit": "days",
        "system": "http://unitsofmeasure. org",
        "code": "d"
      }
    }
  }'
```

#### C#

```csharp
var medicationRequest = new MedicationRequest
{
    Status = MedicationRequest.MedicationrequestStatus.Active,
    Intent = MedicationRequest. MedicationRequestIntent.Order,
    Medication = new CodeableConcept
    {
        Coding = new List<Coding>
        {
            new Coding
            {
                System = "http://www.nlm. nih.gov/research/umls/rxnorm",
                Code = "314076",
                Display = "Lisinopril 10 MG Oral Tablet"
            }
        }
    },
    Subject = new ResourceReference("Patient/1", "Sarah Johnson"),
    AuthoredOn = "2025-11-26T10:30:00Z",
    DosageInstruction = new List<Dosage>
    {
        new Dosage
        {
            Sequence = 1,
            Text = "Take one tablet by mouth once daily in the morning",
            Timing = new Timing
            {
                Repeat = new Timing.RepeatComponent
                {
                    Frequency = 1,
                    Period = 1,
                    PeriodUnit = Timing.UnitsOfTime.D
                }
            },
            Route = new CodeableConcept("http://snomed. info/sct", "26643006", "Oral route"),
            DoseAndRate = new List<Dosage.DoseAndRateComponent>
            {
                new Dosage.DoseAndRateComponent
                {
                    Dose = new Quantity(1, "tablet")
                }
            }
        }
    },
    DispenseRequest = new MedicationRequest. DispenseRequestComponent
    {
        NumberOfRepeatsAllowed = 5,
        Quantity = new Quantity(30, "tablets"),
        ExpectedSupplyDuration = new Duration
        {
            Value = 30,
            Unit = "days",
            System = "http://unitsofmeasure.org",
            Code = "d"
        }
    }
};

var createdRx = await client. CreateAsync(medicationRequest);
Console. WriteLine($"Created prescription: {createdRx.Id}");
```

---

## Retrieving Patient Data as FHIR Bundles

### Get All Data for a Patient

#### curl

```bash
# Get all observations for a patient
curl "http://localhost:5000/fhir/Observation?subject=Patient/1" \
  -H "Accept: application/fhir+json"

# Get all encounters for a patient
curl "http://localhost:5000/fhir/Encounter? subject=Patient/1" \
  -H "Accept: application/fhir+json"

# Get all medication requests for a patient
curl "http://localhost:5000/fhir/MedicationRequest?subject=Patient/1" \
  -H "Accept: application/fhir+json"
```

### Example Bundle Response

```json
{
  "resourceType": "Bundle",
  "type": "searchset",
  "total": 3,
  "link": [
    {
      "relation": "self",
      "url": "http://localhost:5000/fhir/Observation?subject=Patient/1"
    }
  ],
  "entry": [
    {
      "fullUrl": "http://localhost:5000/fhir/Observation/1",
      "resource": {
        "resourceType": "Observation",
        "id": "1",
        "status": "final",
        "code": {
          "coding": [
            {
              "system": "http://loinc.org",
              "code": "85354-9",
              "display": "Blood pressure panel"
            }
          ]
        }
      }
    },
    {
      "fullUrl": "http://localhost:5000/fhir/Observation/2",
      "resource": {
        "resourceType": "Observation",
        "id": "2",
        "status": "final",
        "code": {
          "coding": [
            {
              "system": "http://loinc.org",
              "code": "8867-4",
              "display": "Heart rate"
            }
          ]
        }
      }
    }
  ]
}
```

#### C# - Comprehensive Patient Summary

```csharp
public async Task<PatientSummary> GetPatientSummaryAsync(string patientId)
{
    var client = new FhirClient("http://localhost:5000/fhir");
    
    // Get patient demographics
    var patient = await client.ReadAsync<Patient>($"Patient/{patientId}");
    
    // Get encounters
    var encounterSearch = new SearchParams(). Where($"subject=Patient/{patientId}");
    var encounters = await client. SearchAsync<Encounter>(encounterSearch);
    
    // Get observations
    var observationSearch = new SearchParams().Where($"subject=Patient/{patientId}");
    var observations = await client.SearchAsync<Observation>(observationSearch);
    
    // Get medications
    var medicationSearch = new SearchParams().Where($"subject=Patient/{patientId}");
    var medications = await client.SearchAsync<MedicationRequest>(medicationSearch);
    
    return new PatientSummary
    {
        Patient = patient,
        Encounters = encounters. Entry.Select(e => (Encounter)e. Resource).ToList(),
        Observations = observations.Entry.Select(e => (Observation)e.Resource).ToList(),
        Medications = medications.Entry.Select(e => (MedicationRequest)e.Resource).ToList()
    };
}
```

---

## Postman Collection

Import this collection into Postman for quick access to all endpoints:

```json
{
  "info": {
    "name": "FhirSide API",
    "schema": "https://schema.getpostman. com/json/collection/v2.1.0/collection. json"
  },
  "variable": [
    {
      "key": "baseUrl",
      "value": "http://localhost:5000/fhir"
    }
  ],
  "item": [
    {
      "name": "Patient",
      "item": [
        {
          "name": "Create Patient",
          "request": {
            "method": "POST",
            "url": "{{baseUrl}}/Patient",
            "header": [
              {"key": "Content-Type", "value": "application/fhir+json"},
              {"key": "Accept", "value": "application/fhir+json"}
            ]
          }
        },
        {
          "name": "Get Patient",
          "request": {
            "method": "GET",
            "url": "{{baseUrl}}/Patient/1"
          }
        },
        {
          "name": "Search Patients",
          "request": {
            "method": "GET",
            "url": "{{baseUrl}}/Patient?name=Smith"
          }
        }
      ]
    }
  ]
}
```

## Next Steps

- [[FHIR Resources Guide]] - Detailed resource documentation
- [[