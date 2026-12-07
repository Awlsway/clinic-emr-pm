# Issue #043: FHIR R4 Encounter Resource Analysis

**Milestone:** MS5 - Visit/Encounter Module  
**Phase:** SDLC Phase 1 - Requirements  
**Created:** 2026-12-06  
**Status:** ✅ Complete  
**Owner:** ANSVK (PM), Claude Code (Developer)

---

## Objective

Analyze the FHIR R4 Encounter resource specification to understand how to map our Visit/Encounter module to FHIR standards. This ensures interoperability with other healthcare systems and compliance with HL7 FHIR R4 specifications.

---

## FHIR R4 Encounter Overview

### What is an Encounter?

From HL7 FHIR R4 specification:

> "An interaction between a patient and healthcare provider(s) for the purpose of providing healthcare service(s) or assessing the health status of a patient."

**Key Concepts:**
- An Encounter is the framework for grouping activities (observations, procedures, etc.)
- Encounters occur in a healthcare setting (ambulatory, emergency, inpatient, etc.)
- Each Encounter has a status lifecycle (planned → arrived → in-progress → finished)
- Encounters reference the Patient and may reference other resources

**FHIR R4 Specification URL:**
https://hl7.org/fhir/R4/encounter.html

---

## FHIR R4 Encounter Resource Structure

### Required Fields (Cardinality 1..1 or 1..*)

| Field | Type | Cardinality | Description | Our Mapping |
|-------|------|-------------|-------------|-------------|
| **status** | code | 1..1 | planned \| arrived \| triaged \| in-progress \| onleave \| finished \| cancelled | visits.status |
| **class** | Coding | 1..1 | Classification of encounter (AMB, EMER, IMP, etc.) | visits.visit_type |

### Core Fields (Cardinality 0..1 or 0..*)

| Field | Type | Cardinality | Description | Our Mapping |
|-------|------|-------------|-------------|-------------|
| **identifier** | Identifier[] | 0..* | Identifier(s) by which encounter is known | visits.id (UUID) |
| **type** | CodeableConcept[] | 0..* | Specific type of encounter | visits.visit_type |
| **serviceType** | CodeableConcept | 0..1 | Specific type of service | NULL (future) |
| **priority** | CodeableConcept | 0..1 | Urgency of encounter | NULL (future) |
| **subject** | Reference(Patient) | 0..1 | The patient present at the encounter | visits.patient_id → Patient |
| **episodeOfCare** | Reference(EpisodeOfCare)[] | 0..* | Episode of care | NULL (future) |
| **basedOn** | Reference(ServiceRequest)[] | 0..* | Service request that initiated encounter | NULL (future) |
| **participant** | BackboneElement[] | 0..* | List of participants involved | visits.created_by → User |
| **appointment** | Reference(Appointment)[] | 0..* | The appointment that scheduled encounter | NULL (future) |
| **period** | Period | 0..1 | Start and end time of encounter | visits.visit_date, visits.completed_at |
| **length** | Duration | 0..1 | Quantity of time the encounter lasted | Auto-calculated |
| **reasonCode** | CodeableConcept[] | 0..* | Coded reason the encounter takes place | soap_notes.chief_complaint |
| **reasonReference** | Reference(Condition \| Procedure \| Observation)[] | 0..* | Reason the encounter takes place (reference) | NULL (future) |
| **diagnosis** | BackboneElement[] | 0..* | The list of diagnosis relevant to encounter | NULL (future, from Assessment) |
| **account** | Reference(Account)[] | 0..* | The set of accounts used for billing | NULL (future, billing) |
| **hospitalization** | BackboneElement | 0..1 | Details about admission to healthcare facility | NULL (outpatient only) |
| **location** | BackboneElement[] | 0..* | List of locations where patient has been | visits.location |
| **serviceProvider** | Reference(Organization) | 0..1 | The organization responsible | NULL (single clinic) |
| **partOf** | Reference(Encounter) | 0..1 | Another encounter this is part of | NULL (future) |

---

## FHIR Encounter Status Codes

### Standard Status Values

FHIR R4 defines these status codes:

| FHIR Status | Description | Our Visit Status Mapping |
|-------------|-------------|--------------------------|
| **planned** | The Encounter has not yet started | Scheduled |
| **arrived** | Patient is present but encounter has not started | Scheduled (arrival time recorded) |
| **triaged** | Patient has been assessed for priority | In-Progress (vitals recorded) |
| **in-progress** | Encounter is currently in progress | In-Progress |
| **onleave** | Encounter has been temporarily suspended | NULL (not supported initially) |
| **finished** | Encounter has ended | Completed |
| **cancelled** | Encounter was cancelled before started | Cancelled |
| **entered-in-error** | Record was created in error | NULL (soft delete instead) |
| **unknown** | Status is not known | NULL (should not occur) |

**Decision for MS5:**
- Support: `planned`, `in-progress`, `finished`, `cancelled`
- Map to our statuses: Scheduled, In-Progress, Completed, Cancelled
- Defer: `arrived`, `triaged`, `onleave`, `entered-in-error`, `unknown`

---

## FHIR Encounter Class Codes

### V3 Code System: ActCode

FHIR uses ActCode vocabulary for Encounter.class:

| Code | Display | Description | Our Visit Type Mapping |
|------|---------|-------------|------------------------|
| **AMB** | ambulatory | Healthcare encounter during which the patient is not admitted | Follow-up, Wellness |
| **EMER** | emergency | Healthcare encounter in emergency department | Emergency |
| **FLD** | field | Healthcare encounter that takes place at location outside facility | NULL (future, home visits) |
| **HH** | home health | Healthcare encounter at patient's home | NULL (future) |
| **IMP** | inpatient encounter | Healthcare encounter during admission to facility | NULL (not supported) |
| **ACUTE** | inpatient acute | Acute inpatient encounter | NULL (not supported) |
| **NONAC** | inpatient non-acute | Non-acute inpatient encounter | NULL (not supported) |
| **OBSENC** | observation encounter | Healthcare encounter in observation unit | NULL (future) |
| **PRENC** | pre-admission | Pre-admission encounter | NULL (future) |
| **SS** | short stay | Short stay encounter | NULL (future) |
| **VR** | virtual | Virtual encounter (telehealth) | NULL (future, telemedicine) |

**Decision for MS5:**
- Primary class: `AMB` (ambulatory) for most visits
- Use `EMER` for Emergency visit type
- Store original visit_type separately for internal categorization
- Defer: Virtual encounters, home visits, observation encounters

---

## FHIR Encounter.participant Structure

### Participant Backbone Element

```json
{
  "type": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/v3-ParticipationType",
          "code": "ATND",
          "display": "attender"
        }
      ]
    }
  ],
  "period": {
    "start": "2024-01-15T09:00:00Z",
    "end": "2024-01-15T09:30:00Z"
  },
  "individual": {
    "reference": "Practitioner/123",
    "display": "Dr. John Smith"
  }
}
```

**Participant Type Codes (V3 ParticipationType):**
- **ATND** - attender (primary doctor/nurse documenting visit)
- **CON** - consultant
- **REF** - referrer
- **ADM** - admitter
- **DIS** - discharger
- **SPRF** - secondary performer
- **PPRF** - primary performer
- **PART** - participation (generic)

**Our Mapping:**
- visits.created_by → participant with type=ATND
- Future: Track multiple participants if needed

---

## FHIR Encounter.period Structure

### Period Data Type

```json
{
  "period": {
    "start": "2024-01-15T09:00:00Z",
    "end": "2024-01-15T09:30:00Z"
  }
}
```

**Our Mapping:**
- `period.start` → visits.visit_date (timestamp when visit started)
- `period.end` → visits.completed_at (timestamp when visit marked completed)
- If visit is In-Progress: period.end is omitted (open-ended)

---

## FHIR Encounter.reasonCode Structure

### CodeableConcept for Chief Complaint

```json
{
  "reasonCode": [
    {
      "coding": [
        {
          "system": "http://snomed.info/sct",
          "code": "386661006",
          "display": "Fever"
        }
      ],
      "text": "Patient complaining of fever for 3 days"
    }
  ]
}
```

**Our Mapping:**
- soap_notes.chief_complaint → reasonCode[0].text (free text)
- Defer SNOMED CT coding to future milestone
- For MS5: Use text-only reasonCode

---

## FHIR Encounter.location Structure

### Location Backbone Element

```json
{
  "location": [
    {
      "location": {
        "reference": "Location/exam-room-1",
        "display": "Exam Room 1"
      },
      "status": "active",
      "period": {
        "start": "2024-01-15T09:00:00Z",
        "end": "2024-01-15T09:30:00Z"
      }
    }
  ]
}
```

**Our Mapping:**
- visits.location (text) → location[0].location.display
- Defer: Location resource references, status tracking

---

## Minimal FHIR R4 Encounter Example

### For Our Visit Module

```json
{
  "resourceType": "Encounter",
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "identifier": [
    {
      "system": "urn:uuid",
      "value": "550e8400-e29b-41d4-a716-446655440000"
    }
  ],
  "status": "in-progress",
  "class": {
    "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode",
    "code": "AMB",
    "display": "ambulatory"
  },
  "type": [
    {
      "text": "Follow-up"
    }
  ],
  "subject": {
    "reference": "Patient/a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "display": "John Doe"
  },
  "participant": [
    {
      "type": [
        {
          "coding": [
            {
              "system": "http://terminology.hl7.org/CodeSystem/v3-ParticipationType",
              "code": "ATND",
              "display": "attender"
            }
          ]
        }
      ],
      "individual": {
        "reference": "Practitioner/doctor-123",
        "display": "Dr. Jane Smith"
      }
    }
  ],
  "period": {
    "start": "2024-01-15T09:00:00Z"
  },
  "reasonCode": [
    {
      "text": "Routine follow-up for hypertension management"
    }
  ],
  "location": [
    {
      "location": {
        "display": "Clinic - Exam Room 2"
      }
    }
  ]
}
```

---

## Mapping Strategy: Visit → FHIR Encounter

### MS5 Phase 1 Mapping (Core Fields)

| Our Field | FHIR Field | Transformation | Required? |
|-----------|------------|----------------|-----------|
| visits.id | identifier[0].value | UUID as string | ✅ Yes |
| visits.status | status | Map: Scheduled→planned, In-Progress→in-progress, Completed→finished, Cancelled→cancelled | ✅ Yes |
| visits.visit_type | class.code | Map: Emergency→EMER, others→AMB | ✅ Yes |
| visits.visit_type | type[0].text | Direct copy | ⚠️ Optional |
| visits.patient_id | subject.reference | "Patient/{uuid}" | ✅ Yes |
| visits.created_by | participant[0].individual | "Practitioner/{user_id}" or display name | ⚠️ Optional |
| visits.visit_date | period.start | ISO 8601 timestamp | ✅ Yes |
| visits.completed_at | period.end | ISO 8601 timestamp (if completed) | ⚠️ Optional |
| soap_notes.chief_complaint | reasonCode[0].text | Direct copy | ⚠️ Optional |
| visits.location | location[0].location.display | Direct copy | ⚠️ Optional |

### MS5 Phase 1 Deferred Fields

**Not Mapped in MS5:**
- serviceType - No service categorization yet
- priority - No priority tracking yet
- episodeOfCare - No episode tracking
- basedOn - No service request system
- appointment - No appointment scheduling
- diagnosis - No coded diagnoses yet
- account - No billing system
- hospitalization - Outpatient only
- serviceProvider - Single clinic only
- partOf - No encounter hierarchy

---

## FHIR Validation Requirements

### Must Validate

1. **status**: Must be one of FHIR-defined codes
2. **class**: Must use ActCode vocabulary
3. **subject**: Must be valid Patient reference
4. **period.start**: Must be valid ISO 8601 timestamp
5. **period.end**: Must be after period.start (if present)

### Should Validate

1. **identifier**: Should use proper system (urn:uuid for UUIDs)
2. **type**: Should be CodeableConcept (we'll use text-only)
3. **reasonCode**: Should be CodeableConcept (we'll use text-only)

---

## Implementation Requirements for MS5

### FHIR Export Function

```go
// In internal/visit/visit.go or internal/fhir/r4/encounter.go
func (v Visit) ToFHIREncounter() (fhir.Encounter, error) {
    // Map Visit to FHIR R4 Encounter resource
    // Return JSON-serializable struct
}
```

**Requirements:**
1. ✅ Map all core fields (identifier, status, class, subject, period)
2. ✅ Include participant if created_by is present
3. ✅ Include reasonCode if chief_complaint is present
4. ✅ Include location if location is present
5. ✅ Validate status codes against FHIR spec
6. ✅ Format timestamps as ISO 8601
7. ✅ Generate proper FHIR JSON structure
8. ✅ Handle nil/empty fields gracefully

### Export Endpoint

```
GET /api/fhir/r4/Encounter/{visit_id}
```

**Response:**
- Status 200: FHIR Encounter JSON
- Status 404: Visit not found
- Status 403: Permission denied (RBAC check)

**Future:**
- GET /api/fhir/r4/Encounter?patient={patient_id} - Search by patient
- GET /api/fhir/r4/Encounter?date=gt2024-01-01 - Search by date

---

## Open Questions for Phase 2 (Analysis)

### FHIR Implementation Questions

1. ✅ **Answered**: Map all FHIR Encounter fields or just required ones?
   - **Decision**: Core fields only for MS5 (identifier, status, class, subject, period, reasonCode)
   - Defer: serviceType, priority, diagnosis, account, hospitalization
   
2. **Pending**: Support Encounter.diagnosis.condition mapping?
   - Requires: Condition resource, coded diagnoses
   - Decide in Phase 2 based on SOAP Assessment structure
   
3. **Pending**: Support Encounter.participant with multiple participants?
   - Currently: Single creator (created_by)
   - Future: Track multiple staff members per visit?
   - Decide in Phase 2 workflow analysis
   
4. **Pending**: Create Practitioner resources for users?
   - Option A: Reference users as Practitioner/{user_id}
   - Option B: Display name only (no resource)
   - Decide in Phase 3 design
   
5. **Pending**: Support FHIR search parameters?
   - Option A: Basic search (_id, patient, date)
   - Option B: Full FHIR search API
   - Decide in Phase 3 based on use cases

---

## Success Criteria

### Must Have (MS5 Core)
- [x] FHIR R4 Encounter specification analyzed
- [x] Mapping strategy documented
- [x] Core fields identified (identifier, status, class, subject, period)
- [x] Status code mapping defined
- [x] Class code mapping defined
- [ ] Export function implemented (Phase 4)
- [ ] FHIR JSON validation working (Phase 5)
- [ ] Export endpoint functional (Phase 4)

### Should Have
- [ ] Search by patient ID
- [ ] Search by date range
- [ ] Proper FHIR error responses

### Won't Have (MS5)
- ❌ Encounter.diagnosis mapping - Future (requires Condition resource)
- ❌ Full FHIR search API - Future (basic search only)
- ❌ Practitioner resource - Future (display name only)
- ❌ SNOMED CT coding - Future (text-only for reasonCode)
- ❌ Episode of care tracking - Future milestone
- ❌ Appointment integration - Future milestone

---

## References

**HL7 FHIR R4 Specifications:**
- Encounter Resource: https://hl7.org/fhir/R4/encounter.html
- Encounter Status Codes: https://hl7.org/fhir/R4/valueset-encounter-status.html
- ActCode (Class): http://terminology.hl7.org/CodeSystem/v3-ActCode
- ParticipationType: http://terminology.hl7.org/CodeSystem/v3-ParticipationType
- FHIR Data Types: https://hl7.org/fhir/R4/datatypes.html
- FHIR Search: https://hl7.org/fhir/R4/search.html

**Existing Implementation:**
- `.pm/issues/#042_MS5_SDLC1_requirements_01_visit-module-overview.md` - Visit requirements
- `internal/fhir/r4/patient.go` - FHIR Patient export (reference implementation)
- `internal/patient/patient.go` - Domain model pattern

**Standards:**
- SNOMED CT: https://www.snomed.org/
- ICD-10: https://www.who.int/standards/classifications/classification-of-diseases

---

## Next Steps

**Phase 2: Analysis**
- Issue #044: Clinical workflow requirements (SOAP notes, vital signs)
- Issue #045: Current state analysis and impact assessment
- Resolve open FHIR questions (diagnosis mapping, multiple participants)

**Phase 3: Design**
- Design FHIR export service architecture
- Design visit-to-encounter transformation logic
- Design FHIR validation approach

---

**Status:** ✅ FHIR R4 Encounter analysis complete  
**Next:** Issue #044 - Clinical Workflow Requirements  
**Created By:** Claude Code (Developer)  
**Reviewed By:** ANSVK (Project Manager)  
**Date:** 2026-12-06
