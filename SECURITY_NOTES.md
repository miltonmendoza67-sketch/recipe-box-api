# Security baseline – 2026-12-25

- Anonymous read:
  - `GET /recipes` → 200 OK, returns all recipes, including one with `"is_public": false` (`"Secret family hot sauce"`).

- Anonymous delete:
  - `DELETE /recipes/1` → 204 No Content
  - Follow-up `GET /recipes` shows ID `1` removed from the list. 

  - The API returns correct data and HTTP status codes for anonymous requests, but it does not verify the requester’s identity at all. Functionality works, but access is not controlled.
  