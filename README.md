# Rezq Job Match Assistant

An LLM agent that helps a worker on the Rezq platform find the right job and apply for it. Rezq is the team's graduation project: an Egyptian employment platform for workers and craftsmen who may have limited literacy, where the worker journey is voice-first in Egyptian Arabic and should not require reading or writing at any point.

## The problem

Employment systems assume the user can read, write, and work through text-heavy forms, and that assumption is what shuts limited-literacy workers out. Rezq answers that at onboarding: phone number and OTP, then voice in Egyptian Arabic, and the system converts that speech into a validated profile. What the voice work does not solve is the step after it. Once a profile exists, the worker still has to find the jobs that fit, work out why one ranks above another, and apply. A ranked list of jobs is exactly the text-heavy, judgement-heavy screen this user cannot use, so this agent carries that step as a conversation.

The user is the Worker role: an Egyptian Arabic speaker working in a trade such as plumbing, electrical work, carpentry, painting, or building, who may have limited literacy. Employers are not served by this agent. They create jobs through conventional forms and review applications themselves.

## What the agent does in a turn

1. `get_worker_profile` reads the worker's validated profile (name, profession, skills, experience, service areas) and reports which fields are missing.
2. `search_jobs` returns open jobs that pass the platform's eligibility filters, as summaries only, never scores.
3. `score_match` returns the matching engine's score and per-factor breakdown for a shortlist. The agent explains it and never computes or estimates a score.
4. `get_job_details` returns one job in full so the agent can read it to the worker before they decide.
5. `submit_application` creates the application, only after the worker has confirmed that specific job.

## Model choice

GPT-6 Luna (`gpt-6-luna`) from OpenAI, at low reasoning effort through the Responses API, because it ties with Claude Haiku 5.5 on price at $0.10 input and $0.50 output per million tokens, has the best measured multilingual score of the three candidates, supports function calling and structured outputs natively, and at low effort has the lowest measured time per task of any model Artificial Analysis tracks. Two checks remain before the choice is final: an Egyptian Arabic bake-off across the three candidates, and a time-to-first-token measurement at the effort setting that ships.

## The four files

- [use_case_rezq_job_match_assistant.md](https://github.com/rodinasayed2/job-match-agent-/blob/main/use_case_rezq_job_match_assistant.md): what the agent is for, who the worker is, one end-to-end example conversation, and what is out of scope.
-[llm_choice_rezq_job_match_assistant.md](https://github.com/rodinasayed2/job-match-agent-/blob/main/llm_choice_rezq_job_match_assistant.md): the three candidate models, the live prices and benchmark scores behind each, the cost model at 1,000 sessions a day, and the decision with its fallback order.
-[tool_design_rezq_job_match_assistant.md](https://github.com/rodinasayed2/job-match-agent-/blob/main/tool_design_rezq_job_match_assistant.md): the five tool schemas, what each one returns, the shared error codes, and what the agent does with a failure.
- [system_prompt_rezq_job_match_assistant.md](https://github.com/rodinasayed2/job-match-agent-/blob/main/system_prompt_rezq_job_match_assistant.md): the prompt itself (role, goal, constraints, tone, steps, when to ask, when to refuse, failure lines) and implementation notes.

## What is still open

The Foundation Document v2.0 leaves these decisions open, and the agent must not settle any of them: matching weights and thresholds (OD-16), whether profession or skill mismatch is a hard filter or a soft score (OD-17), whether experience is a hard constraint or a score (OD-18), the exact location scoring (OD-19), how many recommendations are returned (OD-20), whether match scores are persisted (OD-21), application status values (OD-22), job status values (OD-23), how an employer contacts the worker (OD-24), admin capabilities (OD-25), performance, availability and scalability targets (OD-28), and privacy, retention and legal requirements (OD-29).

## Where the detail lives

This README is an overview only. The use case, the model and price evidence, the tool schemas, and the system prompt are in the four files above, and requirement IDs (FR, NFR, BR, OD) refer to the project's Foundation Document v2.0.
