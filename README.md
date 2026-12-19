# StayAccountable

**An AI-powered accountability app that turns personal commitments into proof-backed progress.**

[Official Website](https://stayaccountable.app/) · [Support](mailto:support@stayaccountable.app)

**Project status:** Pre-release — a production iOS build has been distributed through TestFlight, and the app is being prepared for public release on the Apple App Store.

---

## Overview

StayAccountable is a full-stack mobile application designed to help people build discipline, follow through on personal commitments, and develop consistent habits.

Unlike a traditional to-do list, where a user can simply check off an item, StayAccountable allows users to define what successful completion looks like and submit photographic or video evidence. An AI verification system evaluates that evidence against the task's instructions and determines whether the commitment has been satisfied.

The application is designed for everyday goals such as exercising, studying, completing household responsibilities, and maintaining daily routines. It combines task management, native iOS reminders and alarms, AI-powered verification, and a security-focused backend.

I developed StayAccountable as an independent software development project, taking it from an initial concept to a deployed backend, a live public website, and a production-ready testing workflow.

## Project Highlights

- Independently developed a full-stack iOS application from concept to TestFlight distribution.
- Implemented AI-powered photo and video verification using OpenAI and OpenCV.
- Built a security-focused authentication system with Argon2 password hashing, JWT authentication, refresh-token rotation, session revocation, and account lockouts.
- Developed 90+ automated backend tests integrated with GitHub Actions CI.
- Created a custom native Swift module integrating Apple's AlarmKit framework.
- Implemented offline verification, database-backed usage quotas, and timezone-aware recurring tasks.
- Deployed production backend infrastructure, PostgreSQL, transactional email services, and a public marketing website.

## Core Features

- **Personal commitments:** Create, edit, and delete one-time or recurring daily tasks, with a scheduled date, time, and custom verification instructions.
- **AI-powered photo verification:** Capture a photo directly in the app and receive a verification result with an explanation.
- **AI-powered video verification:** Record a short video for tasks where still images may not provide sufficient evidence.
- **Progress tracking:** View pending, completed, and missed commitments. Daily tasks support local-timezone-aware completion and reset logic.
- **Notifications and native alarms:** Choose standard notifications, stronger iOS alarms powered by AlarmKit, both, or neither. Reminders are cancelled when appropriate after successful verification or deletion.
- **Offline verification queue:** Preserve captured evidence locally when connectivity is unavailable and automatically retry verification when the connection returns. Requests that temporarily exceed usage limits can be deferred rather than continuously retried.
- **Account management:** Register, verify an email address, log in, recover a forgotten password, change account credentials, manage AI consent, and delete an account directly from the app.
- **Persistent sessions:** Stay signed in across app restarts without unnecessarily long-lived access tokens.
- **Privacy controls:** Explicit opt-in consent before AI processing, the ability to withdraw that consent, and in-app links to the privacy policy, terms of service, and support resources.

## Technology Stack

| Area | Technologies |
| --- | --- |
| Mobile application | React Native, Expo, TypeScript, Expo Router |
| Native iOS integration | Swift, Expo Modules API, Apple AlarmKit, Expo Notifications |
| Device storage and media | Expo SecureStore, AsyncStorage, Expo Camera, Expo ImageManipulator, Expo FileSystem |
| Backend | Python, FastAPI, Uvicorn, Pydantic |
| Database | PostgreSQL, SQLAlchemy |
| AI and media processing | OpenAI API, OpenCV, NumPy |
| Authentication and security | PyJWT, pwdlib, Argon2, Python cryptographic utilities, SlowAPI |
| Transactional email | Resend, custom-domain email authentication |
| Marketing website | React, TypeScript, Vite, CSS |
| Hosting and DNS | Render, Porkbun, HTTPS, custom domain |
| Testing and CI | pytest, FastAPI TestClient, SQLite test databases, GitHub Actions |
| Mobile build and distribution | Expo EAS Build, EAS Submit, Apple App Store Connect, TestFlight |
| Development and version control | Git, GitHub, Visual Studio Code, pgAdmin |

## System Architecture

The project is organized into three major components: a mobile client, a REST API backed by a relational database, and a public-facing website.

```mermaid
flowchart LR
    Mobile["iOS App<br/>React Native + Expo"] <-->|HTTPS REST API| API["FastAPI Backend<br/>Render"]
    API <-->|SQLAlchemy| DB[("PostgreSQL")]
    API -->|Photo / sampled video frames| AI["OpenAI API"]
    API -->|Verification and reset emails| Email["Resend"]
    Mobile -->|Local reminders and alarms| iOS["iOS Notifications + AlarmKit"]
    Website["React + Vite Website<br/>Render"] -->|Product information and support| Visitors["Website Visitors"]
    GitHub["GitHub Actions"] -->|Automated backend tests| Test["Isolated Test Environment"]
```

### AI Verification Workflow

1. The user creates a commitment and describes the evidence required to complete it.
2. The user captures a photo or a short video. The app compresses photos and applies capture and upload limits.
3. The authenticated client submits the evidence and task identifier to the backend.
4. The server checks task ownership, AI-processing consent, media limits, and the applicable usage quota. The verification instructions are retrieved from the database rather than trusted from the upload request.
5. For photos, the image is submitted to the AI model. For videos, OpenCV extracts up to eight evenly distributed frames, allowing the model to assess visual progression without submitting an entire video to the AI service.
6. The backend interprets the AI response. Only a successful verification can mark the task as completed in PostgreSQL.
7. The app synchronizes the updated task and cancels applicable reminders.

AI is used to evaluate submitted evidence, rather than as a guarantee that an activity occurred exactly as described.

## Security and Privacy

Security was a major focus throughout development. The application uses multiple complementary layers of protection, covering credentials, sessions, API authorization, account recovery, AI usage, media processing, and operational infrastructure.

### Password Security

- Passwords are hashed using **Argon2** through pwdlib's recommended password-hashing configuration, rather than stored in plaintext.
- Server-side password validation requires at least eight characters, including a letter, a number, and a special character.
- Password requirements are enforced during registration, password changes, and password resets, independent of frontend validation.
- Changing a password requires confirmation of the current password. The new password must differ from the current one.
- Login requests are rate-limited to reduce automated password-guessing attempts.
- Invalid email and password combinations receive a generic authentication error.
- Sensitive account operations, including changing an email address and deleting an account, require password confirmation.

### JWT Authentication and Session Management

The application implements a two-token authentication system that balances user convenience with session security.

- **Access tokens:** Signed JSON Web Tokens (JWTs) using HS256, with a 60-minute expiration. Protected endpoints validate the signature, required claims, token type, expiration, user identity, email-verification status, and token version.
- **Refresh tokens:** Cryptographically random tokens with a rolling 30-day expiration. The database stores SHA-256 hashes of refresh tokens instead of the raw token values.
- **Refresh-token rotation:** Each successful refresh generates a new access token and replaces the previous refresh token. The replacement is performed atomically to prevent the same refresh token from being successfully redeemed multiple times.
- **Secure device storage:** Authentication tokens are stored using Expo SecureStore, backed by the platform's secure credential storage.
- **Automatic session renewal:** The authenticated request helper renews expired access tokens and retries unauthorized API requests. Concurrent requests share a single in-flight refresh operation.
- **Session revocation:** Signing out revokes the corresponding server-side refresh session and removes local credentials. Previously issued access tokens have a limited remaining lifetime.
- **Token versioning:** Password changes, password resets, and email changes increment a per-user token version and revoke existing refresh sessions, invalidating previously issued access tokens across devices.
- **Route protection:** Protected mobile routes require a valid session, while authorization is independently enforced on the backend.

### Email Verification and Password Recovery

Transactional authentication emails are delivered through Resend using the verified StayAccountable domain.

- Registration requires email ownership verification before the user can sign in.
- Email verification and password recovery use randomly generated, six-digit, time-limited codes.
- Verification and reset codes expire after ten minutes and are stored as hashes instead of plaintext.
- Code verification uses constant-time hash comparison.
- Successful verification or password reset consumes the corresponding code; newly issued codes replace older ones.
- Per-account failure counters persist in PostgreSQL. Five unsuccessful code attempts trigger a 15-minute lockout for the relevant verification or recovery flow.
- A 60-second per-account sending cooldown limits repeated email requests.
- Additional endpoint-level rate limits protect registration, code verification, code resends, login, refresh, and password recovery.
- Password-reset requests return a generic response for nonexistent accounts and cooldown cases, reducing email-account enumeration through that flow.
- Database transactions and row-level locking protect code issuance and validation against competing requests.
- Changing an email address requires verification of the new address and invalidates existing sessions.
- Domain authentication is configured using DKIM, SPF, and a DMARC monitoring policy.

### API Authorization and User Data Isolation

- Protected endpoints derive the requesting user's identity from a validated access token rather than a client-supplied user ID.
- Task retrieval, modification, deletion, status updates, and AI verification are restricted by task ownership.
- Attempts to access another user's task are rejected.
- Users cannot bypass AI verification by directly submitting a completed status through the task-status endpoint.
- Task descriptions and verification instructions are retrieved from the server-side database during verification.
- Task ownership is checked again before persisting a successful AI result.
- SQLAlchemy provides parameterized database queries, and Pydantic request models validate structured API input.

### Rate Limiting and AI Abuse Prevention

Rate limits are enforced on the backend so that the mobile application's interface is not the sole protection against misuse.

| Operation | Limit |
| --- | --- |
| Login | 10 requests per minute |
| Registration | 5 requests per hour |
| Token refresh | 20 requests per minute |
| Password-reset requests and email-verification resends | 3 requests per 10 minutes |
| Code verification and password-reset submission | 10 requests per 10 minutes |
| AI verification | 5 requests per minute |
| Daily photo verification | 30 attempts per day |
| Daily video verification | 30 attempts per day |

Short-term endpoint limits use IP-based rate limiting. Daily AI quotas are separate, database-backed counters indexed by account, date, and media type. Atomic conditional updates prevent simultaneous requests from exceeding the daily allowance. An attempt is recorded before contacting the AI service, so a failed AI assessment cannot be used to avoid the quota.

Daily AI quotas reset at midnight UTC; daily commitments follow the user's local calendar day.

### Secure Media Processing

- Photo compression reduces upload bandwidth and AI processing overhead.
- The client and backend apply independent media restrictions.
- Supported uploads are restricted to JPEG/PNG images and MP4/MOV videos.
- The backend rejects empty and oversized files before sending them to the AI provider.
- Maximum backend sizes are **10 MB per image**, **20 MB per video**, and **30 seconds per video**.
- Video duration is checked using frame count and frame rate. Only sampled frames are sent to the AI provider.
- Temporary video files and OpenCV capture resources are cleaned up after processing.
- Offline evidence is queued locally rather than treated as a completed task before server verification.

### Privacy, Consent, and Account Deletion

- Explicit, versioned AI-processing consent is stored per account in PostgreSQL.
- Consent is checked by the server before evidence is sent to the third-party AI provider.
- Users can withdraw consent, including for future retries of offline submissions.
- Account deletion requires authentication and confirmation of the user's password.
- Deleting an account removes the user's active database record, associated tasks, refresh sessions, outstanding verification and reset codes, AI consent, and quota records. Limited deletion feedback may be retained.
- Device-side cleanup removes locally cached task data, pending verification media, reminders, and credentials to prevent them from carrying over to another account on the same device.
- The website provides a privacy policy, terms of service, and a dedicated customer support page.

### Infrastructure and Operational Security

- HTTPS protects communication between the mobile app, the hosted API, and the public website.
- Database connections from the hosted backend use Render's private/internal database endpoint.
- External database access is restricted to authorized administrative IP addresses rather than being open to the public internet.
- API keys, database credentials, and JWT signing secrets are configured using environment variables and excluded from version control.
- Application logging was reviewed to reduce exposure of sensitive authentication and verification information.
- Unused SMS-related API endpoints were disabled.
- Database recovery is supported through Render's point-in-time recovery and separately exported backups. An exported backup was secured in an encrypted archive.

## Testing and Quality Assurance

StayAccountable was developed with a combination of automated backend regression testing, direct API testing, database inspection, and real-device testing.

### Automated Tests

An automated suite of **90+ backend tests** was developed using pytest. GitHub Actions runs the suite when code is pushed, helping catch regressions before new changes are deployed.

Tests use isolated SQLite databases and mocked external services where appropriate, so they do not have to modify production user data or make live paid AI requests.

The suite covers:

| Test area | Representative scenarios |
| --- | --- |
| Authentication | Invalid and expired JWTs, protected endpoint access, session invalidation |
| Refresh sessions | Invalid and expired refresh tokens, token rotation, attempts to reuse old tokens, logout revocation |
| Authorization | Reading only one's own tasks; rejecting cross-account edits, deletions, status changes, and verification attempts |
| AI verification | Preventing manual completion, failed verification leaving the task incomplete, successful verification updating persistent state |
| Email and recovery codes | Expiration, lockouts, resend cooldowns, single-use codes, nonexistent-account recovery, password requirements |
| Media restrictions | Oversized photos, oversized videos, excessive video duration |
| Account lifecycle | Password changes, account deletion, removal of associated records |
| Rate limits and quotas | Excessive requests, daily photo/video allowances, separate media counters, quota enforcement |
| Privacy and consent | Consent requirements, persistence, withdrawal, blocking unauthorized AI processing |
| Timezone handling | Local completion dates, daily reset behavior, invalid timezones, UTC fallback |

Automated test runs were verified both locally and through GitHub Actions.

### Integration and Real-Device Testing

The application was also tested against its deployed backend and PostgreSQL database, using an actual iPhone and production TestFlight builds.

Manual testing included account registration and email delivery to different addresses, password recovery, credential changes, login persistence, logout, account deletion, photo and video verification, offline retries, notification and alarm permissions, reminders while the app is closed, reminder cancellation, daily commitments, AI-consent withdrawal, quota enforcement, and website links.

PostgreSQL records were inspected through pgAdmin to verify server-side behavior, including session revocation, consumed codes, verification counters, consent records, and successful task completion.

## Development Process

I built StayAccountable iteratively, with each development phase followed by testing and refinement:

1. **Concept and core prototype:** Designed the accountability workflow and built a mobile interface for commitments, camera capture, and AI-generated verification results.
2. **Full-stack integration:** Connected the React Native application to a FastAPI REST API, PostgreSQL persistence, and the AI verification service.
3. **Authentication and security hardening:** Implemented password hashing, email verification, password recovery, expiring JWTs, refresh-token rotation, session revocation, ownership checks, and abuse prevention.
4. **Reliability and native mobile functionality:** Added native iOS alarms, local notifications, persistent sessions, offline verification retries, media optimization, and local-timezone-aware daily commitments. Developed a custom Swift Expo module to integrate AlarmKit.
5. **Automated quality assurance:** Built a security-focused pytest suite, established GitHub Actions CI, and added regression tests as issues were identified. Used database inspection and real-device tests to verify behavior beyond the UI.
6. **Production infrastructure and website:** Deployed the backend, database, and website on Render; configured the custom domain, HTTPS, transactional email, backups, support forwarding, legal pages, and basic SEO.
7. **Pre-release distribution:** Created production iOS builds with Expo EAS, submitted them to App Store Connect, and tested the app through TestFlight. Iterated on real-device feedback, including notification permissions, camera permission layouts, and daily commitment behavior.

This process gave me practical experience across the full software development lifecycle: mobile and web development, API design, relational data modeling, native platform integration, cloud deployment, security engineering, automated testing, debugging, and preparing a product for public distribution.

## Website and Release

The official StayAccountable website is live at **[https://stayaccountable.app/](https://stayaccountable.app/)**.

It provides a product overview, app screenshots, an explanation of the verification workflow, privacy and legal information, and a support contact.

The mobile app is currently in its pre-release phase, with production builds distributed through TestFlight. Public App Store availability will be announced on the website once the release is ready.

The initial version does not include paid subscriptions. A subscription system and additional features are planned for future iterations.

## Author

**Shahzaib Ahmed** — Software Development Student

Developed as an independent full-stack mobile application, with an emphasis on practical AI integration, backend security, reliable native iOS functionality, and production deployment.
