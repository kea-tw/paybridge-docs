# Error codes

On error, the API returns an HTTP status code and a response body in a common format:

```json
{
  "code": "INSUFFICIENT_FUNDS",
  "message": "Insufficient funds in the payer's account",
  "traceId": "5f2c9a1e7b"
}
```

Include the `traceId` when you contact support: it identifies the full history of the request.

| HTTP | `code` | Description | Action |
| --- | --- | --- | --- |
| 400 | `VALIDATION_ERROR` | A required field is missing or has an invalid format. Details are in the `message` field. | Fix the request. |
| 401 | `UNAUTHORIZED` | The token is missing or has expired. | Get a new token. |
| 403 | `FORBIDDEN` | The client has no access to this merchant. | Check the `merchantId`. |
| 404 | `NOT_FOUND` | The link or payment wasn't found. | Check the ID. |
| 409 | `IDEMPOTENCY_CONFLICT` | The key has already been used with a different request body. | Generate a new key for the new request. |
| 409 | `LINK_EXPIRED` | The payment link has expired. | Create a new link. |
| 422 | `INSUFFICIENT_FUNDS` | The payer has insufficient funds. | Notify the payer. |
| 422 | `REFUND_EXCEEDS_AMOUNT` | The total refund amount exceeds the payment amount. | Reduce the refund amount. |
| 429 | `RATE_LIMITED` | The rate limit of 50 requests per second is exceeded. | Retry after the delay specified in the `Retry-After` header. |
| 503 | `NPS_UNAVAILABLE` | The NPN is temporarily unavailable. | Retry with the same `Idempotency-Key`. |
