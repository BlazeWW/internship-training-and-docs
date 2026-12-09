# Notes - 05 Code Refactor Backlog
## Code cleanup and refactor backlog
- Remove duplicate validation, use one shared validator.
- Remove unscoped queries, always add tenant check.
- Remove console.log with sensitive data.
- Move secrets to env variables, never hardcode.
## Priority
- Highest: unscoped queries and hardcoded secrets.