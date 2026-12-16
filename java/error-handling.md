# Error Handling & Exception Management Rule

All error throwing, exception handling, and error response serialization across the application must strictly adhere to the following standards:

## 1. ErrorCode Contract
Every domain error must implement the `ErrorCode` interface:
```java
public interface ErrorCode {
    String getCode();
    HttpStatus getStatus();
    String getMessage();
}
```

Domain modules define their own enums implementing `ErrorCode`, for example:
```java
@Getter
@RequiredArgsConstructor
public enum UserErrorCode implements ErrorCode {
    USER_NOT_FOUND("USER_001", HttpStatus.NOT_FOUND, "User not found"),
    USER_ALREADY_EXISTS("USER_002", HttpStatus.CONFLICT, "User already exists"),
    INVALID_PASSWORD("USER_003", HttpStatus.BAD_REQUEST, "Invalid password");

    private final String code;
    private final HttpStatus status;
    private final String message;
}
```

## 2. Custom Business Exception
Throw domain exceptions using a shared `BusinessException` that carries an `ErrorCode`:
```java
@Getter
public class BusinessException extends RuntimeException {
    private final ErrorCode errorCode;
    private final String customMessage;

    public BusinessException(ErrorCode errorCode) {
        super(errorCode.getMessage());
        this.errorCode = errorCode;
        this.customMessage = null;
    }

    public BusinessException(ErrorCode errorCode, String customMessage) {
        super(customMessage != null ? customMessage : errorCode.getMessage());
        this.errorCode = errorCode;
        this.customMessage = customMessage;
    }
}
```

## 3. Uniform ErrorResponse Record
All client-facing error responses must follow the `ErrorResponse` schema:
```java
public record ErrorResponse(
        String code,
        String message,
        HttpStatus status,
        String path,
        Instant timestamp,
        String traceId,
        List<FieldErrorDetail> details
) {
    public record FieldErrorDetail(String field, String message) {}

    public static ErrorResponse of(ErrorCode errorCode, String path, String traceId) {
        return new ErrorResponse(
                errorCode.getCode(),
                errorCode.getMessage(),
                errorCode.getStatus(),
                path,
                Instant.now(),
                traceId,
                null
        );
    }
}
```

## 4. Global Exception Handler (`@RestControllerAdvice`)
- Intercept `BusinessException` and return `ResponseEntity<ErrorResponse>` using the HTTP status from the `ErrorCode`.
- Intercept `MethodArgumentNotValidException` (Bean Validation) and populate `details` with `FieldErrorDetail(field, defaultMessage)`.
- Intercept unhandled `Exception` as internal server error (`500`) with a generic fallback `CommonErrorCode.INTERNAL_SERVER_ERROR`.
