# Error Handling & Error Mapping Rule (Go / Gin)

All error creation, wrapping, domain error definitions, and HTTP error serialization across the service must strictly adhere to the following standards:

## 1. Shared `AppError` & Transport-Agnostic `ErrorCategory` (`internal/platform/apperr`)
Do not import `net/http` or `gin` inside domain packages. Define a shared `AppError` carrying a stable `Code`, transport-agnostic `ErrorCategory`, client-safe `Message`, optional `Details`, and wrapped `Err`:

```go
package apperr

import "fmt"

type ErrorCategory string

const (
	CategoryBadRequest   ErrorCategory = "BAD_REQUEST"
	CategoryUnauthorized ErrorCategory = "UNAUTHORIZED"
	CategoryForbidden    ErrorCategory = "FORBIDDEN"
	CategoryNotFound     ErrorCategory = "NOT_FOUND"
	CategoryConflict     ErrorCategory = "CONFLICT"
	CategoryInternal     ErrorCategory = "INTERNAL"
)

type FieldError struct {
	Field   string `json:"field"`
	Message string `json:"message"`
}

type AppError struct {
	Code     string
	Category ErrorCategory
	Message  string
	Details  []FieldError
	Err      error
}

func (e *AppError) Error() string {
	if e.Err != nil {
		return fmt.Sprintf("%s (%s): %v", e.Code, e.Message, e.Err)
	}
	return fmt.Sprintf("%s: %s", e.Code, e.Message)
}

func (e *AppError) Unwrap() error {
	return e.Err
}

func New(code string, category ErrorCategory, message string) *AppError {
	return &AppError{Code: code, Category: category, Message: message}
}

func Wrap(code string, category ErrorCategory, message string, err error) *AppError {
	return &AppError{Code: code, Category: category, Message: message, Err: err}
}
```

## 2. Domain-Specific Errors (`internal/domain/<feature>/errors.go`)
Each domain module defines its own error codes and constructors in `errors.go`:

```go
package user

import "yourapp/internal/platform/apperr"

const (
	CodeUserNotFound      = "USER_001"
	CodeUserAlreadyExists = "USER_002"
	CodeInvalidPassword   = "USER_003"
)

func ErrUserNotFound(err error) *apperr.AppError {
	return apperr.Wrap(CodeUserNotFound, apperr.CategoryNotFound, "User not found", err)
}

func ErrUserAlreadyExists(err error) *apperr.AppError {
	return apperr.Wrap(CodeUserAlreadyExists, apperr.CategoryConflict, "User already exists", err)
}

func ErrInvalidPassword() *apperr.AppError {
	return apperr.New(CodeInvalidPassword, apperr.CategoryBadRequest, "Invalid password")
}
```

## 3. Wrapping & Inspection Rules
- Always wrap lower-level errors with `%w` (`fmt.Errorf("user.Create: %w", err)`) so the error chain stays intact; never use `%v` when propagating errors.
- Always check errors with `errors.Is` and `errors.As`—never use `==` or direct type assertions.
- Never ignore returned errors (`_ = ...`) unless explicitly justified.
- Never expose raw database, SQL, or third-party internal error messages in client responses.

## 4. Uniform `ErrorResponse` Schema (`internal/platform/httpx`)
All client-facing error responses must follow the same JSON contract:

```go
package httpx

import (
	"time"
	"yourapp/internal/platform/apperr"
)

type ErrorResponse struct {
	Code      string              `json:"code"`
	Message   string              `json:"message"`
	Status    int                 `json:"status"`
	Path      string              `json:"path"`
	Timestamp time.Time           `json:"timestamp"`
	TraceID   string              `json:"traceId"`
	Details   []apperr.FieldError `json:"details,omitempty"`
}
```

## 5. Handler Wrapper & Middleware Error Flow (`internal/platform/httpx`)
Handlers must return `error` and be wrapped with `httpx.Handle`; middlewares must stop the chain with `httpx.AbortWithError`. Never hand-craft ad-hoc `c.JSON(500, gin.H{"error": err.Error()})` responses in handlers or middlewares:

```go
package httpx

import "github.com/gin-gonic/gin"

type HandlerFunc func(c *gin.Context) error

func Handle(h HandlerFunc) gin.HandlerFunc {
	return func(c *gin.Context) {
		if err := h(c); err != nil {
			_ = c.Error(err)
			if !c.Writer.Written() {
				RespondError(c, err)
			}
		}
	}
}

func AbortWithError(c *gin.Context, err error) {
	_ = c.Error(err)
	if !c.Writer.Written() {
		RespondError(c, err)
	}
	c.Abort()
}
```

Usage:
```go
// Route registration
r.GET("/users/:id", httpx.Handle(userHandler.GetByID))

// Handler: return errors directly
func (h *Handler) GetByID(c *gin.Context) error {
	u, err := h.svc.GetByID(c.Request.Context(), c.Param("id"))
	if err != nil {
		return err
	}
	c.JSON(http.StatusOK, u)
	return nil
}

// Middleware: abort the chain on error
if token == "" {
	httpx.AbortWithError(c, auth.ErrUnauthorized())
	return
}
```

## 6. Centralized Gin Error Mapper & Panic Recovery (`internal/platform/httpx`)
`httpx.RespondError(c *gin.Context, err error)` maps all errors in one place:

- **`*apperr.AppError`:** Extract via `errors.As`, map `Category` → HTTP status (`CategoryNotFound` → `404`, `CategoryConflict` → `409`, `CategoryBadRequest` → `400`, `CategoryUnauthorized` → `401`, `CategoryForbidden` → `403`, `CategoryInternal` → `500`), and serialize `ErrorResponse`.
- **`validator.ValidationErrors`:** Extract via `errors.As`, return `400 Bad Request` (`COMMON_VALIDATION_ERROR`), and populate `details` with `FieldError{Field, Message}`.
- **Unhandled / unknown errors:** Log the full wrapped error chain with `traceId` server-side and return `500 Internal Server Error` with a generic fallback (`COMMON_500`, `"Internal server error"`).
- **Panics:** Use a custom Gin recovery middleware that logs the stack trace with `traceId` and responds with the same `500` `ErrorResponse`.
