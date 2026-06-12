---

## Y2: Cross-Feature Error Catalog

This catalog lists all error codes used across the application, their HTTP status codes, and guidance on retry behavior. All error responses share this envelope:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable description"
  }
}
```

For validation errors with multiple fields, the response is:

```json
{
  "errors": {
    "field_name": "error message",
    "another_field": "error message"
  }
}
```

---

### Error Code Reference

| Code | HTTP Status | Feature(s) | Message | Retry? |
|------|-------------|------------|---------|--------|
| `VALIDATION_ERROR` | 422 | F0, F1, F2, F4 | "[Field] is required" (varies by field) | Fix input, resubmit |
| `WINE_NOT_FOUND` | 404 | F0, F1, F4 | "Wine not found" | No — resource does not exist |
| `LOCATION_NOT_FOUND` | 404 | F2 | "Storage location not found" | No — resource does not exist |
| `VINTAGE_OUT_OF_RANGE` | 422 | F0 | "Vintage must be between 1900 and [current+1]" | Fix input |
| `INVALID_BOTTLE_SIZE` | 422 | F0 | "Bottle size must be one of the standard sizes" | Fix input |
| `QUANTITY_NEGATIVE` | 422 | F0 | "Quantity cannot be less than 0" | Fix input |
| `INVALID_LOCATION` | 422 | F0 | "Storage location does not exist" | Fix input |
| `INVALID_DRINK_WINDOW` | 422 | F0, F5 | "Drinking window start must be before or equal to end" | Fix input |
| `DRINK_WINDOW_OUT_OF_RANGE` | 422 | F5 | "Drinking window years must be between 1900 and 2200" | Fix input |
| `QUANTITY_ZERO` | 409 | F1 | "Cannot decrement: quantity is already 0" | No — state conflict |
| `INVALID_EVENT_TYPE` | 422 | F1 | "Event type must be one of: consumed, gifted, opened" | Fix input |
| `NOTE_TOO_LONG` | 422 | F1 | "Note must be 1000 characters or fewer" | Fix input |
| `INVALID_DATE` | 422 | F1, F4 | "Event/tasting date cannot be in the future" | Fix input |
| `DUPLICATE_LOCATION_NAME` | 409 | F2 | "A location with that name already exists" | Fix input (use unique name) |
| `NAME_TOO_LONG` | 422 | F2 | "Location name must be 100 characters or fewer" | Fix input |
| `RATING_OUT_OF_RANGE` | 422 | F4 | "Rating must be between 1 and [5 or 100]" | Fix input |
| `INVALID_WOULD_BUY` | 422 | F4 | "Would buy again must be yes, no, or maybe" | Fix input |
| `INVALID_RATING_SCALE` | 422 | F4 | "Rating system must be '5star' or '100pt'" | Fix input |
| `DB_ERROR` | 500 | All | "A database error occurred. Please try again." | Yes — transient |
| `INTERNAL_ERROR` | 500 | All | "An unexpected error occurred." | Yes — transient |

---

### HTTP Status Code Usage

| Status | Meaning | When Used |
|--------|---------|-----------|
| 200 | OK | Successful GET, PUT, PATCH, DELETE |
| 201 | Created | Successful POST that creates a resource |
| 303 | See Other | Server Action / form submission redirect |
| 404 | Not Found | Requested resource (wine, location) does not exist |
| 409 | Conflict | State conflict: quantity zero, duplicate name |
| 422 | Unprocessable Entity | Input validation failure |
| 500 | Internal Server Error | Unexpected server or database error |

---

### Client Error Handling Guidelines

- **422 errors:** Display inline field-level messages next to the offending input; do not show a toast.
- **404 errors:** Show a "not found" page or redirect to `/cellar` with a banner message.
- **409 errors:** Show an inline message or modal explaining the conflict (e.g., "quantity is already 0").
- **500 errors:** Show a generic error banner: "Something went wrong. Please try again." with a retry button.
- **Network errors (no response):** Show: "Could not reach the server. Check your connection and try again."

---

### Transaction Boundaries

The following operations MUST be atomic (single database transaction):

| Operation | Tables Modified |
|-----------|----------------|
| Decrement + bottle event | `wines` (quantity), `bottle_events` |
| Delete location | `wines` (storage_location_id → NULL), `storage_locations` |
| Delete wine (cascade) | `wines`, `bottle_events`, `tasting_notes` (via FK cascade) |

If any step in a transaction fails, the entire operation MUST be rolled back and a `DB_ERROR` response returned.

---
