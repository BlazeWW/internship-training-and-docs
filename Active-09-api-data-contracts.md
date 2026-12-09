# Notes - 09 API and Data Contracts
## Standard
- Every API response uses same format: success, data, error, message.
- Every API call checks who is logged in and tenant ID.
## Data contract
- Customer: id, name, phone, jobId only - no extra fields.
- Vehicle: id, make, model, plate - scoped to that customer only.
- Job: id, status, items, totals - no other customers' jobs.
## Security
- Reject invalid input, never expose DB errors, never log passwords / keys.