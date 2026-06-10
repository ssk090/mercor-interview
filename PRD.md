# PRD: Production-Grade AI Interview Platform

## Problem Statement

Hiring teams need a scalable way to conduct first-round candidate interviews while keeping final hiring decisions human-owned. The platform should let recruiters invite candidates, run structured AI-led voice interviews, capture transcripts/recordings when required, generate advisory evaluations out of 100, and give HR/managers enough evidence to decide next steps.

The system must be production-grade from v1: multi-tenant, auditable, configurable by role, privacy-conscious, and safe for hiring workflows.

## Solution

Build a multi-tenant AI interview platform where recruiters/admins configure roles, rubrics, mandatory questions, recording policies, and invite candidates through secure links. Candidates complete an English voice interview with fixed mandatory questions plus dynamic AI follow-ups. The backend captures transcripts through an OpenAI Realtime sideband connection, optionally records candidate audio/video through browser MediaRecorder, and produces an immutable advisory AI evaluation scored out of 100. HR/managers review the AI evaluation, transcript, recordings, integrity flags, and attempt history, then record a separate human decision.

## Production V1 Scope

### Included

- Multi-tenant organizations.
- Recruiter/admin accounts.
- Better Auth with Google OAuth and magic link/email OTP.
- Invite-only candidate flow.
- Secure candidate invite links with email verification.
- Configurable roles.
- Configurable 100-point rubrics.
- AI-suggested questions requiring human approval.
- Human-approved mandatory questions.
- Hybrid interview flow:
  - fixed mandatory questions for fairness;
  - dynamic follow-ups based on profile and answers.
- English-only voice interviews.
- OpenAI Realtime voice interview layer.
- Backend sideband WebSocket for server-owned prompts, transcript capture, and event monitoring.
- Optional role-based audio/video recording with browser MediaRecorder.
- Chunked recording uploads to object storage.
- Advisory AI score out of 100.
- Immutable AI evaluation.
- Separate editable human review and final decision.
- Retry request workflow.
- Attempt history and auditability.
- Lightweight integrity flags.
- Versioned/snapshotted role config, prompts, rubrics, question sets, recording policy, integrity policy, and model config.

### Deferred

- Public application links.
- Heavy proctoring.
- Government ID verification.
- Face recognition/biometrics.
- Coding editor.
- Written/file-upload/multiple-choice question types.
- Multilingual interviews.
- AI video avatars.
- Enterprise SSO/SAML/SCIM.
- Automated pass/reject decisions.

## User Stories

1. As an organization owner, I want to create an organization workspace, so that my hiring team can manage interviews under one tenant.
2. As an organization owner, I want to invite recruiters and hiring managers, so that multiple team members can collaborate.
3. As an admin, I want role-based permissions, so that users only access appropriate hiring data.
4. As a recruiter, I want to sign in using Google OAuth, so that login is fast and secure.
5. As a recruiter, I want to sign in using magic link/email OTP, so that I can access the platform without a password.
6. As an admin, I want future support for SSO/SAML to be considered in the auth design, so that enterprise customers can be supported later.
7. As a recruiter, I want to create a role, so that candidates can be interviewed for a specific position.
8. As a hiring manager, I want to configure a role-specific rubric totaling 100 points, so that evaluations reflect the role’s needs.
9. As a hiring manager, I want a default 100-point rubric, so that I can start quickly without building a rubric from scratch.
10. As a hiring manager, I want AI to suggest interview questions from the role description, so that I can save setup time.
11. As a hiring manager, I want to review/edit/approve AI-suggested questions before use, so that candidates only receive vetted questions.
12. As a hiring manager, I want mandatory questions to be the same for every candidate in a role, so that interviews remain comparable.
13. As a hiring manager, I want dynamic follow-ups, so that the AI can probe candidate-specific claims and answers.
14. As an admin, I want all role config changes versioned, so that old interviews can be audited against the exact config used.
15. As a recruiter, I want to create a candidate invite, so that a candidate can access their interview without creating an account.
16. As a candidate, I want to open a secure invite link, so that I can access my interview flow easily.
17. As a candidate, I want to verify my email before interviewing, so that my invite cannot be used by someone else.
18. As a candidate, I want to see consent requirements before recording/session tracking, so that I understand what data is collected.
19. As a candidate, I want a preflight camera/mic/network check, so that technical problems are caught before the interview starts.
20. As a candidate, I want technical retry before the interview starts, so that setup issues do not block me unnecessarily.
21. As a candidate, I want to complete an English voice interview, so that I can respond naturally.
22. As a recruiter, I want candidates to answer mandatory questions plus relevant follow-ups, so that evaluations are fair and deep.
23. As a recruiter, I want candidate transcripts captured server-side, so that candidates cannot manipulate submitted transcripts.
24. As a recruiter, I want optional role-based recording, so that some roles can require video/audio evidence and others can avoid it.
25. As an admin, I want recording policies snapshotted per attempt, so that future policy changes do not alter audit history.
26. As a candidate, I want clear recording indicators, so that I know when audio/video is being recorded.
27. As the platform, I want recording chunks uploaded during the interview, so that data is not lost if the browser crashes.
28. As a recruiter, I want an advisory AI score out of 100, so that I can quickly understand candidate performance.
29. As a hiring manager, I want rubric-level score breakdowns, so that I can understand why the candidate received the overall score.
30. As a hiring manager, I want evidence snippets from the transcript, so that the AI evaluation is reviewable.
31. As a hiring manager, I want AI evaluations to be immutable, so that generated scores cannot be silently edited.
32. As a hiring manager, I want to add human notes and final decisions separately, so that final hiring decisions remain human-owned.
33. As an admin, I want audit logs for human decision changes, so that review history is traceable.
34. As a candidate, I want to see only simple application status, so that internal scores and notes are not exposed.
35. As a recruiter, I want detailed evaluations hidden from candidates, so that internal review remains protected.
36. As a recruiter, I want lightweight integrity flags, so that suspicious behavior is visible without heavy proctoring.
37. As a recruiter, I want integrity flags treated as advisory, so that candidates are not automatically rejected by session signals.
38. As a candidate, I want to request retry if the interview fails after starting, so that genuine technical failures can be handled.
39. As an admin, I want to approve or reject retry requests, so that retries are controlled and abuse-resistant.
40. As a recruiter, I want to see latest completed attempt by default, so that candidate review is simple.
41. As an admin, I want to expand and view all attempts, so that interrupted/retried sessions remain auditable.
42. As an organization owner, I want tenant isolation, so that one organization cannot access another organization’s data.
43. As an admin, I want tenant-scoped storage paths and signed URLs, so that recordings remain isolated.
44. As finance/ops, I want usage tracked per organization, so that AI/recording costs can be monitored.
45. As a compliance reviewer, I want prompts, rubrics, recording policies, and model versions stored per attempt, so that decisions can be investigated later.

## Implementation Decisions

### Authentication and access

- Use Better Auth for recruiter/admin authentication.
- Support Google OAuth and magic link/email OTP in v1.
- Candidate access is invite-based, not account-based.
- Candidate invites use high-entropy tokens; store only token hashes.
- Candidate email verification is required before interview access.
- Recruiter/admin permissions are organization-scoped.
- Candidate sessions can only access their own application/interview flow and never receive AI evaluation details.

### Multi-tenancy

- Design multi-tenant from day one.
- Add `organizationId` to tenant-owned resources.
- All database queries must be tenant-scoped server-side.
- Object storage paths should include organization and interview identifiers.
- Audit logs should be organization-scoped.

### Role configuration

- Each role has a versioned active config.
- Role configs include interviewer prompt, evaluator prompt, rubric, approved question set, recording policy, integrity policy, persona config, language, and model config.
- Editing an active config creates a new draft version; publishing activates it for future interviews only.
- Each interview attempt stores both a reference to the config version and a snapshot of the config.

### Rubrics

- Rubrics are configurable per role.
- Rubric weights must total 100.
- Use a default fallback rubric:
  - Role-specific knowledge: 30
  - Problem-solving ability: 25
  - Communication clarity: 20
  - Experience relevance: 15
  - Honesty/consistency: 10
- Old evaluations should not be silently recalculated when rubrics change.

### Questions

- V1 interviews are voice-only.
- Mandatory questions are fixed per role for fairness.
- AI can ask dynamic follow-ups based on candidate profile and answers.
- AI-generated question suggestions require human approval before being used.
- Model future question types in the domain, but do not implement them in v1.

### Interview runtime

- Candidate browser connects to OpenAI Realtime via WebRTC using an ephemeral token from the backend.
- Backend stores the OpenAI API key and creates ephemeral/session tokens.
- Backend opens a sideband WebSocket to OpenAI for server-owned prompts, context injection, transcript capture, event monitoring, and tool handling.
- System prompts must not live in the browser.
- Client-submitted transcripts are not trusted as source of truth.

### Recording

- Recording is configurable per role.
- Production v1 can use browser MediaRecorder for candidate-side audio/video recording.
- Upload recording in chunks during the interview, not only at the end.
- Store recordings in object storage and expose via signed URLs.
- Recording policy is snapshotted on each attempt.
- Transcript remains the primary evaluation source; recording is review evidence.

### Evaluation

- AI score is advisory only.
- AI returns an overall score from 0 to 100.
- AI returns rubric breakdown, recommendation, confidence, summary, strengths, concerns, evidence, and follow-up questions.
- AI must not produce final hiring decisions like hired/rejected.
- AI evaluations are immutable. Re-runs create new evaluation versions.
- Human review is separate and editable.
- Final hiring decision is always recorded by a human reviewer.

### Retry and attempts

- Candidates can retry technical setup freely before interview start.
- After interview start, failures mark the attempt as interrupted.
- Candidate may request retry.
- Admin/recruiter approves or rejects retry.
- Approved retry creates a new attempt linked to the same interview session/application.
- Recruiter UI shows latest completed attempt by default with expandable attempt history.

### Integrity signals

- V1 includes lightweight integrity checks only.
- Track tab hidden, window blur, camera/mic stopped, recording interrupted, network disconnects, long silence, possible prompt injection, and profile inconsistency.
- Integrity events are advisory flags requiring human review.
- Do not use heavy proctoring, face recognition, ID checks, or biometrics in v1.

### Candidate visibility

- Candidates see only application/interview status and retry status.
- Candidates do not see AI scores, rubric breakdowns, recommendations, internal notes, or attempt comparisons.

### Language/persona

- V1 is English-only.
- Add language fields for future support.
- Allow limited interviewer persona customization with professional, neutral guardrails.
- Persona customization must not override safety/fairness rules.

## Suggested Core Entities

- Organization
- User
- OrganizationMember
- Candidate
- Application
- CandidateInvite
- Role
- RoleConfigVersion
- InterviewSession
- InterviewAttempt
- InterviewQuestion
- QuestionResponse
- Message
- RecordingAsset
- AIEvaluation
- HumanReview
- HumanReviewAudit
- RetryRequest
- IntegrityEvent
- AuditLog

## Suggested Interview States

- CREATED
- PROFILE_PROCESSING
- READY_FOR_PREFLIGHT
- PREFLIGHT_IN_PROGRESS
- READY_TO_START
- IN_PROGRESS
- COMPLETED
- INTERRUPTED
- RETRY_REQUESTED
- RETRY_APPROVED
- RETRY_REJECTED
- EXPIRED
- CANCELLED

## Testing Decisions

- Test external behavior and business invariants, not implementation details.
- Prioritize tests for deep modules:
  - tenant-scoped authorization;
  - invite token lifecycle;
  - role config versioning and snapshotting;
  - rubric validation totaling 100;
  - interview state machine;
  - retry approval flow;
  - candidate vs recruiter visibility;
  - immutable AI evaluation behavior;
  - recording policy enforcement;
  - integrity event capture.
- Add integration tests for API permission boundaries.
- Add contract tests for evaluation structured output schemas.
- Add browser/e2e tests for candidate invite, preflight, and interview start flow.
- Add failure-mode tests for interrupted interviews and chunk upload recovery.

## Out of Scope

- Public job/application pages.
- Public role links.
- Heavy proctoring and biometric identity verification.
- Coding editor and automated coding tests.
- Written/file-upload/multiple-choice interview formats.
- Multilingual interviews.
- AI video avatars.
- Enterprise SSO/SAML/SCIM.
- Payroll/compliance handling for hired workers.
- Automated rejection or hiring decisions.

## Further Notes

- The platform should consistently label AI output as advisory.
- UI copy should say final decisions are made by human reviewers.
- Legal/compliance review is recommended before production use in hiring workflows.
- LinkedIn scraping should be treated carefully due to platform policies; prefer consent-based imports or official APIs where possible.
- Production infrastructure must support long-lived WebSocket sideband connections and graceful server draining.
