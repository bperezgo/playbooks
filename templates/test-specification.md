# Test Specification Template (Go)

Copy this template when specifying tests for a new task.

---

## Test Specification: [ISSUE_ID] - [TITLE]

**Created**: [DATE]
**Author**: [NAME]
**Status**: Draft | In Review | Approved

---

## Overview

| Metric | Target |
|--------|--------|
| Unit Test Coverage | > 80% |
| Integration Test Coverage | Critical paths |
| Benchmark Requirements | [If applicable] |

---

## Unit Tests

### Package: `internal/feature`

#### Test File: `service_test.go`

##### TestService_Process

**Type**: Table-driven test
**Function Under Test**: `(*service).Process`

| Test Case | Input | Expected Output | Expected Error |
|-----------|-------|-----------------|----------------|
| Valid request | `Request{ID: "123"}` | `Response{Success: true}` | `nil` |
| Empty ID | `Request{ID: ""}` | - | `ErrInvalidRequest` |
| Not found | `Request{ID: "missing"}` | - | `ErrNotFound` |
| Timeout | `Request{ID: "slow"}` | - | `context.DeadlineExceeded` |

**Test Structure**:
```go
func TestService_Process(t *testing.T) {
    tests := []struct {
        name      string
        setupMock func(*mockRepository)
        input     Request
        want      Response
        wantErr   error
    }{
        // Test cases here
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            mock := &mockRepository{}
            if tt.setupMock != nil {
                tt.setupMock(mock)
            }

            svc := NewService(Config{}, mock)
            got, err := svc.Process(context.Background(), tt.input)

            if !errors.Is(err, tt.wantErr) {
                t.Errorf("error = %v, wantErr %v", err, tt.wantErr)
                return
            }

            if tt.wantErr == nil && !reflect.DeepEqual(got, tt.want) {
                t.Errorf("got = %v, want %v", got, tt.want)
            }
        })
    }
}
```

---

##### TestService_Validate

**Type**: Table-driven test
**Function Under Test**: `(*service).validate`

| Test Case | Input | Expected Error |
|-----------|-------|----------------|
| Valid request | `Request{ID: "abc", Data: []byte("data")}` | `nil` |
| Empty ID | `Request{ID: ""}` | `ErrEmptyID` |
| Nil data | `Request{ID: "abc", Data: nil}` | `ErrNilData` |
| Data too large | `Request{ID: "abc", Data: make([]byte, 10001)}` | `ErrDataTooLarge` |

---

#### Test File: `handler_test.go`

##### TestHandler_Handle

**Type**: HTTP handler test
**Function Under Test**: `(*Handler).Handle`

| Test Case | Request | Expected Status | Expected Body |
|-----------|---------|-----------------|---------------|
| Valid POST | `POST /feature {"id":"123"}` | 200 | `{"success":true}` |
| Invalid JSON | `POST /feature {invalid}` | 400 | `{"error":"invalid json"}` |
| Method not allowed | `GET /feature` | 405 | - |
| Service error | `POST /feature {"id":"error"}` | 500 | `{"error":"internal"}` |

**Test Structure**:
```go
func TestHandler_Handle(t *testing.T) {
    tests := []struct {
        name           string
        method         string
        body           string
        setupService   func(*mockService)
        wantStatus     int
        wantBody       string
    }{
        // Test cases here
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            mock := &mockService{}
            if tt.setupService != nil {
                tt.setupService(mock)
            }

            handler := NewHandler(mock)

            req := httptest.NewRequest(tt.method, "/feature", strings.NewReader(tt.body))
            req.Header.Set("Content-Type", "application/json")
            rec := httptest.NewRecorder()

            handler.Handle(rec, req)

            if rec.Code != tt.wantStatus {
                t.Errorf("status = %d, want %d", rec.Code, tt.wantStatus)
            }

            if tt.wantBody != "" && strings.TrimSpace(rec.Body.String()) != tt.wantBody {
                t.Errorf("body = %s, want %s", rec.Body.String(), tt.wantBody)
            }
        })
    }
}
```

---

## Integration Tests

### Test File: `integration_test.go`

**Build Tag**: `//go:build integration`

#### TestFeature_EndToEnd

**Scope**: HTTP Request → Handler → Service → Repository → Database

**Setup**:
```go
func TestMain(m *testing.M) {
    // Setup test database
    testDB = setupTestDB()

    code := m.Run()

    // Cleanup
    testDB.Close()
    os.Exit(code)
}
```

**Test Cases**:

| Test Case | Setup | Action | Verification |
|-----------|-------|--------|--------------|
| Create and retrieve | Empty DB | Create entity, then retrieve | Entity matches |
| Update existing | Seed with entity | Update entity | Changes persisted |
| Delete | Seed with entity | Delete entity | 404 on retrieve |
| Concurrent access | Seed data | 10 concurrent requests | All succeed, data consistent |

**Test Structure**:
```go
//go:build integration

package feature_test

func TestFeature_EndToEnd(t *testing.T) {
    t.Run("create and retrieve", func(t *testing.T) {
        t.Cleanup(func() {
            testDB.Exec("TRUNCATE features CASCADE")
        })

        // Create
        resp := httpPost(t, "/api/v1/feature", `{"name":"test"}`)
        assertStatus(t, resp, 201)

        var created Response
        json.NewDecoder(resp.Body).Decode(&created)

        // Retrieve
        resp = httpGet(t, "/api/v1/feature/"+created.ID)
        assertStatus(t, resp, 200)

        var retrieved Response
        json.NewDecoder(resp.Body).Decode(&retrieved)

        if retrieved.Name != "test" {
            t.Errorf("name = %s, want test", retrieved.Name)
        }
    })
}
```

---

## Stress/Load Tests

### Test File: `benchmark_test.go`

#### BenchmarkService_Process

**Purpose**: Verify processing meets latency requirements

**Target**: p99 < 10ms for single operation

```go
func BenchmarkService_Process(b *testing.B) {
    svc := setupBenchService()
    req := Request{ID: "bench", Data: []byte("test")}

    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        svc.Process(context.Background(), req)
    }
}
```

---

#### BenchmarkService_ProcessParallel

**Purpose**: Verify concurrent processing performance

**Target**: Throughput > 10,000 ops/sec

```go
func BenchmarkService_ProcessParallel(b *testing.B) {
    svc := setupBenchService()
    req := Request{ID: "bench", Data: []byte("test")}

    b.RunParallel(func(pb *testing.PB) {
        for pb.Next() {
            svc.Process(context.Background(), req)
        }
    })
}
```

---

#### BenchmarkHandler_Handle

**Purpose**: Verify HTTP handler overhead

**Target**: < 1ms overhead beyond service processing

```go
func BenchmarkHandler_Handle(b *testing.B) {
    handler := setupBenchHandler()
    body := []byte(`{"id":"bench"}`)

    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        req := httptest.NewRequest("POST", "/feature", bytes.NewReader(body))
        rec := httptest.NewRecorder()
        handler.Handle(rec, req)
    }
}
```

---

## Mocks

### mockRepository

**File**: `mocks_test.go`

```go
type mockRepository struct {
    GetFunc    func(ctx context.Context, id string) (*Entity, error)
    SaveFunc   func(ctx context.Context, entity *Entity) error
    DeleteFunc func(ctx context.Context, id string) error
}

func (m *mockRepository) Get(ctx context.Context, id string) (*Entity, error) {
    if m.GetFunc != nil {
        return m.GetFunc(ctx, id)
    }
    return nil, nil
}

func (m *mockRepository) Save(ctx context.Context, entity *Entity) error {
    if m.SaveFunc != nil {
        return m.SaveFunc(ctx, entity)
    }
    return nil
}

func (m *mockRepository) Delete(ctx context.Context, id string) error {
    if m.DeleteFunc != nil {
        return m.DeleteFunc(ctx, id)
    }
    return nil
}
```

---

### mockService

**File**: `mocks_test.go`

```go
type mockService struct {
    ProcessFunc func(ctx context.Context, req Request) (Response, error)
}

func (m *mockService) Process(ctx context.Context, req Request) (Response, error) {
    if m.ProcessFunc != nil {
        return m.ProcessFunc(ctx, req)
    }
    return Response{}, nil
}
```

---

## Test Helpers

### helpers_test.go

```go
package feature_test

import (
    "net/http"
    "net/http/httptest"
    "testing"
)

// assertStatus fails the test if status doesn't match
func assertStatus(t *testing.T, resp *http.Response, want int) {
    t.Helper()
    if resp.StatusCode != want {
        t.Errorf("status = %d, want %d", resp.StatusCode, want)
    }
}

// httpGet performs a test HTTP GET request
func httpGet(t *testing.T, path string) *http.Response {
    t.Helper()
    req := httptest.NewRequest("GET", path, nil)
    rec := httptest.NewRecorder()
    testRouter.ServeHTTP(rec, req)
    return rec.Result()
}

// httpPost performs a test HTTP POST request
func httpPost(t *testing.T, path, body string) *http.Response {
    t.Helper()
    req := httptest.NewRequest("POST", path, strings.NewReader(body))
    req.Header.Set("Content-Type", "application/json")
    rec := httptest.NewRecorder()
    testRouter.ServeHTTP(rec, req)
    return rec.Result()
}

// mustParseJSON parses JSON or fails the test
func mustParseJSON[T any](t *testing.T, data []byte) T {
    t.Helper()
    var result T
    if err := json.Unmarshal(data, &result); err != nil {
        t.Fatalf("failed to parse JSON: %v", err)
    }
    return result
}
```

---

## Test Data / Fixtures

### fixtures_test.go

```go
package feature_test

// Test entities
var (
    validEntity = &Entity{
        ID:        "test-123",
        Name:      "Test Entity",
        CreatedAt: time.Date(2024, 1, 1, 0, 0, 0, 0, time.UTC),
    }

    invalidEntity = &Entity{
        ID:   "",
        Name: "",
    }
)

// Test requests
var (
    validRequest = Request{
        ID:   "test-123",
        Data: []byte("valid data"),
    }

    invalidRequest = Request{
        ID:   "",
        Data: nil,
    }
)

// seedTestData populates the test database with standard fixtures
func seedTestData(t *testing.T, db *sql.DB) {
    t.Helper()
    _, err := db.Exec(`
        INSERT INTO features (id, name, created_at)
        VALUES ('test-123', 'Test Entity', '2024-01-01')
    `)
    if err != nil {
        t.Fatalf("failed to seed test data: %v", err)
    }
}
```

---

## Coverage Requirements

| Package | Target Coverage | Critical Paths |
|---------|----------------|----------------|
| `internal/feature` | 80% | `Process`, `validate`, `Handle` |
| `internal/feature/repository` | 70% | `Get`, `Save` |

### Excluded from Coverage

- Generated code (`*_gen.go`)
- Wire files (`wire_gen.go`)
- Main packages (`cmd/*/main.go`)

---

## Running Tests

### Unit Tests
```bash
go test ./internal/feature/... -v
```

### With Coverage
```bash
go test ./internal/feature/... -coverprofile=coverage.out
go tool cover -html=coverage.out -o coverage.html
```

### Integration Tests
```bash
go test ./internal/feature/... -v -tags=integration
```

### Benchmarks
```bash
go test ./internal/feature/... -bench=. -benchmem
```

### Race Detection
```bash
go test ./internal/feature/... -race
```

### All Tests
```bash
go test ./... -v -race -cover -tags=integration
```

---

## Approval

- [ ] Test specification reviewed
- [ ] Coverage targets approved
- [ ] Ready for test implementation
