# Issue #048: MS5 Phase 3 - Service Layer Architecture Design

**Milestone:** MS5 - Visit/Encounter Module  
**Phase:** SDLC Phase 3 - Design  
**Created:** 2026-12-06  
**Status:** ✅ Complete  
**Owner:** ANSVK (PM), Claude Code (Developer)

---

## Objective

Design the service layer architecture for the Visit/Encounter module, including domain models, input structs, service interfaces, validation logic, and business rules. This design follows the patterns established in the Patient module (MS1).

---

## Package Structure

```
internal/
└── visit/
    ├── visit.go           # Domain models, service, validation
    ├── visit_test.go      # Unit tests
    └── postgres/
        └── repository.go  # PostgreSQL repository implementation
```

**Pattern:** Same as `internal/patient/` (domain + service in one file, repository in subfolder)

---

## Domain Models

### File: `internal/visit/visit.go`

### Core Visit Model

```go
package visit

import (
    "context"
    "errors"
    "time"
    
    "github.com/google/uuid"
)

// Visit represents a patient encounter/visit
type Visit struct {
    ID          string    `json:"id"`
    PatientID   string    `json:"patient_id"`
    VisitDate   time.Time `json:"visit_date"`
    VisitType   string    `json:"visit_type"`    // Initial, Follow-up, Emergency, Wellness
    Status      string    `json:"status"`        // Scheduled, In-Progress, Completed, Cancelled
    Location    string    `json:"location,omitempty"`
    CreatedBy   string    `json:"created_by"`    // User UUID who created visit
    CompletedAt *time.Time `json:"completed_at,omitempty"`
    Version     int64     `json:"version"`
    CreatedAt   time.Time `json:"created_at"`
    UpdatedAt   time.Time `json:"updated_at"`
}

// SOAPNotes represents clinical documentation
type SOAPNotes struct {
    ID                       string  `json:"id"`
    VisitID                  string  `json:"visit_id"`
    ChiefComplaint           string  `json:"chief_complaint"`
    Subjective               string  `json:"subjective,omitempty"`
    Objective                string  `json:"objective,omitempty"`
    Assessment               string  `json:"assessment,omitempty"`
    Plan                     string  `json:"plan,omitempty"`
    DocumentedBySubjective   *string `json:"documented_by_subjective,omitempty"`
    DocumentedByObjective    *string `json:"documented_by_objective,omitempty"`
    DocumentedByAssessment   *string `json:"documented_by_assessment,omitempty"`
    DocumentedByPlan         *string `json:"documented_by_plan,omitempty"`
    CreatedAt                time.Time `json:"created_at"`
    UpdatedAt                time.Time `json:"updated_at"`
}

// VitalSigns represents vital signs measurements
type VitalSigns struct {
    ID              string     `json:"id"`
    VisitID         string     `json:"visit_id"`
    BPSystolic      *int       `json:"bp_systolic,omitempty"`
    BPDiastolic     *int       `json:"bp_diastolic,omitempty"`
    HeartRate       *int       `json:"heart_rate,omitempty"`
    RespiratoryRate *int       `json:"respiratory_rate,omitempty"`
    Temperature     *float64   `json:"temperature,omitempty"`
    TemperatureUnit string     `json:"temperature_unit,omitempty"`  // C or F
    SpO2            *int       `json:"spo2,omitempty"`
    Weight          *float64   `json:"weight,omitempty"`
    WeightUnit      string     `json:"weight_unit,omitempty"`       // kg or lb
    Height          *float64   `json:"height,omitempty"`
    HeightUnit      string     `json:"height_unit,omitempty"`       // cm or in
    RecordedBy      string     `json:"recorded_by"`                 // User UUID
    RecordedAt      time.Time  `json:"recorded_at"`
    CreatedAt       time.Time  `json:"created_at"`
    UpdatedAt       time.Time  `json:"updated_at"`
}

// VisitWithDetails is a composite for display (visit + soap + vitals)
type VisitWithDetails struct {
    Visit      Visit       `json:"visit"`
    SOAPNotes  *SOAPNotes  `json:"soap_notes,omitempty"`
    VitalSigns *VitalSigns `json:"vital_signs,omitempty"`
    PatientName string     `json:"patient_name,omitempty"`  // For display
    PatientMRN  string     `json:"patient_mrn,omitempty"`   // For display
}
```

**Design Notes:**
- Nullable fields use pointers (*int, *float64, *time.Time, *string)
- JSON tags with omitempty for optional fields
- PatientName/MRN in composite struct (not in Visit itself - avoid duplication)
- Follows Patient module pattern exactly

---

## Input Structs

```go
// VisitInput represents user input for creating/updating a visit
type VisitInput struct {
    PatientID string
    VisitType string
    Status    string
    Location  string
}

// SOAPNotesInput represents user input for SOAP notes
type SOAPNotesInput struct {
    ChiefComplaint string
    Subjective     string
    Objective      string
    Assessment     string
    Plan           string
}

// VitalSignsInput represents user input for vitals
type VitalSignsInput struct {
    BPSystolic      *int
    BPDiastolic     *int
    HeartRate       *int
    RespiratoryRate *int
    Temperature     *float64
    TemperatureUnit string
    SpO2            *int
    Weight          *float64
    WeightUnit      string
    Height          *float64
    HeightUnit      string
}

// VisitQuery represents search/filter parameters
type VisitQuery struct {
    PatientID       string    // Filter by patient
    Status          string    // Filter by status
    VisitType       string    // Filter by type
    FromDate        time.Time // Date range start
    ToDate          time.Time // Date range end
    ChiefComplaint  string    // Search in chief complaint
    Page            int       // Pagination
}
```

**Design Pattern:**
- Input structs separate from domain models (like Patient module)
- No ID, version, timestamps in input (generated/managed by system)
- Pointers for nullable numeric vitals (distinguish 0 from NULL)

---

## Pagination & Results

```go
const PageSize = 25  // Same as patient module

// VisitPage represents paginated visit results
type VisitPage struct {
    Visits []VisitWithDetails
    Total  int
    Number int  // Current page number
}
```

---

## Validation Errors

```go
// ValidationError represents field-specific validation errors
type ValidationError map[string]string

func (e ValidationError) Error() string {
    return "please correct the highlighted fields"
}
```

**Pattern:** Same as Patient module (map of field → error message)

---

## Domain Errors

```go
var (
    ErrNotFound      = errors.New("visit not found")
    ErrChanged       = errors.New("this visit was changed by someone else; reload before saving")
    ErrInvalidStatus = errors.New("invalid status transition")
    ErrVisitClosed   = errors.New("cannot modify a completed or cancelled visit")
)
```

**New Errors:**
- ErrInvalidStatus - For state machine violations
- ErrVisitClosed - For attempts to modify closed visits

---

## Repository Interface

```go
// Repository defines persistence operations for visits
type Repository interface {
    // Visit CRUD
    CreateVisit(ctx context.Context, v Visit) (Visit, error)
    UpdateVisit(ctx context.Context, v Visit, expectedVersion int64) (Visit, error)
    GetVisit(ctx context.Context, id string) (Visit, error)
    ListVisits(ctx context.Context, q VisitQuery) (VisitPage, error)
    GetVisitWithDetails(ctx context.Context, id string) (VisitWithDetails, error)
    
    // SOAP Notes operations
    CreateSOAPNotes(ctx context.Context, s SOAPNotes) (SOAPNotes, error)
    UpdateSOAPNotes(ctx context.Context, s SOAPNotes) (SOAPNotes, error)
    GetSOAPNotes(ctx context.Context, visitID string) (SOAPNotes, error)
    
    // Vital Signs operations
    CreateVitalSigns(ctx context.Context, vs VitalSigns) (VitalSigns, error)
    UpdateVitalSigns(ctx context.Context, vs VitalSigns) (VitalSigns, error)
    GetVitalSigns(ctx context.Context, visitID string) (VitalSigns, error)
}
```

**Design Decisions:**
- Separate methods for Visit, SOAPNotes, VitalSigns
- GetVisitWithDetails for complete view (joins all 3 tables)
- No Delete methods (soft delete via status = Cancelled, or audit trail only)
- Context-first pattern (like Patient module)

---

## Service Layer

```go
// Service coordinates visit operations
type Service struct {
    repo Repository
}

func NewService(repo Repository) *Service {
    return &Service{repo: repo}
}
```

### Visit Service Methods

```go
// CreateVisit creates a new visit
func (s *Service) CreateVisit(ctx context.Context, in VisitInput, createdBy uuid.UUID) (Visit, error) {
    // 1. Validate input
    v, err := validateVisitInput(in, time.Now())
    if err != nil {
        return Visit{}, err
    }
    
    // 2. Set system fields
    v.ID = newID()
    v.CreatedBy = createdBy.String()
    v.VisitDate = time.Now()  // Or from input if scheduled
    v.Status = "In-Progress"  // Or from input
    
    // 3. Persist
    return s.repo.CreateVisit(ctx, v)
}

// GetVisit retrieves a visit by ID
func (s *Service) GetVisit(ctx context.Context, id string) (Visit, error) {
    if !ValidID(id) {
        return Visit{}, ErrNotFound
    }
    return s.repo.GetVisit(ctx, id)
}

// GetVisitWithDetails retrieves complete visit (visit + soap + vitals)
func (s *Service) GetVisitWithDetails(ctx context.Context, id string) (VisitWithDetails, error) {
    if !ValidID(id) {
        return VisitWithDetails{}, ErrNotFound
    }
    return s.repo.GetVisitWithDetails(ctx, id)
}

// UpdateVisit updates visit metadata (not SOAP/vitals)
func (s *Service) UpdateVisit(ctx context.Context, id string, version int64, in VisitInput) (Visit, error) {
    // 1. Validate ID and version
    if !ValidID(id) {
        return Visit{}, ErrNotFound
    }
    if version < 1 {
        return Visit{}, ValidationError{"version": "Reload the visit before saving."}
    }
    
    // 2. Get current visit (check status)
    current, err := s.repo.GetVisit(ctx, id)
    if err != nil {
        return Visit{}, err
    }
    
    // 3. Check if visit is closed
    if current.Status == "Completed" || current.Status == "Cancelled" {
        return Visit{}, ErrVisitClosed
    }
    
    // 4. Validate input
    v, err := validateVisitInput(in, time.Now())
    if err != nil {
        return Visit{}, err
    }
    
    // 5. Validate status transition
    if in.Status != current.Status {
        if err := validateStatusTransition(current.Status, in.Status); err != nil {
            return Visit{}, err
        }
    }
    
    // 6. Set ID and persist
    v.ID = id
    return s.repo.UpdateVisit(ctx, v, version)
}

// CompleteVisit marks a visit as completed (Execute operation)
func (s *Service) CompleteVisit(ctx context.Context, id string, version int64) (Visit, error) {
    current, err := s.repo.GetVisit(ctx, id)
    if err != nil {
        return Visit{}, err
    }
    
    if current.Status == "Completed" {
        return current, nil  // Already completed, idempotent
    }
    
    if current.Status == "Cancelled" {
        return Visit{}, errors.New("cannot complete a cancelled visit")
    }
    
    // Validate status transition
    if err := validateStatusTransition(current.Status, "Completed"); err != nil {
        return Visit{}, err
    }
    
    // Update status and set completed_at
    current.Status = "Completed"
    now := time.Now()
    current.CompletedAt = &now
    
    return s.repo.UpdateVisit(ctx, current, version)
}

// ReopenVisit reopens a completed visit (Execute operation, Admin/Doctor only)
func (s *Service) ReopenVisit(ctx context.Context, id string, version int64) (Visit, error) {
    current, err := s.repo.GetVisit(ctx, id)
    if err != nil {
        return Visit{}, err
    }
    
    if current.Status != "Completed" {
        return Visit{}, errors.New("only completed visits can be reopened")
    }
    
    // Change status back to In-Progress, clear completed_at
    current.Status = "In-Progress"
    current.CompletedAt = nil
    
    return s.repo.UpdateVisit(ctx, current, version)
}

// ListVisits returns paginated visits
func (s *Service) ListVisits(ctx context.Context, q VisitQuery) (VisitPage, error) {
    // Validate query parameters
    if q.Page < 1 {
        q.Page = 1
    }
    if q.Page > 100000 {
        return VisitPage{}, ValidationError{"page": "Page number is too large."}
    }
    
    // Validate date range
    if !q.FromDate.IsZero() && !q.ToDate.IsZero() && q.ToDate.Before(q.FromDate) {
        return VisitPage{}, ValidationError{"date_range": "End date must be after start date."}
    }
    
    return s.repo.ListVisits(ctx, q)
}
```

### SOAP Notes Service Methods

```go
// CreateSOAPNotes creates SOAP notes for a visit
func (s *Service) CreateSOAPNotes(ctx context.Context, visitID string, in SOAPNotesInput, documentedBy uuid.UUID) (SOAPNotes, error) {
    // 1. Validate visit exists and is not closed
    visit, err := s.repo.GetVisit(ctx, visitID)
    if err != nil {
        return SOAPNotes{}, err
    }
    if visit.Status == "Completed" || visit.Status == "Cancelled" {
        return SOAPNotes{}, ErrVisitClosed
    }
    
    // 2. Validate SOAP input
    soap, err := validateSOAPNotesInput(in)
    if err != nil {
        return SOAPNotes{}, err
    }
    
    // 3. Set system fields
    soap.ID = newID()
    soap.VisitID = visitID
    
    // Set documented_by for each section that has content
    docBy := documentedBy.String()
    if soap.Subjective != "" {
        soap.DocumentedBySubjective = &docBy
    }
    if soap.Objective != "" {
        soap.DocumentedByObjective = &docBy
    }
    if soap.Assessment != "" {
        soap.DocumentedByAssessment = &docBy
    }
    if soap.Plan != "" {
        soap.DocumentedByPlan = &docBy
    }
    
    return s.repo.CreateSOAPNotes(ctx, soap)
}

// UpdateSOAPNotes updates SOAP notes (partial updates allowed)
func (s *Service) UpdateSOAPNotes(ctx context.Context, visitID string, in SOAPNotesInput, documentedBy uuid.UUID) (SOAPNotes, error) {
    // 1. Validate visit is not closed
    visit, err := s.repo.GetVisit(ctx, visitID)
    if err != nil {
        return SOAPNotes{}, err
    }
    if visit.Status == "Completed" || visit.Status == "Cancelled" {
        // Allow updates if visit is reopened, but check in handler
        return SOAPNotes{}, ErrVisitClosed
    }
    
    // 2. Get existing SOAP notes
    existing, err := s.repo.GetSOAPNotes(ctx, visitID)
    if err != nil {
        // If not found, create new
        return s.CreateSOAPNotes(ctx, visitID, in, documentedBy)
    }
    
    // 3. Validate input
    soap, err := validateSOAPNotesInput(in)
    if err != nil {
        return SOAPNotes{}, err
    }
    
    // 4. Merge with existing (keep ID, visitID)
    soap.ID = existing.ID
    soap.VisitID = visitID
    
    // Update documented_by for changed sections
    docBy := documentedBy.String()
    if in.Subjective != "" && in.Subjective != existing.Subjective {
        soap.DocumentedBySubjective = &docBy
    } else {
        soap.DocumentedBySubjective = existing.DocumentedBySubjective
    }
    if in.Objective != "" && in.Objective != existing.Objective {
        soap.DocumentedByObjective = &docBy
    } else {
        soap.DocumentedByObjective = existing.DocumentedByObjective
    }
    if in.Assessment != "" && in.Assessment != existing.Assessment {
        soap.DocumentedByAssessment = &docBy
    } else {
        soap.DocumentedByAssessment = existing.DocumentedByAssessment
    }
    if in.Plan != "" && in.Plan != existing.Plan {
        soap.DocumentedByPlan = &docBy
    } else {
        soap.DocumentedByPlan = existing.DocumentedByPlan
    }
    
    return s.repo.UpdateSOAPNotes(ctx, soap)
}

// GetSOAPNotes retrieves SOAP notes for a visit
func (s *Service) GetSOAPNotes(ctx context.Context, visitID string) (SOAPNotes, error) {
    if !ValidID(visitID) {
        return SOAPNotes{}, ErrNotFound
    }
    return s.repo.GetSOAPNotes(ctx, visitID)
}
```

### Vital Signs Service Methods

```go
// CreateVitalSigns records vital signs for a visit
func (s *Service) CreateVitalSigns(ctx context.Context, visitID string, in VitalSignsInput, recordedBy uuid.UUID) (VitalSigns, error) {
    // 1. Validate visit exists
    _, err := s.repo.GetVisit(ctx, visitID)
    if err != nil {
        return VitalSigns{}, err
    }
    
    // 2. Validate vitals input
    vs, err := validateVitalSignsInput(in)
    if err != nil {
        return VitalSigns{}, err
    }
    
    // 3. Set system fields
    vs.ID = newID()
    vs.VisitID = visitID
    vs.RecordedBy = recordedBy.String()
    vs.RecordedAt = time.Now()
    
    return s.repo.CreateVitalSigns(ctx, vs)
}

// UpdateVitalSigns updates vital signs
func (s *Service) UpdateVitalSigns(ctx context.Context, visitID string, in VitalSignsInput, recordedBy uuid.UUID) (VitalSigns, error) {
    // 1. Get existing vitals
    existing, err := s.repo.GetVitalSigns(ctx, visitID)
    if err != nil {
        // If not found, create new
        return s.CreateVitalSigns(ctx, visitID, in, recordedBy)
    }
    
    // 2. Validate input
    vs, err := validateVitalSignsInput(in)
    if err != nil {
        return VitalSigns{}, err
    }
    
    // 3. Keep ID and visitID
    vs.ID = existing.ID
    vs.VisitID = visitID
    vs.RecordedBy = recordedBy.String()
    vs.RecordedAt = time.Now()
    
    return s.repo.UpdateVitalSigns(ctx, vs)
}

// GetVitalSigns retrieves vital signs for a visit
func (s *Service) GetVitalSigns(ctx context.Context, visitID string) (VitalSigns, error) {
    if !ValidID(visitID) {
        return VitalSigns{}, ErrNotFound
    }
    return s.repo.GetVitalSigns(ctx, visitID)
}

// CalculateBMI calculates BMI from vitals (utility function)
func CalculateBMI(vs VitalSigns) *float64 {
    if vs.Weight == nil || vs.Height == nil {
        return nil
    }
    
    weight := *vs.Weight
    height := *vs.Height
    
    // Convert to metric if needed
    if vs.WeightUnit == "lb" {
        weight = weight * 0.453592  // lb to kg
    }
    if vs.HeightUnit == "in" {
        height = height * 2.54  // inches to cm
    }
    
    // BMI = weight(kg) / (height(m))^2
    heightM := height / 100.0  // cm to m
    if heightM <= 0 {
        return nil
    }
    
    bmi := weight / (heightM * heightM)
    return &bmi
}
```

---

## Validation Functions

### Visit Validation

```go
func validateVisitInput(in VisitInput, now time.Time) (Visit, error) {
    v := Visit{
        PatientID: strings.TrimSpace(in.PatientID),
        VisitType: strings.TrimSpace(in.VisitType),
        Status:    strings.TrimSpace(in.Status),
        Location:  strings.TrimSpace(in.Location),
    }
    
    e := ValidationError{}
    
    // Validate patient_id
    if !ValidID(v.PatientID) {
        e["patient_id"] = "Invalid patient ID."
    }
    
    // Validate visit_type
    validTypes := []string{"Initial", "Follow-up", "Emergency", "Wellness"}
    if !contains(validTypes, v.VisitType) {
        e["visit_type"] = "Choose one of: Initial, Follow-up, Emergency, Wellness."
    }
    
    // Validate status
    validStatuses := []string{"Scheduled", "In-Progress", "Completed", "Cancelled"}
    if !contains(validStatuses, v.Status) {
        e["status"] = "Choose one of: Scheduled, In-Progress, Completed, Cancelled."
    }
    
    // Validate location length
    if utf8.RuneCountInString(v.Location) > 500 {
        e["location"] = "Location must be 500 characters or fewer."
    }
    
    if len(e) > 0 {
        return Visit{}, e
    }
    return v, nil
}

func validateStatusTransition(current, next string) error {
    // State machine rules
    allowed := map[string][]string{
        "Scheduled":   {"In-Progress", "Cancelled"},
        "In-Progress": {"Completed", "Cancelled"},
        "Completed":   {},  // No transitions from Completed (use ReopenVisit)
        "Cancelled":   {},  // No transitions from Cancelled
    }
    
    validNext, ok := allowed[current]
    if !ok {
        return ErrInvalidStatus
    }
    
    if !contains(validNext, next) {
        return ErrInvalidStatus
    }
    
    return nil
}
```

### SOAP Notes Validation

```go
func validateSOAPNotesInput(in SOAPNotesInput) (SOAPNotes, error) {
    s := SOAPNotes{
        ChiefComplaint: strings.TrimSpace(in.ChiefComplaint),
        Subjective:     strings.TrimSpace(in.Subjective),
        Objective:      strings.TrimSpace(in.Objective),
        Assessment:     strings.TrimSpace(in.Assessment),
        Plan:           strings.TrimSpace(in.Plan),
    }
    
    e := ValidationError{}
    
    // Chief complaint required, max 500 chars
    if s.ChiefComplaint == "" {
        e["chief_complaint"] = "Enter the chief complaint."
    } else if utf8.RuneCountInString(s.ChiefComplaint) > 500 {
        e["chief_complaint"] = "Chief complaint must be 500 characters or fewer."
    }
    
    // UTF-8 validation for all fields
    for field, value := range map[string]string{
        "chief_complaint": s.ChiefComplaint,
        "subjective":      s.Subjective,
        "objective":       s.Objective,
        "assessment":      s.Assessment,
        "plan":            s.Plan,
    } {
        if !utf8.ValidString(value) {
            e[field] = "Use valid Unicode text."
        }
        // Check for control characters (except newlines, tabs)
        for _, r := range value {
            if unicode.IsControl(r) && r != '\n' && r != '\r' && r != '\t' {
                e[field] = "Control characters are not allowed."
                break
            }
        }
    }
    
    if len(e) > 0 {
        return SOAPNotes{}, e
    }
    return s, nil
}
```

### Vital Signs Validation

```go
func validateVitalSignsInput(in VitalSignsInput) (VitalSigns, error) {
    vs := VitalSigns{
        BPSystolic:      in.BPSystolic,
        BPDiastolic:     in.BPDiastolic,
        HeartRate:       in.HeartRate,
        RespiratoryRate: in.RespiratoryRate,
        Temperature:     in.Temperature,
        TemperatureUnit: in.TemperatureUnit,
        SpO2:            in.SpO2,
        Weight:          in.Weight,
        WeightUnit:      in.WeightUnit,
        Height:          in.Height,
        HeightUnit:      in.HeightUnit,
    }
    
    e := ValidationError{}
    
    // At least one vital must be present
    hasAnyVital := vs.BPSystolic != nil || vs.BPDiastolic != nil || 
                   vs.HeartRate != nil || vs.RespiratoryRate != nil ||
                   vs.Temperature != nil || vs.SpO2 != nil ||
                   vs.Weight != nil || vs.Height != nil
    
    if !hasAnyVital {
        e["vitals"] = "Record at least one vital sign."
        return VitalSigns{}, e
    }
    
    // Validate ranges
    if vs.BPSystolic != nil && (*vs.BPSystolic < 50 || *vs.BPSystolic > 250) {
        e["bp_systolic"] = "Systolic BP must be between 50 and 250 mmHg."
    }
    if vs.BPDiastolic != nil && (*vs.BPDiastolic < 30 || *vs.BPDiastolic > 150) {
        e["bp_diastolic"] = "Diastolic BP must be between 30 and 150 mmHg."
    }
    if vs.HeartRate != nil && (*vs.HeartRate < 30 || *vs.HeartRate > 250) {
        e["heart_rate"] = "Heart rate must be between 30 and 250 bpm."
    }
    if vs.RespiratoryRate != nil && (*vs.RespiratoryRate < 5 || *vs.RespiratoryRate > 60) {
        e["respiratory_rate"] = "Respiratory rate must be between 5 and 60 breaths/min."
    }
    if vs.Temperature != nil && (*vs.Temperature < 30.0 || *vs.Temperature > 45.0) {
        e["temperature"] = "Temperature must be between 30.0 and 45.0 degrees."
    }
    if vs.SpO2 != nil && (*vs.SpO2 < 50 || *vs.SpO2 > 100) {
        e["spo2"] = "SpO2 must be between 50 and 100%."
    }
    if vs.Weight != nil && (*vs.Weight < 1.0 || *vs.Weight > 500.0) {
        e["weight"] = "Weight must be between 1.0 and 500.0."
    }
    if vs.Height != nil && (*vs.Height < 30.0 || *vs.Height > 250.0) {
        e["height"] = "Height must be between 30.0 and 250.0."
    }
    
    // Validate units
    if vs.TemperatureUnit != "" && vs.TemperatureUnit != "C" && vs.TemperatureUnit != "F" {
        e["temperature_unit"] = "Temperature unit must be C or F."
    }
    if vs.WeightUnit != "" && vs.WeightUnit != "kg" && vs.WeightUnit != "lb" {
        e["weight_unit"] = "Weight unit must be kg or lb."
    }
    if vs.HeightUnit != "" && vs.HeightUnit != "cm" && vs.HeightUnit != "in" {
        e["height_unit"] = "Height unit must be cm or in."
    }
    
    if len(e) > 0 {
        return VitalSigns{}, e
    }
    return vs, nil
}
```

---

## Utility Functions

```go
// newID generates a UUID v4
func newID() string {
    return uuid.New().String()
}

// ValidID validates a UUID string
func ValidID(id string) bool {
    _, err := uuid.Parse(id)
    return err == nil
}

// contains checks if slice contains string
func contains(slice []string, item string) bool {
    for _, s := range slice {
        if s == item {
            return true
        }
    }
    return false
}
```

---

## Business Rules Summary

### Visit State Machine

```
Scheduled ──┬──> In-Progress ──┬──> Completed
            │                  │
            └──> Cancelled     └──> Cancelled

Completed: Can be reopened (Execute permission required)
Cancelled: Terminal state (no transitions)
```

**Rules:**
1. New visits default to "In-Progress" (or "Scheduled" if future)
2. Only Admin/Doctor can reopen Completed visits
3. Cannot modify Completed or Cancelled visits (except reopen)
4. Status transitions validated by state machine

### SOAP Notes Rules

1. Chief complaint required (max 500 chars)
2. Other sections optional (unlimited length)
3. Track who documented each section (supports multi-role)
4. Can update SOAP notes if visit is In-Progress
5. Cannot update if visit is Completed (unless reopened)

### Vital Signs Rules

1. At least one vital sign required to save
2. All vitals optional (partial vitals allowed)
3. Numeric range validation (database CHECK constraints)
4. Unit conversion handled in application (display BMI)
5. Flag abnormal values in UI (warnings, not errors)

### Permissions

- **Create**: Receptionist, Nurse, Doctor, Admin, Peer Counselor (assigned)
- **Read**: All roles
- **Update**: Nurse, Doctor, Admin, Peer Counselor (assigned)
- **Delete**: Doctor, Admin only (soft delete via Cancelled status)
- **Execute** (Complete/Reopen): Doctor, Admin only

---

## Error Handling Strategy

### Domain Errors
```go
ErrNotFound      -> HTTP 404
ErrChanged       -> HTTP 409 (conflict)
ErrInvalidStatus -> HTTP 422 (unprocessable)
ErrVisitClosed   -> HTTP 422 (unprocessable)
```

### Validation Errors
```go
ValidationError -> HTTP 422 (unprocessable)
                   Re-render form with inline errors
```

### Repository Errors
```go
sql.ErrNoRows      -> Convert to ErrNotFound
context.Canceled   -> HTTP 408 (request timeout)
Other DB errors    -> HTTP 500 (internal server error)
```

---

## Testing Strategy

### Unit Tests (visit_test.go)

**Validation Tests:**
```go
func TestValidateVisitInput(t *testing.T) { /* ... */ }
func TestValidateStatusTransition(t *testing.T) { /* ... */ }
func TestValidateSOAPNotesInput(t *testing.T) { /* ... */ }
func TestValidateVitalSignsInput(t *testing.T) { /* ... */ }
```

**Service Tests:**
```go
func TestCreateVisit(t *testing.T) { /* ... */ }
func TestUpdateVisit_OptimisticLocking(t *testing.T) { /* ... */ }
func TestCompleteVisit(t *testing.T) { /* ... */ }
func TestReopenVisit(t *testing.T) { /* ... */ }
func TestUpdateVisit_ClosedVisit(t *testing.T) { /* ... */ }
func TestStatusTransition_Invalid(t *testing.T) { /* ... */ }
```

**Utility Tests:**
```go
func TestCalculateBMI(t *testing.T) { /* ... */ }
func TestValidID(t *testing.T) { /* ... */ }
```

**Estimated:** 40-50 unit tests

---

## Success Criteria

- [x] Domain models designed (Visit, SOAPNotes, VitalSigns)
- [x] Input structs defined (separate from domain models)
- [x] Service interface designed with all methods
- [x] Validation logic specified (Visit, SOAP, Vitals)
- [x] Business rules documented (state machine, permissions)
- [x] Error handling strategy defined
- [x] Testing strategy outlined
- [ ] Implementation complete (Phase 4)
- [ ] All unit tests passing (Phase 5)

---

## Next Steps

**Phase 3 Continuation:**
- Issue #049: API Endpoints Specification (20 routes)
- Issue #050: UI/UX Design (wireframes, workflows)

**Phase 4 (Implementation):**
- Implement visit.go (domain + service layer)
- Implement postgres/repository.go
- Write unit tests (40-50 tests)

---

## References

**Pattern Sources:**
- `internal/patient/patient.go` - Domain model and service patterns
- `.pm/issues/#045_MS5_SDLC2_analysis_01_current-state-impact.md` - Architecture analysis
- `.pm/issues/#047_MS5_SDLC3_design_01_database-schema.md` - Database schema

**Standards:**
- Go 1.27+ best practices
- Clean architecture principles
- Repository pattern
- Domain-driven design

---

**Status:** ✅ Service layer architecture design complete  
**Next:** Issue #049 - API Endpoints Specification  
**Created By:** Claude Code (Developer)  
**Reviewed By:** ANSVK (Project Manager)  
**Date:** 2026-12-06
