# Rate Limit Overage & Retry Headers

## HTTP 429 Response Behavior
- **Retry-After:** Seconds remaining until the next sliding window resets.
- **X-RateLimit-Limit:** Maximum request allowed in the active 60-second window.
- **Grace Buffer:** Enterprise plans allow a 10% burst tolerance for up to 15 seconds.
