# Architecture: AI Interview Platform

## High-Level Architecture

```txt
Candidate Browser
  -> secure invite + email verification
  -> profile/preflight
  -> WebRTC to OpenAI Realtime using ephemeral token
  -> optional MediaRecorder chunk upload

Backend API
  -> Better Auth for recruiters/admins
  -> candidate invite verification
  -> tenant-scoped RBAC
  -> role/rubric/question config
  -> OpenAI ephemeral token creation
  -> sideband WebSocket to OpenAI
  -> transcript/event persistence
  -> human review workflow

Workers
  -> resume parsing/profile import
  -> AI question suggestions
  -> post-interview evaluation
  -> recording finalization

Storage
  -> PostgreSQL for app data
  -> Redis/queue for async jobs
  -> S3/R2/GCS for recordings
```

## Core Runtime Flow

1. Recruiter creates role and active role config.
2. Recruiter creates candidate application and secure invite.
3. Candidate opens invite and verifies email.
4. Candidate accepts consent and completes preflight checks.
5. Backend creates interview attempt and snapshots active role config.
6. Backend creates OpenAI Realtime ephemeral token.
7. Candidate browser connects to OpenAI Realtime through WebRTC.
8. Backend opens sideband WebSocket to OpenAI.
9. Backend sends private interviewer prompt, mandatory questions, rubric context, and candidate context through sideband.
10. AI conducts English voice interview.
11. Backend receives events/transcript through sideband and persists messages.
12. Browser optionally records candidate audio/video using MediaRecorder and uploads chunks.
13. Interview completes or is interrupted.
14. Worker runs advisory evaluation from transcript and rubric snapshot.
15. Recruiter reviews score, transcript, recording, integrity flags, and records human decision.

## OpenAI Realtime Pattern

Use direct browser-to-OpenAI media path for latency, plus backend sideband for control and auditability.

```txt
Browser --WebRTC/audio--> OpenAI Realtime
Backend --WebSocket sideband--> OpenAI Realtime
```

Backend responsibilities:

- Store real OpenAI API key.
- Issue ephemeral/session tokens to browser.
- Keep system prompts private.
- Inject candidate/role context.
- Receive transcript and model events.
- Persist conversation.
- Detect/report integrity/session events.
- Trigger evaluation when complete.

## Recording Pattern

For production v1, use browser MediaRecorder for candidate-side recording when role policy requires it.

```txt
getUserMedia(camera/mic)
  -> MediaRecorder
  -> chunks every 5-10 seconds
  -> upload to backend/object storage
  -> finalize asset after interview
```

Rules:

- Do not wait until the end to upload a single large file.
- Upload chunks during the interview.
- Store recording policy snapshot on the attempt.
- Use signed URLs for playback.
- Treat transcript as primary evaluation source.

## Multi-Tenancy

All tenant-owned data must be organization-scoped.

Tenant-owned resources include:

- Users/memberships
- Roles/configs
- Candidates/applications
- Interviews/attempts
- Messages/transcripts
- Recordings
- Evaluations
- Human reviews
- Retry requests
- Integrity events
- Audit logs

Every query must scope by organization from authenticated context, not from untrusted request params alone.

## Security Principles

- Never expose provider API keys to browsers.
- Use ephemeral OpenAI Realtime tokens.
- Store invite token hashes only.
- Enforce candidate/recruiter visibility server-side.
- Use signed URLs for recordings.
- Keep prompts and scoring logic server-side.
- Do not trust client-submitted transcripts.
- Maintain audit logs for sensitive changes.

## Evaluation Principles

- AI evaluation is advisory only.
- Overall score is 0-100.
- AI evaluation is immutable.
- Re-evaluation creates a new version.
- Human review/final decision is separate.
- Candidate does not see score or internal feedback in v1.

## Deployment Considerations

The realtime backend service maintains long-lived sideband WebSocket connections. Production deployment must support:

- graceful shutdown;
- connection draining;
- retry/reconnect logic;
- session timeouts;
- provider error handling;
- per-organization cost tracking;
- structured logs and tracing.
