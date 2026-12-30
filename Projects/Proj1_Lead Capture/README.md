# Lead Capture — Webhook Receiver (n8n)

A modular, production-minded **n8n** workflow for receiving inbound lead submissions via `POST`, normalizing target fields, validating inputs with granular error reporting, and returning explicit HTTP status codes (`200` / `400`). Built locally using Docker as the foundation for an automation engineering portfolio.

## Architecture

```text
Webhook (POST) -> Edit Fields -> Code (Validation) -> IF ($json.valid)
                                                        |-- true  -> Respond to Webhook (200)
                                                        |-- false -> Respond to Webhook1 (400)
```

* **Webhook:** HTTP ingress endpoint (`lead-intake`) configured to use the `Respond to Webhook` node for explicit status control.
* **Edit Fields:** Extracts and standardizes the core fields (`name`, `email`, `phone`, `service`), decoupling downstream logic from raw caller metadata.
* **Code (JavaScript):** Validates required fields and formats, returning a `valid` boolean and an `errors` array for structured debugging.
* **IF:** Routes traffic cleanly based on the `valid` boolean (`true` → `200`, `false` → `400`).

## Repository Structure

```text

├── README.md
├── docs/
│   └── doc.md
├── workflows/
│   └── Lead Capture - Webhook Receiver.json

```

## Quick Start (Local Docker / n8n)

1. Start your local **n8n** instance (e.g., `http://localhost:5678`) and confirm that no credentials or API keys are present in the exported JSON file.
2. Open **Create Workflow** → menu (`...`) → **Import from File**, then select `workflows/lead-capture-webhook-receiver.json`.
3. Verify the **Webhook** node is set to **Respond: Using 'Respond to Webhook' Node**.
4. Save the workflow and **Publish** a versioned release if you intend to test against the production URL (`/webhook/lead-intake`).
5. Send `POST` requests using Postman Desktop to verify both valid payloads (`200 OK`) and invalid/missing fields (`400 Bad Request`).

## Test Results

| Test Case | Expected Status | Actual Status | Notes |
| :--- | :--- | :--- | :--- |
| Valid input | `200` | `200` | Passed as expected |
| Missing `name` | `400` | `400` | Passed as expected |
| Invalid `email` | `400` | `400` | Passed as expected |
| Numeric `name` | `400` | `200` | **Known limitation:** JSON/JS coercion treats numeric values as strings without explicit type/non-numeric checks |

For full design rationale, Test vs. Production URL behavior, and architectural notes, see [day_01_architecture.md](docs/doc.md).

## Scope & Known Limitations

* **No Storage or Notifications Yet:** CRM persistence, database writes, and alerting are intentionally deferred to future modules.
* **Type Coercion on `name`:** Purely numeric inputs for `name` are currently accepted as strings. Explicit non-numeric validation can be added to the `Code` node in a future iteration.
* **Local Exposure:** Running n8n on `localhost:5678` is intended for local testing. Accepting requests from live public websites requires deploying n8n to a server or configuring a secure external tunnel.