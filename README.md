[README.md](https://github.com/user-attachments/files/36693391/README.md)
# payroll-integration-spec-personal-project
# Integration Mapping Spec: HRIS to Payroll Employee Sync

> Portfolio sample. All systems, people, identifiers and amounts are fictional.

## 1. Business problem
HR enters employee changes in the HRIS, then someone re-keys them into payroll. Late or mistyped entries cause wrong pay. This integration syncs new hires, changes and terminations and holds bad records for review.

## 2. Scope
**In:** new hires, job, pay and location changes, terminations.
**Out:** tax elections, bank details, benefit deductions, rehires, retroactive pay, time and attendance.

## 3. Data flow
```mermaid
flowchart LR
    A[HRIS] -->|REST / JSON<br>changed employees| B[iPaaS<br>validate and map]
    B -->|valid| C[Payroll API]
    B -->|invalid| D[Error work queue]
    C -->|response| B
    D -->|fix in HRIS| A
```

**Trigger:** poll every 15 minutes for records modified since the last successful run. **System of record:** HRIS (one-way sync).

## 4. Requirements
| ID | Requirement |
|----|-------------|
| R1 | Match employees on `employee_id`, never on name or email. |
| R2 | Create if not found, otherwise update. Retries must not create duplicates. |
| R3 | Apply changes by effective date. |
| R4 | Hold invalid records without blocking the rest of the batch. |
| R5 | Keep pay and personal data out of logs and alerts. |

## 5. Sample source record
```json
{
  "employee_id": "E10482",
  "first_name": "Alex",
  "last_name": "Sample",
  "work_email": "alex.sample@example.com",
  "employment_status": "ACTIVE",
  "employment_type": "FULL_TIME",
  "start_date": "2026-04-06",
  "termination_date": null,
  "location_code": "NJ-HQ",
  "department_code": "FIN",
  "pay_rate": 78000,
  "pay_period": "YEAR",
  "pay_currency": "USD",
  "effective_date": "2026-04-06"
}
```

## 6. Field mapping
| HRIS field | Payroll field | Transformation | Required |
|---|---|---|---|
| `employee_id` | `externalId` | As is | Yes |
| `first_name` | `firstName` | Trim | Yes |
| `last_name` | `lastName` | Trim | Yes |
| `work_email` | `email` | Lowercase | Yes |
| `employment_status` | `status` | Lookup 7.1 | Yes |
| `employment_type` | `workerType` | Lookup 7.2 | Yes |
| `start_date` | `hireDate` | `YYYY-MM-DD` | Yes |
| `termination_date` | `terminationDate` | `YYYY-MM-DD` | If terminated |
| `location_code` | `payGroup`, `workState` | Lookup 7.3 | Yes |
| `department_code` | `costCenter` | As is | Yes |
| `pay_rate` | `compensation.amount` | Two decimals, above 0 | Yes |
| `pay_period` | `compensation.type` | `YEAR` to `SALARY`, `HOUR` to `HOURLY` | Yes |
| `pay_currency` | `compensation.currency` | `USD` only | Yes |
| `effective_date` | `effectiveDate` | `YYYY-MM-DD` | Yes |

## 7. Lookup tables
**7.1 Status:** `ACTIVE` → `A`, `LEAVE` → `L`, `TERMINATED` → `T`

**7.2 Worker type:** `FULL_TIME` → `FT`, `PART_TIME` → `PT`

**7.3 Location**
| Location code | Pay group | Work state |
|---|---|---|
| `NJ-HQ` | `BIWEEKLY-NJ` | `NJ` |
| `NY-01` | `BIWEEKLY-NY` | `NY` |

Unmapped values are held, never defaulted.

## 8. Expected payload
```json
{
  "externalId": "E10482",
  "firstName": "Alex",
  "lastName": "Sample",
  "email": "alex.sample@example.com",
  "status": "A",
  "workerType": "FT",
  "hireDate": "2026-04-06",
  "terminationDate": null,
  "payGroup": "BIWEEKLY-NJ",
  "workState": "NJ",
  "costCenter": "FIN",
  "compensation": { "amount": "78000.00", "type": "SALARY", "currency": "USD" },
  "effectiveDate": "2026-04-06"
}
```

## 9. Error handling
| Code | Condition | Action | Owner |
|---|---|---|---|
| E01 | Missing required field | Hold, name the field | HR |
| E02 | Unmapped lookup value | Hold | App support |
| E03 | Terminated with no termination date | Hold | HR |
| E04 | API returns 429 or 5xx | Retry 3 times with backoff, then alert | App support |
| E05 | API returns another 4xx | Hold with response message, no retry | App support |
| E06 | Change falls in a closed pay period | Hold for manual adjustment | Payroll |

## 10. Test scenarios
| Test | Input | Expected result |
|---|---|---|
| T1 | Sample record, new | Employee created |
| T2 | Same record sent twice | No duplicate |
| T3 | Pay rate change | Update with new effective date |
| T4 | `location_code` = `TX-01` | E02, other records continue |
| T5 | `TERMINATED`, no date | E03 |
| T6 | API returns 503 | 3 retries, then alert |
| T7 | Effective date in a closed period | E06 |

## 11. Open questions
- Who can update the lookup tables, and how are changes approved?
- How are cancelled hires reversed?
- What is the cutoff before each payroll run?
om an HRIS to payroll
