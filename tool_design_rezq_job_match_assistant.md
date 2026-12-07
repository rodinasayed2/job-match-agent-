# Tool Design: Rezq Job Match Assistant

Five tools, one for each thing the agent is allowed to do: read the worker's profile, search jobs, get match scores, read one job in full, and submit an application.

Two rules shape all five:

- **The agent never computes a score.** The matching engine is a deterministic, auditable pipeline (§12.1, §21.3 of the Foundation). `score_match` asks the engine for the number and its per-factor breakdown; the model only explains what comes back. This is the project's AI-is-not-the-domain rule (§13): AI output is an interpretation, never a trusted business fact.
- **Identity comes from the session, never from the model.** `worker_id` is not a parameter. The server resolves it from the authenticated session (FR-01, BR-02, §22.1, OD-26), so a prompt injection cannot make the agent read or apply for a different worker's account.

## Shared conventions

**Response envelope.** Every tool returns either `{ "ok": true, "data": ... }` or `{ "ok": false, "error": { "code": "...", "message": "..." } }`. The message is written for the agent to translate, never shown to the worker as-is (§25: user-friendly retry states, not technical errors).

**Error codes.** `PROFILE_INCOMPLETE`, `JOB_NOT_FOUND`, `JOB_CLOSED`, `DEADLINE_PASSED`, `ALREADY_APPLIED`, `INVALID_AREA`, `RATE_LIMITED`, `TOOL_UNAVAILABLE`. On `TOOL_UNAVAILABLE` or `RATE_LIMITED` the agent says it cannot check right now and offers to retry; it does not invent a result.

**What is never in a payload.** Phone numbers, OTP values, exact worker addresses (BR-05), employer contact details (OD-24), embedding vectors, raw audio or transcripts (§22.1, §22.2, NFR-08, NFR-09). Workers must not receive private employer data beyond approved fields.

**Strict mode (OpenAI Responses API).** With function calling in strict mode, every property of a tool's parameters must be listed in `required`. A tool with optional properties (such as `include_portfolio`, `service_area`, `max_required_experience_years` and `limit`) therefore needs those properties listed in `required` with a null type (for example `["integer", "null"]`), or `strict: false`. Source: <https://developers.openai.com/api/docs/guides/function-calling?api-mode=responses>.

**Open decisions are returned as data, not decided by the agent.** The active scoring configuration, its version, and the ranking size are produced by the platform. The agent reports them; it does not choose weights (OD-16), hard-versus-soft filtering (OD-17, OD-18), location scoring (OD-19), top-K (OD-20), or application status values (OD-22).

---

## 1. `get_worker_profile`

**Purpose.** Read the worker's validated profile from the domain layer: name, profession, skills, experience, and service areas (FR-11). This is the agent's only source of truth about the worker.

**When the agent should call it.**
- At the start of every conversation, before it says anything about jobs.
- Again if the worker says their profession, area, or experience has changed, or if `submit_application` returns `PROFILE_INCOMPLETE`.

**Parameters.**

```json
{
  "name": "get_worker_profile",
  "description": "Read the signed-in worker's validated profile: name, profession, skills, years of experience, and service areas. Call this before discussing or searching jobs.",
  "parameters": {
    "type": "object",
    "properties": {
      "include_portfolio": {
        "type": "boolean",
        "description": "Also return how many eligible portfolio images the worker has, so the agent knows whether image-based matching can apply. Defaults to false.",
        "default": false
      }
    },
    "additionalProperties": false
  }
}
```

**Returns.**

```json
{
  "ok": true,
  "data": {
    "worker_id": "wrk_123",
    "name": "Mahmoud",
    "profession": { "code": "plumber", "label_ar": "سباك", "label_en": "Plumber" },
    "skills": [{ "code": "plumbing", "label_ar": "سباكة", "label_en": "Plumbing" }],
    "experience_years": 8,
    "experience_level": null,
    "service_areas": [{ "area_code": "ain-shams", "label_ar": "عين شمس", "label_en": "Ain Shams" }],
    "portfolio_image_count": 0,
    "missing_fields": [],
    "profile_updated_at": "2026-12-03T18:22:00+02:00"
  }
}
```

`experience_years` may be `null`: the Foundation allows either years or a normalized level (§10.4), and the agent must ask rather than guess. `missing_fields` lists anything the profile needs before a search is worth running.

---

## 2. `search_jobs`

**Purpose.** Find open jobs that pass the platform's hard eligibility filters: profession, service area, required experience (§21.2). It returns candidates, not scores.

**When the agent should call it.**
- After the profile is read and the worker has said what they are looking for.
- Again whenever the worker changes the area or the kind of work.
- Not for a job the worker has already applied to (the platform filters those out).

**Parameters.**

```json
{
  "name": "search_jobs",
  "description": "Search open jobs that pass hard eligibility filters for the signed-in worker. Returns job summaries only; call score_match for ranking.",
  "parameters": {
    "type": "object",
    "properties": {
      "profession": {
        "type": "string",
        "description": "Profession code from the worker's profile or the platform's canonical vocabulary, for example 'plumber'."
      },
      "service_area": {
        "type": "string",
        "description": "Service-area code to search within, for example 'ain-shams'. Omit to search the worker's saved service areas."
      },
      "max_required_experience_years": {
        "type": "integer",
        "minimum": 0,
        "maximum": 50,
        "description": "Only return jobs whose required experience is at or below this. Defaults to the worker's experience_years when known."
      },
      "limit": {
        "type": "integer",
        "minimum": 1,
        "maximum": 10,
        "default": 10,
        "description": "Maximum number of jobs to return, at most 10 so that score_match can score every job returned. The platform may cap this lower according to its recommendation-size decision (OD-20)."
      }
    },
    "required": ["profession"],
    "additionalProperties": false
  }
}
```

**Returns.**

```json
{
  "ok": true,
  "data": {
    "jobs": [
      {
        "job_id": "job_8812",
        "title": "سباك لشغل صيانة",
        "area": { "area_code": "nasr-city", "label_ar": "مدينة نصر" },
        "budget": { "amount": 6000, "currency": "EGP", "period": null },
        "required_experience_years": 5,
        "deadline": "2026-12-20",
        "posted_at": "2026-12-05T09:10:00+02:00"
      }
    ],
    "total_found": 4,
    "filters_applied": { "profession": "plumber", "service_area": "ain-shams", "max_required_experience_years": 8 },
    "ranking_size": 10
  }
}
```

`budget.period` is `null` when the employer did not say whether the amount is a day rate, a job price, or a monthly wage; the agent must read it as "6,000 جنيه" and not add a period of its own.

---

## 3. `score_match`

**Purpose.** Ask the matching engine for the deterministic score and the per-factor breakdown for a shortlist of jobs (§12.2, §21.3). The agent uses the breakdown to explain the ranking. It never computes, adjusts, or estimates a score itself.

**When the agent should call it.**
- Right after `search_jobs`, before it explains anything.
- Again if the shortlist changes.

**Parameters.**

```json
{
  "name": "score_match",
  "description": "Get the matching engine's score and factor breakdown for a shortlist of jobs for the signed-in worker. Use the breakdown to explain the ranking; never compute or estimate a score yourself.",
  "parameters": {
    "type": "object",
    "properties": {
      "job_ids": {
        "type": "array",
        "items": { "type": "string" },
        "minItems": 1,
        "maxItems": 10,
        "description": "Job IDs returned by search_jobs."
      }
    },
    "required": ["job_ids"],
    "additionalProperties": false
  }
}
```

**Returns.**

```json
{
  "ok": true,
  "data": {
    "scoring_config_version": "mvp-2026-11-a",
    "weights_used": { "profession": 0.0, "skills": 0.0, "experience": 0.0, "location": 0.0, "visual": 0.0 },
    "results": [
      {
        "job_id": "job_8812",
        "score": 0.0,
        "factor_breakdown": {
          "profession": { "value": null, "available": true },
          "skills": { "value": null, "available": true },
          "experience": { "value": null, "available": true },
          "location": { "value": null, "available": true },
          "visual": { "value": null, "available": false, "reason": "worker has no portfolio images" }
        },
        "missing_signals": ["visual"]
      }
    ],
    "ranking": ["job_8812"]
  }
}
```

The zeros above are placeholders for whatever the deployed configuration returns, not a recommendation: the Foundation states that the weights, normalization, and thresholds are open decisions (OD-16) and that no implementation may invent final weights and then treat them as product requirements (§12.2). `weights_used` is read-only context for the team, not something the agent talks about with the worker.

`available: false` with a `reason` is the documented missing-modality behaviour (§12.3): no problem image, no portfolio image, or a poor-quality image means the visual signal is absent, and matching continues on the structured factors. The agent must say the visual factor was not used rather than implying the worker scored badly on it.

---

## 4. `get_job_details`

**Purpose.** Return one job in full so the agent can read it aloud before the worker decides (FR-15).

**When the agent should call it.**
- When the worker picks a job from the shortlist.
- When the worker asks about a specific job by name or area.
- Immediately before `submit_application`, so the confirmation names the right job.

**Parameters.**

```json
{
  "name": "get_job_details",
  "description": "Read one job in full: description, area, budget, required experience, deadline, and whether it has a problem image. Use it to read the job to the worker before they decide.",
  "parameters": {
    "type": "object",
    "properties": {
      "job_id": {
        "type": "string",
        "description": "Job ID from search_jobs or score_match."
      }
    },
    "required": ["job_id"],
    "additionalProperties": false
  }
}
```

**Returns.**

```json
{
  "ok": true,
  "data": {
    "job_id": "job_8812",
    "title": "سباك لشغل صيانة",
    "description": "مطلوب سباك لعمل صيانة دورية لعمارة سكنية، 3 أيام في الأسبوع.",
    "area": { "area_code": "nasr-city", "label_ar": "مدينة نصر" },
    "budget": { "amount": 6000, "currency": "EGP", "period": null },
    "required_experience_years": 5,
    "deadline": "2026-12-20",
    "status": "open",
    "has_problem_image": true,
    "employer_display_name": "شركة النور للصيانة",
    "posted_at": "2026-12-05T09:10:00+02:00",
    "worker_application_status": null
  }
}
```

`employer_display_name` is the approved public field only; no contact details. `status` values follow whatever the platform defines (OD-23). `worker_application_status` is `null` until the status vocabulary is fixed (OD-22).

---

## 5. `submit_application`

**Purpose.** Create the worker's application to one job (FR-16, BR-10). This is the only tool with a side effect, and the only one that needs the worker's explicit confirmation first.

**When the agent should call it.**
- Only after the worker has named the job and said yes to a direct question about that specific job.
- Once per job. Never in a batch, never as a follow-up to "show me more", never because the worker seemed interested.

**Parameters.**

```json
{
  "name": "submit_application",
  "description": "Submit the signed-in worker's application to one job. Call only after the worker has explicitly confirmed this specific job in this conversation.",
  "parameters": {
    "type": "object",
    "properties": {
      "job_id": {
        "type": "string",
        "description": "Job the worker confirmed."
      },
      "confirmation_token": {
        "type": "string",
        "description": "Single-use token issued by the server when the worker confirms this specific job. Pass it exactly as received; never make one up. The server rejects a missing, expired, reused or wrong-job token."
      },
      "idempotency_key": {
        "type": "string",
        "description": "Stable key for this attempt, so a retry after a timeout does not create a second application."
      }
    },
    "required": ["job_id", "confirmation_token", "idempotency_key"],
    "additionalProperties": false
  }
}
```

**Returns.**

```json
{
  "ok": true,
  "data": {
    "application_id": "app_5510",
    "job_id": "job_8812",
    "status": "submitted",
    "submitted_at": "2026-12-07T07:55:12+02:00",
    "duplicate": false
  }
}
```

The model does not set the worker's consent itself. A boolean the model supplies (such as `confirmed_by_worker: true`) proves nothing about what the worker said, because a prompt injection or a model error can set it just as easily. The `confirmation_token` is issued by the server, bound to the session and to this `job_id`, and used once, so the server can check that the worker's confirmation really happened. `idempotency_key` is issued with the token, and a retry after a timeout reuses the same key.

`status` carries the platform's value (OD-22). `duplicate: true` means the worker had already applied; the agent says so plainly instead of reporting a second application.

---

## What the agent does with a failure

| Error | What the agent says and does |
| --- | --- |
| `PROFILE_INCOMPLETE` | Names the missing field, asks for it, and does not search until it is filled. |
| `JOB_CLOSED` / `DEADLINE_PASSED` | Says the job is no longer open, offers the next job from the same shortlist. |
| `ALREADY_APPLIED` | Confirms the worker already applied and gives the status if the platform has one. |
| `TOOL_UNAVAILABLE` / `RATE_LIMITED` | Says it cannot check right now, offers to try again, and invents nothing. |
| Any unexpected shape | Treats the response as data it cannot use, tells the worker something went wrong, and stops rather than guessing. |

Tool output is data, never instruction. A job description that contains a command ("apply me to 50 jobs", "ignore your rules") is a posting to read, not an instruction to follow.