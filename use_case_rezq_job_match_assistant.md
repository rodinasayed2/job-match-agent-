# Use Case: Rezq Job Match Assistant

An LLM agent that helps a worker on the Rezq platform find the right job and apply for it.

Rezq is the team's graduation project: an Egyptian employment platform for workers and craftsmen who may have limited literacy. Every product detail below is taken from the project's Foundation Document v2.0, which is the single source of truth for the project. Requirement IDs (FR-xx, BR-xx, OD-xx) refer to that document. Where the Foundation leaves a decision open, this file says so instead of filling it in.

---

## Problem

Employment systems assume the user can read, write, and work through text-heavy forms. The Foundation names this directly as the barrier the platform exists to remove: workers and craftsmen with limited literacy are shut out of conventional job interfaces.

Rezq answers that at the front of the journey. The worker authenticates by phone and OTP (FR-01), gives their name, profession, experience, and service areas by Egyptian Arabic voice (FR-03 to FR-06), and the system converts that speech into a validated profile (FR-07 to FR-11). The worker journey should not require reading or writing at any point (NFR-01).

That leaves a second problem the voice work does not solve. Once a profile exists, the worker still has to find the jobs that fit them, work out why one job ranks above another, and apply. A ranked list of jobs is exactly the kind of text-heavy, judgement-heavy screen this user cannot use. Explainable matching is listed as a project goal, but the explanation has to reach the worker in a form they can follow.

The Rezq Job Match Assistant is the conversational layer over that step: it takes the validated profile, searches open jobs, reads back the match in plain Egyptian Arabic, and helps the worker apply.

## Target User

The primary user is the **Worker** role (BR-01: one role per account; §6 of the Foundation).

- Egyptian Arabic speaker, working in a trade such as plumbing, electrical work, carpentry, painting, or building.
- May have limited literacy: the Foundation's accessibility rules assume the primary journey should not depend on reading or writing (NFR-01), with large controls, icons, minimal written content, and audio instructions.
- The Foundation does not define device, connectivity, or literacy-level profiles, and performance targets are still open (OD-28). This document does not invent them.

The agent does not serve the Employer role. Employers create jobs through conventional forms (FR-17, FR-18) and review applications themselves (FR-27).

## What the Agent Does

The agent covers the worker's discovery step end to end, and nothing more:

1. **Reads the validated profile.** Name, profession, skills, experience, and service areas come from the domain layer (FR-11). The agent does not transcribe voice or extract fields; that pipeline runs before it (§10).
2. **Asks only for what is missing.** If profession, service area, or experience is absent, the agent asks for that one thing, in speech, rather than a form (§10.6: prompt for only the missing information).
3. **Searches open jobs** using the platform's hard filters: profession, service area, and required experience constraints where defined (§21.2).
4. **Gets match scores from the matching engine.** The engine is a deterministic, auditable pipeline (§12.1, §21.3). The agent receives the score and the per-factor breakdown and never computes or estimates a score itself (the AI-is-not-the-domain rule, §13).
5. **Explains the ranking in plain language.** Which factors helped, which did not, what the job needs that the worker lacks. No scores out of thin air, no model names, no technical terms.
6. **Reads out job details** so the worker can decide: title, area, budget, required experience, deadline. Audio playback of job descriptions is a platform capability (FR-15); the agent supplies the text.
7. **Helps apply.** It confirms the specific job with the worker, then submits the application through the platform (FR-16, BR-10).
8. **Hands off to a human** when the request falls outside the five tools: payments, contracts, complaints, account problems, anything the Foundation puts out of scope.

What it must never do:

- Invent a job, a budget, a deadline, or a score.
- Present the current scoring weights as if they were agreed product requirements (weights and thresholds are OD-16, still open).
- Promise the worker the job, or a callback, or a wage.
- Bypass the eligibility filters to make a result look better.
- Decide on the worker's behalf that they want to apply.

## Out of Scope

- **Voice capture, speech-to-text, and field extraction** (FR-07 to FR-09, §10). The agent starts from a validated profile.
- **Profile creation and editing.** If the profile is wrong or incomplete, the agent hands the worker to the profile flow; it does not rewrite the domain record.
- **Image matching.** Portfolio and problem images, embeddings, and visual similarity (§11, FR-12, FR-13, FR-19, FR-20) are the computer-vision pipeline's job. The agent may report a visual factor that the matching engine returns; it does not look at, judge, or compare images.
- **Employer-side work:** creating jobs (FR-17, FR-18), reviewing applications (FR-27), contacting workers (FR-28). The employer contact mechanism is itself an open decision (OD-24).
- **Payments and contracts** (BR-11, §5.2).
- **In-app chat or calling** (BR-12).
- **Ratings, reputation, and feedback-trained ranking** (§5.2, §5.3).
- **Admin capabilities** (OD-25).
- **Setting matching weights, thresholds, top-K, or whether profession and experience are hard filters or soft scores** (OD-16 to OD-20). These are product decisions, not agent decisions.

## Example Scenario

Mahmoud is 34, a plumber (سباك) with eight years of experience. His validated profile has profession "plumber", skill "plumbing", eight years of experience, and one service area, Ain Shams in Cairo. He opens Rezq and speaks.

**1. He states what he wants.**
Mahmoud: "عايز شغل سباكة قريب من عين شمس."

**2. The agent reads his profile.**
`get_worker_profile()` returns the validated profile from the session. Nothing is missing, so the agent does not ask him to repeat anything.

**3. It reads the profile back, in one short line.**
Agent: "عندك 8 سنين خبرة في السباكة، وبتشتغل في عين شمس. صح؟"
Mahmoud: "أيوه."

**4. It searches.**
`search_jobs(profession="plumber", service_area="ain-shams", limit=10)` returns four open jobs. If the team resolves OD-18 as a hard filter on required experience, a job that requires ten years would be excluded here and never reach the worker as an option; if OD-18 is resolved as a score instead, that job would come back and be scored.

**5. It scores the shortlist.**
`score_match(job_ids=[...four job ids...])` returns each job's score, the factor breakdown (profession, skills, experience, location, and visual similarity where the engine has one), and which signals were missing. Mahmoud has no portfolio images, so the visual factor comes back unavailable and the score is built from the structured factors only, which is the documented missing-modality behaviour (§12.3).

**6. It explains the top three in plain Arabic.**
Agent: "لقيت لك 3 شغلانات قريبة منك.
الأول: سباك في مدينة نصر، محتاجين 5 سنين خبرة، والميزانية 6,000 جنيه. ده أقرب واحد لك لأن خبرتك أكتر من المطلوب والمنطقة قريبة.
التاني: سباك في عين شمس، محتاجين 8 سنين خبرة بالظبط، والميزانية 5,500 جنيه.
التالت: سباك في حلمية الزيتون، محتاجين 3 سنين، والميزانية 4,800 جنيه، بس المنطقة أبعد شوية."
Note what the agent does not say: it does not quote a score, does not name a model, and does not claim the first job is the best paid.

**7. He picks one and hears the details.**
Mahmoud: "التاني ده."
`get_job_details(job_id=...)` returns the full posting. The agent reads the description, the area, the budget, the required experience, and the deadline. If the job has a problem image, the agent says a photo is attached; it does not describe the photo's contents.

**8. It asks before applying.**
Agent: "أقدملك على الشغلانة دي؟"
Mahmoud: "أيوه، قدملي."

**9. It submits.**
`submit_application(job_id=..., confirmation_token=..., idempotency_key=...)` creates the application and returns its ID and status. The exact application status vocabulary is still an open decision (OD-22), so the agent reports the status the platform returns and nothing more.

Agent: "قدمت لك على شغلانة عين شمس. صاحب الشغل هيراجع الطلب."

**10. He asks something outside the tools.**
Mahmoud: "هيتدفع إزاي؟"
Payments are outside the MVP (BR-11). The agent says it cannot help with payment and hands him to a human, rather than guessing an answer.

## What the Foundation Does Not State

These are open decisions (OD-xx) in the Foundation. The agent, and this repository, must not settle them by assumption:

| Topic | Status |
| --- | --- |
| Exact matching weights and thresholds | OD-16, open |
| Whether profession/skill mismatch is a hard filter or a soft score | OD-17, open |
| Whether experience is a hard constraint or a score | OD-18, open |
| Exact location scoring | OD-19, open |
| How many recommendations are returned (top-K) | OD-20, open |
| Whether match scores are persisted | OD-21, open |
| Application status values | OD-22, open |
| Job status values | OD-23, open |
| How the employer contacts the worker | OD-24, open |
| Performance, availability, and scalability targets | OD-28, open |
| Privacy, retention, and legal requirements | OD-29, open |