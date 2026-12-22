# Fixes

## Bug 1: App could not start
- File: src/models/ServiceRequest.js
- Why it happened: A comma was missing after the `priority` field, which is a syntax error.
- Fix: Added the comma.

## Bug 2: Students could use admin routes
- File: src/middleware/auth.js
- Why it happened: `requireAdmin` used `=` (assignment) instead of `===`, so the check always passed.
- Fix: Changed it to `===`.

## Bug 3: Students could view other students' requests
- File: src/routes/requests.js
- Why it happened: `GET /:id` did not check who owned the request.
- Fix: Added the `isOwnerOrAdmin` check, returning 403 for other users.

## Bug 4: Status steps could be skipped
- File: src/utils/workflow.js
- Why it happened: `canTransition` accepted any later status.
- Fix: It now allows only the next status.

## Bug 5: Wrong unresolved statistics
- File: src/routes/requests.js
- Why it happened: The query excluded only `Resolved`, so `Closed` requests were counted.
- Fix: It now counts only `Submitted`, `Assigned` and `In Progress`.

## Bug 6: Password hash sent in responses
- File: src/models/User.js
- Why it happened: The whole user document, including `password`, was returned.
- Fix: Added a `toJSON` transform that removes `password`.

## Bug 7: Errors exposed internals and used wrong status codes
- File: src/middleware/errorHandler.js
- Why it happened: Responses included the stack trace, and invalid ids or data returned 500.
- Fix: Removed the stack trace and return 400 for invalid input (409 for duplicates).

## Warning: Duplicate schema index on email
- File: src/models/User.js
- Why it happened: The index was declared twice, with `unique: true` and `userSchema.index()`.
- Fix: Removed the `userSchema.index()` line.
