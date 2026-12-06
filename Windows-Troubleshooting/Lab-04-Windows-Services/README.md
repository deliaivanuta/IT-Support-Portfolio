# Lab 04 — Windows Services Troubleshooting

## Overview
- **Category:** Windows Support
- **Operating System:** Windows 11
- **Tool:** Windows Services (`services.msc`)
- **Scenario:** Simulated support ticket — user reports that documents remain stuck in the printer queue.

## Objective
Understand Windows services, service states, and startup types. Investigate the Print Spooler service.

## Key Concepts

- **Running:** The service is currently active.
- **Stopped:** The service is not currently running.
- **Automatic:** Windows is configured to start the service automatically.
- **Manual:** The service can be started when needed.
- **Disabled:** The service cannot start normally until its startup configuration is changed.

## Practical Investigation

### Print Spooler

Opened Windows Services using `services.msc` and inspected the Print Spooler service.

Actual observations:
- Service status: Running
- Startup type: Automatic
- No changes were made to the service.

A physical printer was not available, so the print queue could not be tested.

## Simulated Support Scenario

**Ticket #1047**

User reports that documents remain stuck in the printer queue.

Initial investigation:
- Print Spooler was running.
- Startup type was Automatic.
- No physical printer was available for further testing.

## Troubleshooting Approach

If Print Spooler is stopped:

1. Check the service status.
2. Confirm there is no reason it should remain stopped.
3. If authorised, start the service.
4. Ask the user to test printing.
5. Document the result.

If the service repeatedly stops:

1. Check Windows Event Viewer for related errors.
2. Investigate possible printer driver problems.
3. Check for problematic print jobs.
4. Escalate if the cause cannot be identified.

## Important Notes
- No service settings were changed.
- No physical printer was available for testing.
- The support ticket was simulated.
- No root cause was confirmed.

## Skills Practised
- Navigating Windows Services
- Understanding service states and startup types
- Inspecting the Print Spooler service
- Basic service troubleshooting
- Identifying possible causes of recurring service failures
- Documenting technical findings
