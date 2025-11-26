# FHIR Resources Guide

This guide provides detailed documentation for each FHIR resource supported by FhirSide.

## Overview

FhirSide supports four core FHIR R4 resources that represent common healthcare scenarios:

| Resource | Purpose | Key Use Cases |
|----------|---------|---------------|
| [Patient](#patient-resource) | Person receiving care | Demographics, identification |
| [Encounter](#encounter-resource) | Healthcare event | Visits, admissions, consultations |
| [Observation](#observation-resource) | Clinical findings | Vital signs, lab results |
| [MedicationRequest](#medicationrequest-resource) | Medication orders | Prescriptions, medication therapy |

---

## Patient Resource

The Patient resource contains demographics and administrative information about an individual receiving care.

### Structure

```json
{
  "resourceType": "Patient",
  "id": "example",
  "meta": {
    "versionId": "1",
    "lastUpdated": "2025-11-26T10:00:00Z"
  },
  "identifier": [
    {
      "system": "http://hospital.example. org/patients",
      "value": "12345"
    }
  ],
  "active": true,
  "name": [
    {
      "use": "official",
      "family": "Smith",
      "given": ["John", "Michael"],
      "prefix": ["Mr. "]
    }
  ],
  "telecom": [
    {
      "system": "phone",
      "value": "+1-555-123-4567",
      "use": "home"
    },
    {
      "system": "email",
      "value": "john.smith@email.com"
    }
  ],
  "gender": "male",
  "birthDate": "1990-05-15",
  "address": [
    {
      "use": "home",
      "type": "physical",
      "line": ["123 Main Street", "Apt 4B"],
      "city": "Boston",
      "state": "MA",
      "postalCode": "02101",
      "country": "USA"
    }
  ],
  "maritalStatus": {
    "coding": [
      {
        "system": "http://terminology.hl7. org/CodeSystem/v3-MaritalStatus",
        "code": "M",
        "display": "Married"
      }
    ]
  },
  "contact": [
    {
      "relationship": [
        {
          "coding": [
            {
              "system": "http://terminology.hl7.org/CodeSystem/v2-0131",
              "code": "N",
              "display": "Next-of-Kin"
            }
          ]
        }
      ],
      "name": {
        "family": "Smith",
        "given": ["Jane"]
      },
      "telecom": [
        {
          "system": "phone",
          "value": "+1-555-987-6543"
        }
      ]
    }
  ]
}
```

### Key Elements

| Element | Description | Required |
|---------|-------------|----------|
| `identifier` | Business identifiers (MRN, SSN) | No |
| `active` | Whether record is in active use | No |
| `name` | Names associated with the patient | No* |
| `telecom` | Contact details (phone, email) | No |
| `gender` | male \| female \| other \| unknown | No |
| `birthDate` | Date of birth (YYYY-MM-DD) | No |
| `address` | Addresses for the patient | No |
| `maritalStatus` | Marital status code | No |
| `contact` | Emergency contacts | No |

*While not technically required by FHIR, a name is practically essential. 

### Common Use Cases

1. **Patient Registration**: Create new patient records with demographics
2. **Patient Lookup**: Search by name, identifier, or date of birth
3.  **Demographics Update**: Update address, phone, or other info
4. **Patient Merge**: Handle duplicate patient records

### Supported Operations

| Operation | Endpoint | Description |
|-----------|----------|-------------|
| Create | `POST /fhir/Patient` | Create a new patient |
| Read | `GET /fhir/Patient/{id}` | Retrieve by ID |
| Update | `PUT /fhir/Patient/{id}` | Update existing patient |
| Delete | `DELETE /fhir/Patient/{id}` | Remove patient |
| Search | `GET /fhir/Patient? {params}` | Search patients |

### Search Parameters

| Parameter | Type | Example |
|-----------|------|---------|
| `_id` | token | `_id=123` |
| `name` | string | `name=Smith` |
| `family` | string | `family=Smith` |
| `given` | string | `given=John` |
| `birthdate` | date | `birthdate=1990-05-15` |
| `gender` | token | `gender=male` |
| `identifier` | token | `identifier=12345` |

---

## Encounter Resource

The Encounter resource represents a healthcare interaction between a patient and healthcare provider(s).

### Structure

```json
{
  "resourceType": "Encounter",
  "id": "example",
  "meta": {
    "versionId": "1",
    "lastUpdated": "2025-11-26T10:00:00Z"
  },
  "identifier": [
    {
      "system": "http://hospital. example.org/encounters",
      "value": "ENC-2025-001"
    }
  ],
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
          "code": "270427003",
          "display": "Patient-initiated encounter"
        }
      ]
    }
  ],
  "subject": {
    "reference": "Patient/1",
    "display": "John Smith"
  },
  "participant": [
    {
      "type": [
        {
          "coding": [
            {
              "system": "http://terminology.hl7.org/CodeSystem/v3-ParticipationType",
              "code": "PPRF",
              "display": "primary performer"
            }
          ]
        }
      ],
      "individual": {
        "reference": "Practitioner/1",
        "display": "Dr. Jane Wilson"
      }
    }
  ],
  "period": {
    "start": "2025-11-26T09:00:00Z",
    "end": "2025-11-26T09:30:00Z"
  },
  "reasonCode": [
    {
      "coding": [
        {
          "system": "http://snomed.info/sct",
          "code": "386661006",
          "display": "Fever"
        }
      ]
    }
  ],
  "serviceProvider": {
    "reference": "Organization/1",
    "display": "General Hospital"
  }
}
```

### Key Elements

| Element | Description | Required |
|---------|-------------|----------|
| `status` | planned \| arrived \| in-progress \| finished \| cancelled | **Yes** |
| `class` | Classification (ambulatory, inpatient, emergency) | **Yes** |
| `type` | Specific type of encounter | No |
| `subject` | Reference to Patient | No* |
| `participant` | Practitioners involved | No |
| `period` | Start and end time | No |
| `reasonCode` | Reason for the encounter | No |
| `serviceProvider` | Organization providing care | No |

### Encounter Status Workflow

```
planned → arrived → in-progress → finished
              ↓                      ↓
           cancelled            cancelled
```

### Encounter Classes

| Code | Display | Description |
|------|---------|-------------|
| `AMB` | ambulatory | Outpatient visit |
| `EMER` | emergency | Emergency room visit |
| `IMP` | inpatient encounter | Hospital admission |
| `VR` | virtual | Telemedicine visit |

### Linking to Patients

Every encounter should reference a patient:

```json
{
  "subject": {
    "reference": "Patient/1",
    "display": "John Smith"
  }
}
```

---

## Observation Resource

The Observation resource captures measurements, assessments, and other clinical findings.

### Structure (Vital Signs Example)

```json
{
  "resourceType": "Observation",
  "id": "blood-pressure",
  "meta": {
    "versionId": "1",
    "lastUpdated": "2025-11-26T10:00:00Z"
  },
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
        "display": "Blood pressure panel with all children optional"
      }
    ]
  },
  "subject": {
    "reference": "Patient/1"
  },
  "encounter": {
    "reference": "Encounter/1"
  },
  "effectiveDateTime": "2025-11-26T09:15:00Z",
  "component": [
    {
      "code": {
        "coding": [
          {
            "system": "http://loinc.org",
            "code": "8480-6",
            "display": "Systolic blood pressure"
          }
        ]
      },
      "valueQuantity": {
        "value": 120,
        "unit": "mmHg",
        "system": "http://unitsofmeasure.org",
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
        "value": 80,
        "unit": "mmHg",
        "system": "http://unitsofmeasure.org",
        "code": "mm[Hg]"
      }
    }
  ]
}
```

### Structure (Lab Result Example)

```json
{
  "resourceType": "Observation",
  "id": "glucose",
  "status": "final",
  "category": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/observation-category",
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
    "value": 95,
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
}
```

### Common LOINC Codes

| Code | Display | Category |
|------|---------|----------|
| `8310-5` | Body temperature | Vital Signs |
| `8867-4` | Heart rate | Vital Signs |
| `9279-1` | Respiratory rate | Vital Signs |
| `85354-9` | Blood pressure panel | Vital Signs |
| `29463-7` | Body weight | Vital Signs |
| `8302-2` | Body height | Vital Signs |
| `2339-0` | Glucose | Laboratory |
| `2085-9` | HDL Cholesterol | Laboratory |
| `718-7` | Hemoglobin | Laboratory |

### Observation Categories

| Code | Description |
|------|-------------|
| `vital-signs` | Vital signs measurements |
| `laboratory` | Lab test results |
| `imaging` | Imaging results |
| `procedure` | Procedure-related observations |
| `survey` | Assessment tool results |
| `social-history` | Social history observations |

---

## MedicationRequest Resource

The MedicationRequest resource represents an order or request for medication.

### Structure

```json
{
  "resourceType": "MedicationRequest",
  "id": "example",
  "meta": {
    "versionId": "1",
    "lastUpdated": "2025-11-26T10:00:00Z"
  },
  "identifier": [
    {
      "system": "http://hospital.example.org/prescriptions",
      "value": "RX-2025-001"
    }
  ],
  "status": "active",
  "intent": "order",
  "category": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/medicationrequest-category",
          "code": "outpatient",
          "display": "Outpatient"
        }
      ]
    }
  ],
  "medicationCodeableConcept": {
    "coding": [
      {
        "system": "http://www. nlm.nih.gov/research/umls/rxnorm",
        "code": "197361",
        "display": "Amlodipine 5 MG Oral Tablet"
      }
    ]
  },
  "subject": {
    "reference": "Patient/1",
    "display": "John Smith"
  },
  "encounter": {
    "reference": "Encounter/1"
  },
  "authoredOn": "2025-11-26T10:00:00Z",
  "requester": {
    "reference": "Practitioner/1",
    "display": "Dr. Jane Wilson"
  },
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
      "text": "Take one tablet by mouth once daily",
      "timing": {
        "repeat": {
          "frequency": 1,
          "period": 1,
          "periodUnit": "d"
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
          "type": {
            "coding": [
              {
                "system": "http://terminology.hl7. org/CodeSystem/dose-rate-type",
                "code": "ordered",
                "display": "Ordered"
              }
            ]
          },
          "doseQuantity": {
            "value": 1,
            "unit": "tablet",
            "system": "http://terminology.hl7. org/CodeSystem/v3-orderableDrugForm",
            "code": "TAB"
          }
        }
      ]
    }
  ],
  "dispenseRequest": {
    "numberOfRepeatsAllowed": 3,
    "quantity": {
      "value": 30,
      "unit": "tablets"
    },
    "expectedSupplyDuration": {
      "value": 30,
      "unit": "days",
      "system": "http://unitsofmeasure.org",
      "code": "d"
    }
  }
}
```

### MedicationRequest Status

| Status | Description |
|--------|-------------|
| `active` | Currently valid prescription |
| `on-hold` | Temporarily paused |
| `cancelled` | Prescription was cancelled |
| `completed` | All fills completed |
| `stopped` | Medication therapy stopped |
| `draft` | Not yet active |

### Common RxNorm Codes

| Code | Display |
|------|---------|
| `197361` | Amlodipine 5 MG Oral Tablet |
| `314076` | Lisinopril 10 MG Oral Tablet |
| `310965` | Metformin 500 MG Oral Tablet |
| `197381` | Atorvastatin 20 MG Oral Tablet |
| `311995` | Omeprazole 20 MG Delayed Release Oral Capsule |

### Prescription Workflow

```
draft → active → completed
           ↓
      on-hold → active
           ↓
      cancelled/stopped
```

---

## Resource Relationships

FhirSide resources are interconnected:

```
┌─────────────────────────────────────────────────────────────┐
│                         Patient                              │
│                            │                                 │
│        ┌───────────────────┼───────────────────┐            │
│        ▼                   ▼                   ▼            │
│   ┌──────────┐       ┌──────────┐       ┌───────────────┐  │
│   │Encounter │       │Observation│       │MedicationRequest│ │
│   └────┬─────┘       └────┬─────┘       └───────────────┘  │
│        │                  │                                 │
│        └──────────────────┘                                 │
│         (Observations can reference Encounters)             │
└─────────────────────────────────────────────────────────────┘
```

## Next Steps

- [[API Usage Examples]] - See these resources in action
- [[FHIR Concepts]] - Learn more about FHIR fundamentals
- [[Troubleshooting & FAQ]] - Common questions about resources