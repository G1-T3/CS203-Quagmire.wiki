# Error Handling Guide

This guide outlines our application's error handling conventions and explains how to implement new error types for both backend and frontend.

## Table of Contents
- [Overview](#overview)
- [Backend Error Handling](#backend-error-handling)
- [Frontend Error Handling](#frontend-error-handling)
- [Adding New Error Types](#adding-new-error-types)
- [Best Practices](#best-practices)
- [Examples](#examples)

## Overview

Our application uses a centralized error handling system that ensures:
- Consistent error responses across the application
- Type-safe error handling
- Clear error messages for users
- Proper error logging
- Easy maintenance and extension

## Backend Error Handling

### Structure

The backend uses Spring's `@RestControllerAdvice` to handle exceptions globally:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    private static final String ERROR_CODE = "code";
    private static final String DESC = "description";
}
```

### Custom Exceptions

Custom exceptions should follow this pattern:

```java
@ResponseStatus(HttpStatus.BAD_REQUEST)  // Use appropriate HTTP status
public class CustomException extends RuntimeException {
    public CustomException(String message) {
        super(message);
    }
}
```

### Error Response Format

All error responses follow this structure:
```json
{
  "type": "about:blank",
  "title": "Bad Request",
  "status": 400,
  "detail": "Error message",
  "instance": "/api/endpoint",
  "code": "ERROR_CODE",
  "description": "Human readable description"
}
```

## Frontend Error Handling

### Error Code Enum

All error codes are defined in `types/errors.ts`:

```typescript
export enum ErrorCode {
  VALIDATION_ERROR = 'VALIDATION_ERROR',
  // Add new error codes here
}
```

### Error Mappings

Error messages are defined in `errorMappings.ts`:

```typescript
export const errorCodeMappings: Record<ErrorCode, ErrorMapping> = {
  [ErrorCode.VALIDATION_ERROR]: {
    title: 'Validation Error',
    message: 'Please check your input and try again.'
  },
  // Add new mappings here
}
```

## Adding New Error Types

### Step 1: Backend Implementation

1. Create a new exception class:
```java
public class NewCustomException extends RuntimeException {
    public NewCustomException(String message) {
        super(message);
    }
}
```

2. Add handler to `GlobalExceptionHandler`:
```java
@ExceptionHandler(NewCustomException.class)
public ResponseEntity<ProblemDetail> handleNewCustomException(NewCustomException ex) {
    ProblemDetail errorDetail = ProblemDetail.forStatusAndDetail(
        HttpStatus.BAD_REQUEST,
        ex.getMessage()
    );
    errorDetail.setProperty(ERROR_CODE, "NEW_CUSTOM_ERROR");
    errorDetail.setProperty(DESC, "Human readable description");
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(errorDetail);
}
```

### Step 2: Frontend Implementation

1. Add new error code to `ErrorCode` enum:
```typescript
export enum ErrorCode {
  NEW_CUSTOM_ERROR = 'NEW_CUSTOM_ERROR',
  // existing codes...
}
```

2. Add error mapping:
```typescript
export const errorCodeMappings: Record<ErrorCode, ErrorMapping> = {
  [ErrorCode.NEW_CUSTOM_ERROR]: {
    title: 'Error Title',
    message: 'User-friendly error message'
  },
  // existing mappings...
}
```

### Usage

Use the global error handler in components:

```typescript
try {
  await someApiCall();
} catch (error) {
  const { handleError } = useGlobalErrorHandler();
  handleError(error);
}
```

## Best Practices

### Backend

1. **Exception Naming**
   - Use descriptive names ending with "Exception"
   - Example: `UserNotFoundException`, `InvalidInputException`

2. **HTTP Status Codes**
   - Use appropriate status codes:
     - 400: Bad Request (client error)
     - 401: Unauthorized
     - 403: Forbidden
     - 404: Not Found
     - 500: Internal Server Error

3. **Error Messages**
   - Keep messages clear and concise
   - Don't expose sensitive information
   - Include relevant details for debugging

4. **Logging**
   - Log exceptions with appropriate levels
   - Include stack traces for unexpected errors
   - Don't log sensitive data

### Frontend

1. **Error Codes**
   - Use SCREAMING_SNAKE_CASE for error codes
   - Make codes descriptive and specific
   - Group related errors together

2. **Error Messages**
   - Write user-friendly messages
   - Provide actionable feedback
   - Consider internationalization

3. **Error Handling**
   - Always use try-catch blocks for async operations
   - Use the global error handler
   - Handle specific cases when needed

## Examples

### Authentication Error Example

Backend:
```java
// Custom exception
public class InvalidCredentialsException extends AuthenticationException {
    public InvalidCredentialsException(String message) {
        super(message);
    }
}

// Handler
@ExceptionHandler(InvalidCredentialsException.class)
public ResponseEntity<ProblemDetail> handleInvalidCredentials(InvalidCredentialsException ex) {
    ProblemDetail errorDetail = ProblemDetail.forStatusAndDetail(
        HttpStatus.UNAUTHORIZED,
        ex.getMessage()
    );
    errorDetail.setProperty(ERROR_CODE, "INVALID_CREDENTIALS");
    errorDetail.setProperty(DESC, "Invalid username or password");
    return ResponseEntity.status(HttpStatus.UNAUTHORIZED).body(errorDetail);
}
```

Frontend:
```typescript
// Add to ErrorCode enum
export enum ErrorCode {
  INVALID_CREDENTIALS = 'INVALID_CREDENTIALS',
  // ...
}

// Add to errorMappings
export const errorCodeMappings: Record<ErrorCode, ErrorMapping> = {
  [ErrorCode.INVALID_CREDENTIALS]: {
    title: 'Authentication Failed',
    message: 'Invalid username or password.'
  },
  // ...
}
```

Usage:
```typescript
try {
  await login(username, password);
} catch (error) {
  const { handleError } = useGlobalErrorHandler();
  handleError(error);
}
```

### Validation Error Example

Backend:
```java
@ExceptionHandler(MethodArgumentNotValidException.class)
public ResponseEntity<ProblemDetail> handleValidationException(MethodArgumentNotValidException ex) {
    ProblemDetail errorDetail = ProblemDetail.forStatusAndDetail(
        HttpStatus.BAD_REQUEST,
        "Validation failed"
    );
    String errors = ex.getBindingResult()
        .getFieldErrors()
        .stream()
        .map(error -> error.getField() + ": " + error.getDefaultMessage())
        .collect(Collectors.joining(", "));
    
    errorDetail.setProperty(ERROR_CODE, "VALIDATION_ERROR");
    errorDetail.setProperty(DESC, errors);
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(errorDetail);
}
```

Frontend:
```typescript
// In your form component
const handleSubmit = async (data: FormData) => {
  try {
    await submitForm(data);
  } catch (error) {
    const { handleError } = useGlobalErrorHandler();
    handleError(error);
  }
};
```