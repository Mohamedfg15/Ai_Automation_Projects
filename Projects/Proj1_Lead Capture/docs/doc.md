# Day 01 Architecture — Lead Capture Webhook Receiver

## 1. What Problem Does the System Solve?

Organizations receive prospective customer leads from website forms. Reviewing or entering those submissions manually slows down response times, and incomplete or malformed records degrade CRM data quality.

To address this, this workflow receives lead payloads automatically, normalizes their structure, validates required fields, and returns an explicit HTTP response to the caller.

> **Scope Boundary:** This workflow does **not** yet persist leads into a CRM, write to a database, or send notifications. Those integrations are intentionally deferred to later phases.

## 2. Role of the Webhook Node

The **Webhook** node acts as the HTTP ingress endpoint for external systems. When a client sends an incoming request to the configured path (`lead-intake`), the Webhook captures the payload and initiates workflow execution.

## 3. Why `POST` Was Chosen

`POST` is used because the endpoint accepts new lead submissions for processing rather than requesting read-only data. `GET` is suited for retrieval queries and is less appropriate for submitting structured payloads.

## 4. Why `Edit Fields` Is Used

External callers frequently attach extra headers, wrapper metadata, or inconsistent keys. **Edit Fields** extracts and standardizes the target fields (`name`, `email`, `phone`, `service`) before validation so downstream nodes do not depend on raw caller quirks.

## 5. How Validation Works

A **Code** node evaluates the normalized payload against the expected lead fields:

- `name`
- `email`
- `phone`
- `service`

Validation results are aggregated into an `errors` array:

- **No errors:** `valid = true`
- **One or more errors:** `valid = false`

An **IF** node reads `valid` (`{{$json.valid}}`) to route execution between the success (`200`) and validation-failure (`400`) **Respond to Webhook** branches.

## 6. Test URL vs. Production URL

| Aspect | Test URL (`/webhook-test/...`) | Production URL (`/webhook/...`) |
| :--- | :--- | :--- |
| Primary use | Development and local verification | Live external integrations |
| Activation behavior | Requires starting a test execution/listen cycle | Runs according to published/active workflow state |
| Client fit | Postman Desktop checks | Website forms or external services |

> **Network Note:** Running n8n locally (such as on `localhost:5678`) does **not** automatically expose the Webhook to the public internet. Exposing it to a live website requires proper deployment or a secure, supported external tunnel/ingress.

## 7. Test Cases and Results

| Test Case | Expected Status | Actual Status | Notes |
| :--- | :--- | :--- | :--- |
| Valid Input | `200` | `200` | Passed as expected |
| Missing Name | `400` | `400` | Passed as expected |
| Invalid Email | `400` | `400` | Passed as expected |
| Numeric `name` (expected string rejection) | `400` | `200` | **Known limitation:** JSON/JS coercion treats numeric input as a string unless explicit type/non-numeric checks are added |

## 8. Engineering Limitations & Next Improvements

- **Type Checking on `name`:** Add explicit validation in the Code node (e.g., rejecting purely numeric values or enforcing a non-numeric pattern) if numeric-only names must return `400`.
- **Downstream Actions:** Connect the `200` branch to CRM/storage and attach structured error logging on the `400` branch in subsequent days.
