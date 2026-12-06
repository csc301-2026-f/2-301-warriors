# 301 Warriors

**NOTE**: The partner’s repo already had a D4 tag pointing to unrelated work, so the submission is tagged 301-warriors-D4. 
Here is the snapshot link: [https://github.com/cheapreats/ce/releases/tag/301-warriors-D3](https://github.com/cheapreats/ce/releases/tag/301-warriors-D4)

## Table of Contents

1. [Partner Introduction](#partner-introduction)
2. [Description](#description)
3. [Key Features](#key-features)
4. [Future Product Extensions](#future-product-extensions)
5. [Application Workflow](#application-workflow)
6. [Installation and Instructions for Use](#installation-and-instructions-for-use)
7. [Technology Stack and Architecture](#technology-stack-and-architecture)
8. [Testing](#testing)
9. [Security and Non-Functional Requirements](#security-and-non-functional-requirements)
10. [Project Status](#project-status-as-of-d5)
    - [Feature Status](#feature-status)
    - [Known Limitations](#known-limitations)
11. [Development and Project Maintenance](#development-and-project-maintenance)
    - [Cineplex Development Quick Start](#cineplex-development-quick-start)
    - [Local Development Setup](#local-development-setup)
    - [Managing the Application](#managing-the-application)
    - [Enabling Stripe Link Agent Wallet](#enabling-stripe-link-agent-wallet)
    - [Repository Access and Setup](#repository-access-and-setup)
    - [Coding Standards](#coding-standards)
    - [GitHub Development Workflow](#github-development-workflow)
    - [Deployment and Release Management](#deployment-and-release-management)
    - [Future Maintenance Recommendations](#future-maintenance-recommendations)
12. [License](#license)
13. [Demo and Evaluation Resources](#demo-and-evaluation-resources)
​
## Partner Introduction

**Partner Organization**: Savi Finance, Personal Finance & Budget App

**Primary Point of Contact**:

 * Name: Ralph Maamari
 * Email: `ralphpalxyz@gmail.com`
 * Title: Co-founder and CEO of Savi Finance

**About Savi Finance**:

Savi Finance is a Toronto-based personal finance technology company focused on helping people take control of their financial future. Its platform brings financial accounts, spending insights, goals, and planning tools together in one place, with AI-powered features designed to make financial management simpler and more accessible.

## Description

### Problem 

Traditional movie-booking platforms require users to navigate multiple pages to discover movies, compare theatres and showtimes, select seats, and review their bookings. This process can be time-consuming, particularly for users with specific preferences or recurring movie-going habits.

### Our Solution

Our project introduces an AI-powered Cineplex booking concierge as a new feature within Savi Finance. Through natural conversation, users can discover movies, explore nearby theatres, find showtimes, and select seats without manually navigating the Cineplex website.

The agent interprets user requests, incorporates saved preferences, and coordinates interactions with Cineplex through browser automation. Users retain control over their selections and can review their booking summary before proceeding.

The goal is to make movie discovery and booking more conversational, personalized, and accessible while integrating the experience into Savi Finance's existing platform.
​
## Key Features
### Conversational Movie Discovery
- Discover movies currently playing at Cineplex theatres.
- Search using natural-language preferences, including location, genre, occasion, and preferred viewing time.
- Receive personalized movie recommendations.

### Personalized Booking Preferences
- Save preferences such as preferred theatre, ticket quantity, movie format, and seating preferences.
- Incorporate saved preferences into future booking requests.
- Review and override saved preferences for individual bookings.

### Theatre, Movie, and Showtime Selection
- Explore available theatres, movies, and showtimes.
- Filter options by date, format, and other preferences.
- Refine an existing search conversationally without restarting the workflow

### Automatic and Manual Seat Selection
- Automatically select available seats based on ticket quantity and seating preferences.
- Manually select seats using an interactive seating map.
- Switch between standard and D-BOX seating.
- View available, occupied, and accessible seats with corresponding labels.

### Booking Summary
- Review the complete order breakdown, including ticket quantities, individual ticket prices, fees, taxes, and total cost.
- Modify booking selections directly through chat and refresh the quote to reflect the latest selections and pricing before proceeding to checkout.

### Checkout and Stripe Payment Processing
- Review the booking summary and current Cineplex pricing before checkout.
- Initiate the Stripe-integrated hosted payment workflow.
- Display payment availability and transaction states, including pending, successful, declined, cancelled, and expired states.
- Real-user payment completion is currently unavailable. See [Known Limitations](#known-limitations).

### Booking Confirmation and Digital Tickets
- Retrieve and display booking details for bookings that have already been successfully completed through Cineplex.
- Display the confirmed movie, theatre, showtime, seats, and ticket information.
- Distinguish between completed payments and confirmed bookings.
- Automatic booking confirmation following a new payment is not yet fully implemented.

### CAPTCHA and Bot-Detection Handling
- Detect provider-side CAPTCHA and bot-detection challenges.
- Capture challenge screenshots and provide Browserbase Live View for human intervention.
- Verify challenge resolution on the backend before resuming the original operation.

## Future Product Extensions

The following capabilities are potential extensions for future development:

- **Recurring Auto-Booking:** Allow users to save recurring movie-going
  preferences and prepare booking proposals automatically.
- **Group Booking Coordination:** Allow users to invite friends,
  coordinate confirmations, and manage group payments.
- **Coupons, Vouchers, and Credits:** Surface eligible discounts and
  allow users to apply them during checkout.

## Application Workflow

1. **Movie Discovery:** Find movies playing at Cineplex theatres based on location, date, and preferences.
2. **Theatre and Showtime Selection:** Explore available theatres, movies, and showtimes, refining the search conversationally.
3. **Preference and Seat Selection:** Apply saved preferences, automatically select seats, or manually choose seats using the interactive seating map.
4. **Booking Review:** Review the selected movie, theatre, showtime, seats, ticket quantities, and complete pricing breakdown.
5. **Payment:** Proceed through the Stripe-hosted payment workflow where the required integration is available. Real-user payment completion is currently unavailable in the evaluation build.
6. **Booking Confirmation:** Retrieve and display Cineplex confirmation details and digital tickets for bookings that have already been successfully completed.

### Example Screenshots:

#### Movie Discovery and Saved Preferences

<p align="center">
  <img src="deliverables/D3/movie-discovery.jpg" alt="Movie discovery request and search results" width="250">
  <img src="deliverables/D2/usecase_ex2.png" alt="User setting saved preferences for the agent" width="250">
</p>

<p align="center">
  <em>Left: A user request and the movie discovery results generated from it.</em><br>
  <em>Right: The user setting preferences for the agent to remember for future bookings.</em>
</p>

#### Seat Selection

<p align="center">
  <img src="deliverables/D3/seat_selection.jpg" alt="Savi's recommended seat selection based on the user's preferences" width="250">
  <img src="deliverables/D3/seat_map.jpg" alt="Cineplex seating map showing available, occupied, and accessible seats" width="250">
  <img src="deliverables/screenshots/tell_me_more_seats.jpg" alt="Additional details about Savi's seat recommendations" width="250">
</p>

<p align="center">
  <em>Left: Savi's recommended seat selection based on the user's preferences.</em><br>
  <em>Centre: The seating map where users can change their seats.</em><br>
  <em>Right: Additional details about Savi's seat recommendations.</em>
</p>

#### Booking Summary and Continue to Payment

<p align="center">
  <img src="deliverables/screenshots/booking_summary.jpg" alt="Booking summary displaying the selected movie, theatre, showtime, seats, and ticket pricing" width="250">
  <img src="deliverables/screenshots/continue_to_payment.jpg" alt="Option to continue to payment" width="250">
</p>

<p align="center">
  <em>Left: Booking summary with selected movie, showtime, seats, and pricing.</em><br>
  <em>Right: Option to continue to payment.</em>
</p>

#### Payment and Booking Confirmation

<p align="center">
  <img src="deliverables/screenshots/payment.jpg" alt="Checkout pop-up before proceeding to external payment page" width="250">
  <img src="deliverables/screenshots/booking_confirmation.jpg" alt="Cineplex booking confirmation displaying confirmed booking details" width="250">
</p>

<p align="center">
  <em>Left: Checkout pop-up before redirecting to the external payment page.</em><br>
  <em>Right: Booking confirmation displayed after the booking process.</em>
</p>


## Installation and Instructions for Use

### Requirements
- An Android device or Android emulator
- Internet access
- The provided evaluation APK

Open the [direct download for the D4 grading APK](https://expo.dev/artifacts/eas/oKrCdWkvnugosX5FP3chdLLyGrl0xxvbABVoYdhG2mA.apk) in an **incognito or private browser window**.

If the Expo link is unavailable, download the APK from the [permanent Google Drive folder](https://drive.google.com/drive/folders/18oLroVJ1FSZAeyT1YzrUDWLdQUCYs5B4?usp=sharing).

You can also scan the QR code to open the download on your Android device:

![D4 grading APK download QR code](deliverables/d4qrcode.png)

**Android device:** 
1. Download the APK.
2. Open the downloaded file.
3. Follow the installation prompts.
4. Launch Savi Finance.

**Mac using an Android emulator:**
1. Open Android Studio.
2. Navigate to Virtual Device Manager.
3. Start an Android emulator.
4. Drag the downloaded APK onto the running emulator window.
5. Launch Savi Finance.

The app opens signed in to a **demo account**. Internet access is required. The APK does not run on iPhones or the iOS Simulator.

### 1. Open Ask Savi

Select the **Ask Savi** tab at the bottom of the screen.

### 2. Movie Discovery
**Use the suggestion chips to test this build.** Manually typed requests currently return the default AI response due to an LLM issue.

Tap one of the following suggestion chips:
- Movies near me
- Theatres in Waterloo
- Movies tonight
- Pick a movie for me

Review the displayed **theatre, movie, and showtime options**.

Select a theatre from the search results to view its available movies and showtimes. Savi automatically recommends a suitable movie, showtime, and seats based on your request. Select `Other Movies` to explore alternative movie and showtime options.

### 3. Seat Selection
After selecting a theatre, movie, and showtime, Savi automatically selects the best available seats based on the number of tickets.

To change the selection:
1. Click `Change Seats`.
2. Choose your preferred seats on the seating map.
3. Optionally switch to D-BOX seating.
4. Review the seating map, which indicates available, occupied, and accessible seats, with labels explaining each category.
5. Click `Use These Seats`, then click `Save` to proceed to the final booking summary.

### 4. Booking Summary and Checkout
Review your booking details before proceeding:

1. **Review Pricing**: View adult and child ticket quantities, individual ticket prices, fees, taxes, and the total cost.
2. **Edit Your Selection**: Click `Edit` to modify your booking:
   - Changing the theatre, movie, or showtime restarts the selection process.
   - Modifying seats or adult/child ticket quantities prompts you to select seats again.
3. **Continue to Payment**: Click `Continue to Payment` to initiate the Stripe-hosted payment workflow, if payment integration is available.

**Payment limitation:** Real-user payment completion is currently unavailable because additional partner-side Stripe authorization and production configuration are required. The evaluation build is not production-ready for payments.

### 5. Booking Confirmation

For an existing, successfully paid booking, the application can retrieve and display its available Cineplex confirmation details.

**Note:** Automatic booking confirmation following a new payment is not yet fully implemented. A pending payment does not mean that a booking has been confirmed.

See [Known Limitations](#known-limitations) for more details.

## Technology Stack and Architecture

The project extends the existing Savi Finance codebase by integrating mobile application functionality, backend services, and browser automation to support the Cineplex booking concierge.

### Technology Stack

| Component | Technologies |
|---|---|
| Mobile Application | React Native, TypeScript, Expo, Styled Components |
| Backend / API | Go |
| Database | MongoDB |
| Browser Automation | Browserbase, Playwright |
| Execution Coordination | Redis |
| Build and Testing | Bazel, Jest, Node.js, Python |
| Chrome Extension | HTML, CSS, JavaScript |

### System Components

**Mobile Application (`sba-mobile/`)**

Provides the Ask Savi interface, movie discovery experience, interactive seating map, booking summary, and checkout experience. It communicates with backend services to retrieve movie and booking information and display payment and booking updates.

**Backend API (`sf1/api/`)**

Handles application requests, coordinates AI tool execution, and processes Cineplex-related responses. It also handles structured errors returned by the browser worker and coordinates the booking workflow.

**Cineplex Browser Worker (`sf1/cineplex-browser-worker/`)**

Interacts with the external Cineplex website through browser automation. It handles theatre discovery, showtime retrieval, seat information extraction, and provider-side CAPTCHA and bot-detection challenges.

**Execution Coordination**

Redis-based coordination and browser session management support browser automation workflows, challenge tracking, and recovery when interactions with Cineplex are interrupted.

### Main Integration Flow

1. **User Request:** The user submits a movie discovery or booking request through Ask Savi.
2. **Backend Processing:** The backend processes the request and invokes the appropriate Cineplex AI tool.
3. **Browser Automation:** The Cineplex browser worker interacts with the external website to retrieve movie, theatre, showtime, and seat information.
4. **Application Response:** The backend processes the retrieved information and returns it to the mobile application.
5. **Checkout:** The user reviews the booking summary and proceeds through Stripe's hosted payment workflow.
6. **Confirmation:** The application retrieves and displays the completed booking and digital ticket information.

## Testing

The project includes automated tests covering backend functionality, browser automation, seat-map processing, and mobile application components.

### Testing Frameworks

- Go testing package, executed through Bazel.
- Node.js test scripts.
- Python unittest.
- Jest for the React Native application.

### Run Automated Tests

No external credentials are required for the following automated tests.

From `sf1/`:

```bash
bazel test //api/rpc/handlers/send_ai_chat_message/... //cineplex-browser-worker/...
node cineplex-browser-worker/seat_preview_dom_test.mjs
python3 -B -m unittest discover -s cineplex-browser-worker -p run_live_seats_test.py
```

Run the mobile application tests:

```bash
cd sba-mobile && npm ci && npm test -- ask-savi
```

Each command prints the passing and failing tests. The Bazel and Jest suites also run in CI on pull requests (`.github/workflows/ci_pr.yaml`).

### Test Coverage

| Area | Tests |
|---|---|
| Seat map extraction, normalization and validation | `sf1/api/rpc/handlers/send_ai_chat_message/cineplex/seat_map_test.go`, `sf1/cineplex-browser-worker/seat_map_test.go`, `seat_preview_test.go` |
| Saved-page replay: normalized showtimes match the real Cineplex page they came from | `sf1/cineplex-browser-worker/saved_page_replay_test.go` |
| Seat preview reading different page structures | `sf1/cineplex-browser-worker/seat_preview_dom_test.mjs` |
| Live-test runner safety (opt-in only, credentials stay private) | `sf1/cineplex-browser-worker/run_live_seats_test.py` |
| End-to-end mock payment and booking integration | `scripts/cineplex-payment-demo.test.mjs`, `sba-mobile/services/fixtures/cineplexPaymentLoopback.spec.ts`, `sba-mobile/services/fixtures/cineplexPaymentDemo.spec.ts`, `sf1/api/rpc/handlers/send_ai_chat_message/cineplex/mock_payment_orchestration_test.go`, `sf1/api/rpc/handlers/send_ai_chat_message/cineplex/booking_flow_test.go`, `sf1/cineplex-browser-worker/post_payment_verification_test.go` |
| `cineplex_discovery` AI tool (inputs, outputs, error codes) | `sf1/api/rpc/handlers/send_ai_chat_message/tools/cineplex_discovery_test.go` |
| Ask Savi showtime, theatre and chat cards | `sba-mobile/components/ask-savi/*.spec.tsx` |

### Optional Live End-to-End Test

This test calls the real Cineplex site through Browserbase. It covers theatre and showtime discovery, live seat retrieval, and backend normalization of the seat map. It uses one paid Browserbase session, so it is optional and is not part of CI.

#### Requirements:

- Bazel or Bazelisk available on PATH.
- Linux or WSL environment.
- Browserbase API credentials.

From `sf1/`:

```bash
export BROWSERBASE_API_KEY=<your key>
export BROWSERBASE_PROJECT_ID=<your project id>
CINEPLEX_LIVE_PRODUCTION_SEATS=1 python3 cineplex-browser-worker/run_live_seats.py
```

The script builds the worker test, runs it, then validates the result with the backend's production `DecodeSeatMapResult`. The last line is the result:

- `RESULT: PASS`: the live seat map was retrieved and passed backend validation.
- `RESULT: UNAVAILABLE` (exit code 2): Cineplex blocked the request or no suitable showing was found. This is not a code failure, so run it again later.
- `RESULT: FAIL`: setup or validation failed, and the message says which step.
- `RESULT: SKIP`: the opt-in variable `CINEPLEX_LIVE_PRODUCTION_SEATS=1` was not set, so nothing ran.

Optional: `CINEPLEX_LIVE_SELECTION=first` (default) or `alternate` chooses which suitable showing is used. Do not set `CINEPLEX_PREVIEW_URL` or `CINEPLEX_TARGET_SHOWTIME_ID`, because the script refuses to run with them.

## Security and Non-Functional Requirements

### Accessibility

We considered mobile accessibility by aiming to make the movie discovery and booking workflow clear and easy to navigate. The interface uses clear labels and visual indicators to distinguish available, occupied, and accessible seats. We also included a zoom-in feature that allows users to view the seating map more closely when selecting their seats.

<p align="center">
  <img src="deliverables/D3/labels.jpg" alt="Seat selection interface with labels and visual indicators" width="250">
  <img src="deliverables/D3/zoom1.jpg" alt="Seating map showing the zoom-in option" width="250">
  <img src="deliverables/D3/zoom2.jpg" alt="Zoomed-in seating map with zoom-in and zoom-out options" width="250">
</p>

<p align="center">
  <em>Left: Seat labels and visual indicators.</em><br>
  <em>Centre: Seating map with the zoom-in option.</em><br>
  <em>Right: Enlarged seating map with zoom-in and zoom-out controls.</em>
</p>

### CAPTCHA and Bot-Detection Handling

Interactions with external websites can be interrupted by provider-side bot-detection mechanisms, including CAPTCHA challenges.

To address this, the Cineplex browser worker implements structured challenge handling:

1. **Challenge Detection**: The worker detects provider-side blocking and identifies when an interactive challenge is required.
2. **Challenge Tracking**: The backend creates a PendingChallenge record containing the challenge ID, booking session, browser session, original operation, status, and expiration time.
3. **Human Intervention**: A screenshot and Browserbase Live View URL are returned to support manual challenge resolution.
4. **Backend Verification**: The backend checks browser session ownership and independently verifies that the challenge has been resolved.
5. **Operation Recovery**: Once verified, the original operation can be replayed.

The frontend cannot independently mark a CAPTCHA as successfully resolved.

### Security and Data Handling

The Cineplex integration incorporates backend validation and secure credential management to protect browser automation sessions and prevent unauthorized challenge resolution.

Key security measures include:

- **Session Ownership Validation:** Validates browser session ownership before processing a pending challenge.
- **Backend Challenge Verification:** Independently inspects browser state and verifies challenge resolution before resuming an operation.
- **Environment-Based Credentials:** Loads sensitive service and Browserbase credentials from environment variables rather than hardcoding them in source code.
- **Challenge Expiration:** Tracks challenge expiration to prevent stale challenges from being reused.

### Code Examples

#### CAPTCHA Detection and Response

The worker detects provider-side CAPTCHA and bot-detection challenges and routes blocked requests to the challenge-handling logic, returning a structured error response.

In `sf1/cineplex-browser-worker/handlers.go`, function `SearchTheatres`:

```go
if out["providerBlocked"] == true {
    return nil, h.blockedChallengeError(c, s, p)
}
```

#### Challenge Tracking

When an interactive challenge is detected, the backend creates and stores a PendingChallenge record containing the challenge ID, session information, original operation, status, and expiration time.

In `sf1/cineplex-browser-worker/handlers.go`, function `blockedChallengeError`:

```go
record := PendingChallenge{
		ID:                id,
		BookingSessionID:  c.Envelope.BookingSessionID,
		BrowserSessionID:  c.Envelope.BrowserSessionID,
		ProviderSessionID: s.SessionID,
		Operation:         c.Envelope.Command,
		Payload:           payload,
		Status:            ChallengePending,
		CreatedAt:         createdAt,
		ExpiresAt:         expiresAt,
	}
	if err := h.Challenges.Create(record); err != nil {
		return blocked
	}

	blocked.ChallengeID = id
	blocked.CaptchaScreenshot = screenshot
	blocked.LiveViewURL = h.challengeLiveView(ctx, c, record)
	return blocked
```

#### Backend Verification

In `sf1/cineplex-browser-worker/handlers.go`, the `CompleteChallenge` function validates browser session ownership, inspects the browser state, and independently verifies that the CAPTCHA challenge has been resolved before replaying the original operation.

```go
if s.SessionID != record.ProviderSessionID {
    return h.finishChallenge(c, record, ChallengeExpired, "BROWSER_SESSION_REPLACED")
}

browserState, stateErr := h.inspectCaptchaBrowser(
    verifyCtx,
    c,
    s,
    record.Operation,
)

if browserState.ChallengeVisible {
    return pending()
}

verified, verifyErr := h.CaptchaVerifier.Verify(verifyCtx, browserState)
if verifyErr != nil {
    return fail(asCommandError(verifyErr, ErrProviderUnavailable))
}
if !verified {
    return fail(&CommandError{Code: ErrChallengeFailed})
}
```

#### Credential Configuration

In `sf1/cineplex-browser-worker/core.go`, in function `ParseConfig`, the worker loads its service authentication secret and Browserbase credentials from environment variables and validates that the required service secret is configured.

```go
c := Config{
    Environment:  strings.TrimSpace(env["ENVIRONMENT"]),
    ServiceSecret: strings.TrimSpace(env["CINEPLEX_BROWSER_WORKER_SERVICE_SECRET"]),
    Version:      strings.TrimSpace(env["CINEPLEX_BROWSER_WORKER_VERSION"]),
    Provider:     strings.TrimSpace(env["CINEPLEX_BROWSER_WORKER_PROVIDER"]),
}

if c.ServiceSecret == "" || len(c.ServiceSecret) < 16 {
    return Config{}, fmt.Errorf("CINEPLEX_BROWSER_WORKER_SERVICE_SECRET is required")
}

c.BrowserbaseAPIKey = strings.TrimSpace(env["BROWSERBASE_API_KEY"])
c.BrowserbaseProjectID = strings.TrimSpace(env["BROWSERBASE_PROJECT_ID"])

if c.Provider == "browserbase" && (c.BrowserbaseAPIKey == "" || c.BrowserbaseProjectID == "") {
    return Config{}, fmt.Errorf("Browserbase configuration is required")
}
```

## Project Status (as of D5)

### Feature Status

| Feature | Status | Notes |
|---|---|---|
| Movie, theatre, and showtime discovery | Implemented with limitations | Suggestion chips work; typed requests may return a default AI response |
| Saved booking preferences | Implemented | Preferences can be applied and overridden |
| Automatic seat selection | Implemented | Uses ticket quantity and seating preferences |
| Manual seat selection | Implemented | Includes standard and D-BOX seating |
| Live Cineplex pricing | Implemented | Retrieves pricing from Cineplex checkout review |
| Booking summary and quote refresh | Implemented | Users can review selections and refresh pricing |
| CAPTCHA handling | Implemented | Supports detection, screenshot capture, Browserbase Live View, and backend verification |
| Stripe payment integration | Partially implemented | Real-user payment completion is unavailable pending partner-side authorization and production configuration |
| Booking confirmation read-back | Partially implemented | Can retrieve details for an already-paid booking |
| Automatic payment-to-booking handoff | Not implemented | Requires further integration work |

### Known Limitations

- **Real-user payments are unavailable:** Stripe Link Agent Wallet production authorization is still pending. The existing mock payment flow is intended for automated tests only.
- **Typed chat requests:** Some manually typed requests return a default AI response. The predefined movie-discovery suggestion chips provide the supported evaluation path.
- **Cineplex bot detection:** Provider-side challenges may interrupt browser automation and require human intervention. An in-progress challenge may be lost if the worker restarts.
- **Automatic payment-to-booking handoff:** The complete automatic transition from successful payment to booking confirmation remains unfinished.
- **Booking-related suggestion chips:** Additional booking-specific suggestion chips have not been implemented.
- **Feature flags:** Cineplex worker functionality can be disabled through the relevant `CINEPLEX_BROWSER_WORKER_*_ENABLED` environment variables.

See [`sf1/cineplex-browser-worker/README.md`](sf1/cineplex-browser-worker/README.md) for additional worker-specific implementation and operational details.

## Development and Project Maintenance

This project builds on Savi Finance's existing codebase. Future developers should understand the existing architecture and conventions before modifying shared application components.
​
### Cineplex Development Quick Start

For developers continuing work on the Cineplex integration, follow this setup order:

1. Obtain authorized access to the `cheapreats/ce` repository and the required Savi development services.
2. Install root dependencies using `npm ci`.
3. Start the local development environment using `make dev-up`.
4. Configure and start the Cineplex browser worker using the required environment variables.
5. Configure the backend API to connect to the worker's local address and matching service secret.
6. Install the mobile application's dependencies and configure its local API target.
7. Run the relevant backend, worker, and mobile automated tests before making changes.

**Credential ownership:** Savi Finance must provide or authorize access to Browserbase, Stripe, Expo/EAS, and any other required service accounts. Never commit API keys, service secrets, payment credentials, or production environment files to the repository.

See [Local Development Setup](#local-development-setup) for detailed installation commands and configuration instructions.

### Local Development Setup

#### Prerequisites

- **Node.js 24** : pinned for CI in `.github/workflows/ci_pr.yaml`.
- **Bazel via [Bazelisk](https://github.com/bazelbuild/bazelisk)** : Bazelisk reads the pinned version in `sf1/.bazelversion` (currently `9.0.0`) automatically. Go itself does not need to be installed separately; Bazel manages the Go toolchain (`sf1/go.mod` pins `go 1.26.0`).
- **Docker and Docker Compose** : runs `dev/docker-compose.yml` (MongoDB, Redis, Mailpit, MinIO, third-party fakes).
- **Python 3** : used by some backend scripts (e.g. `cineplex-browser-worker/run_live_seats.py`). TODO: confirm the minimum supported version; it is not pinned in the repo.
- An Android/iOS simulator or device for `sba-mobile`.

#### 1. Install root tooling

```bash
npm ci
```

#### 2. Start MongoDB and Redis (plus the rest of the local stack)

`make dev-up` starts Dockerized MongoDB (port 27017) and Redis (port 6379) alongside Mailpit, MinIO, `sf1/api`, and `sf1/hosted-mcp`:

```bash
make dev-up      # blocking : run in a dedicated terminal
make dev-status  # from a second terminal; verify services are healthy
make dev-down    # stop when finished
```

It creates `sf1/api/.env` and `sf1/hosted-mcp/.env` from the tracked templates in `dev/env/` if they don't already exist. See [`dev/README.md`](dev/README.md) for the full service/port list and `DEV_PORT_OFFSET` for running a second stack.

#### 3. Run the sf1 API

`make dev-up` already starts `sf1/api`. After changing backend code, rebuild and restart just that service (data is preserved):

```bash
make dev-restart-api
```

#### 4. Run the cineplex-browser-worker

This service is not part of the `make dev-up` stack (there is no `dev/env/` template for it). Run it directly from `sf1/`:

```bash
cd sf1
bazel run //cineplex-browser-worker/cmd/server:server
```

It reads its configuration from the process environment (`sf1/cineplex-browser-worker/core.go`); TODO: there is no checked-in `.env.example` for this service, so provide these directly or in your own untracked `.env`:
- `PORT`, `ENVIRONMENT`
- `CINEPLEX_BROWSER_WORKER_SERVICE_SECRET` (required, 16+ characters)
- `CINEPLEX_BROWSER_WORKER_PROVIDER` (`browserbase` requires `BROWSERBASE_API_KEY` and `BROWSERBASE_PROJECT_ID`)
- `CINEPLEX_BROWSER_WORKER_LIVE_LOGIN_ENABLED`, `CINEPLEX_BROWSER_WORKER_PUBLIC_DISCOVERY_ENABLED`, `CINEPLEX_BROWSER_WORKER_TICKETING_ENABLED`
- `REDIS_ADDR` (must point at the Redis started by `make dev-up`, e.g. `127.0.0.1:6379`)

To let `sf1/api` reach it, set `CINEPLEX_BROWSER_WORKER_URL` (the worker's local address) and a matching `CINEPLEX_BROWSER_WORKER_SERVICE_SECRET` in `sf1/api/.env` (`sf1/api/rpc/handlers/send_ai_chat_message/cineplex/config.go`).

#### 5. Run sba-mobile against the local backend

```bash
cd sba-mobile
npm ci
npx expo start --dev-client
```

This requires an installed native development build on your simulator/device first (see [mobile setup guide](sba-mobile/README.md)); Metro alone does not rebuild native code.

Copy `sba-mobile/.env.example` to `sba-mobile/.env` and set **`EXPO_PUBLIC_API_TARGET`**, which selects which backend the app talks to (`sba-mobile/shared/utils/env.ts`):
- `local` : same-machine simulator, talks to `localhost`.
- `local_host` : physical device on your LAN; also set `EXPO_PUBLIC_API_HOST_IP` to your machine's LAN IP.
- `prod` : production (default).

`EXPO_PUBLIC_RPC_URL` overrides the resolved API origin directly (`sba-mobile/api/endpoints.ts`). Running `make dev-mobile` (`node dev/oidc.mjs mobile`) after `make dev-up` writes this automatically into an ignored `sba-mobile/.env.local` for local OAuth. `EXPO_PUBLIC_*` variables are inlined at bundle time : restart Metro with `--clear` after editing them.

### Managing the Application

Continuing this project requires accounts/access for the following services, already used by the existing Savi Finance codebase:

- **Browserbase** : hosts the Cineplex browser-automation sessions (`sf1/cineplex-browser-worker/`).
- **Stripe** : processes checkout payments (`sf1/api/stripe/`, `sf1/api/webhooks/stripe/`).
- **Expo / EAS** : builds and distributes the mobile app (`sba-mobile/`).
- **MongoDB** : primary application database.
- **Redis** : caching and event coordination for `sf1/api`.

Required environment variable names (set by Savi Finance):

| Service | Variable | Used in |
|---|---|---|
| Browserbase | `BROWSERBASE_API_KEY`, `BROWSERBASE_PROJECT_ID` | `sf1/cineplex-browser-worker/core.go` |
| Browserbase worker | `CINEPLEX_BROWSER_WORKER_SERVICE_SECRET` | `sf1/cineplex-browser-worker/core.go` |
| Stripe | `STRIPE_SECRET_KEY`, `STRIPE_API_BASE` | `sf1/api/stripe/client.go` |
| Stripe webhooks | `STRIPE_WEBHOOK_SECRET`, `STRIPE_CONNECT_WEBHOOK_SECRET` | `sf1/api/webhooks/stripe/handler.go` |
| MongoDB | `MONGODB_URI` (or `MONGO_URI` / `MONGO_URL`) | `sf1/config/env.go`, read by `sf1/api/cmd/server/main.go` |
| Redis | `REDIS_ADDR` | `sf1/api/cmd/server/main.go` |
| Expo/EAS (CI builds) | `EXPO_TOKEN` | `sba-mobile/e2e/README.md` |

### Enabling Stripe Link Agent Wallet

See [Project Status: Known Limitations](#known-limitations) for what this blocks today.

1. **Submit Stripe's Link Agent Wallet OAuth application.** Stripe reviews this manually; Savi Finance should not expect approval until roughly early 2027.
2. **Receive a `client_id` and `client_secret` from Stripe** once approved.
3. **Set the environment variables the code already reads** : `sf1/api/linkwallet/config.go` loads these from the process environment, so no code change is needed to supply them:
   - `LINK_CLIENT_ID`, `LINK_CLIENT_SECRET` : the issued OAuth credentials.
   - `LINK_PUBLISHABLE_KEY` : must start with `pk_test_` or `pk_live_`.
   - `LINK_REDIRECT_URI` : HTTPS (or `http://localhost`/`127.0.0.1` for local dev), path exactly `/link/oauth/callback`, no query string.
   - `LINK_NATIVE_RETURN_URI` : HTTPS, distinct from `LINK_REDIRECT_URI`, required for the mobile native OAuth return.
   - `LINK_OAUTH_ENABLED=true` to turn the integration on at all (`config.go` rejects the other values above unless this is also set).
   - `CINEPLEX_LINK_HOSTED_SPEND_ENABLED=true` and `CINEPLEX_LINK_FOUNDATION_ENABLED=true` to let `sf1/api` wire the hosted spend/payment path (`FlowTracker.ConfigureLinkPayment`, `hosted_spend.go`); both default to `false` (see `dev/env/sf1-api.env`).
4. **Code change still required before going live**, independent of the above: `sf1/api/linkwallet/config.go`'s `validate()` currently hard-rejects any configuration where `LINK_TEST_MODE=false`, or where `CINEPLEX_LINK_BROWSER_HANDOFF_ENABLED`/`CINEPLEX_LINK_LIVE_SUBMISSION_ENABLED` are `true` (comment: *"Hosted merchant execution remains unavailable"*). Setting env vars alone keeps the integration in Stripe test mode. Lifting that gate for real purchases is a deliberate code change, not a config change.
5. **Separately, before any real card is used to pay Cineplex**, `sf1/cineplex-browser-worker/README.md` ("Hosted activation review") requires written provider/merchant authorization and a payment-data/PCI review : track this alongside the OAuth approval, not after it.
6. **Testing once enabled (test mode):** with `LINK_OAUTH_ENABLED=true`, `LINK_TEST_MODE=true` (the default), and the other `LINK_*`/`CINEPLEX_LINK_*` variables above set to Stripe test-mode values, exercise the mobile checkout flow against the local stack (`make dev-up`) : the wallet-connect step should report status `CONNECTED` instead of `BACKEND_UNAVAILABLE`, and `sba-mobile`'s payment status should report `Integration: "AVAILABLE"` (`mobile_payment.go`) instead of `"UNAVAILABLE"`.

### Coding Standards

We follow the existing conventions of the Savi Finance codebase.

- Use idiomatic Go and TypeScript/React Native conventions.
- Use descriptive variable, function, and component names.
- Keep functions and components focused and maintainable.
- Follow the existing repository structure.
- Format and lint code using the tools configured in the relevant project.
- Include appropriate automated tests when introducing or modifying functionality.
- Avoid introducing unnecessary dependencies or duplicating existing functionality.

### GitHub Development Workflow
The team uses `main` as the stable integration branch. Development should take place on separate feature branches rather than directly on main.

Branch naming conventions:
- feat/cineplex-<feature-name>
- fix/cineplex-<issue-name>
- docs/cineplex-<change-name>

**Pull request process**:

- Create a development branch from the latest main.
- Implement the required changes.
- Run the relevant automated tests.
- Push the branch to GitHub.
- Open a pull request targeting main.
- Request a review from at least one other contributor.
- Address review feedback and resolve merge conflicts.
- Ensure relevant CI checks pass.
- Merge the approved pull request into main.

### Deployment and Release Management

The expected development and release workflow is:

`Development Branch → Pull Request → Code Review → Automated Testing → main → Deployment`

Only reviewed and approved changes should be merged into main and made eligible for deployment.

**Current Deployment Status**: The Cineplex integration has been implemented and is available in the team's evaluation build for testing and demonstration. However, it has not yet been fully deployed or enabled in the production Savi Finance application for real users. Further testing, partner-side configuration, and integration work are required before production release.

The existing Savi deployment infrastructure should be used when releasing changes. Future developers should coordinate with Savi Finance to obtain the appropriate deployment permissions, environment configuration, and release procedures.
​
### Future Maintenance Recommendations 

To support continued development by Savi Finance or another engineering team:

- **Maintain documentation**: Update the README whenever application workflows, supported features, or setup requirements change.
- **Preserve test coverage**: Add regression tests when modifying Cineplex interactions, seat-map extraction, or challenge-handling logic.
- **Monitor external dependencies**: Cineplex may change its website structure or introduce new bot-detection mechanisms. Browser automation should be tested when these changes occur.
- **Protect credentials**: Use authorized environment-based configuration and rotate credentials when necessary.
- **Review dependencies**: Keep application dependencies and testing tools compatible with the existing codebase.
- **Maintain CI**: Ensure automated tests continue running on pull requests.
- **Document architectural changes**: Explain new integrations, API contracts, and changes to the browser automation workflow for future contributors.
  
 ## License
​
This project uses the **MIT License** for code authored by the CSC301 team. We chose MIT because it is a simple and permissive license that allows others to use, modify, and distribute our code while preserving attribution and the original license notice.

This license applies only to code owned by the student team. Any pre-existing Savi Finance code, third-party libraries, or external dependencies remain subject to their original licenses and ownership terms.

## Demo and Evaluation Resources

**Video Walkthrough**:
[Watch the D5 app demo](VIDEO_LINK)

**Permission: Athena sample**
- Partner: Ralph Maamari, December 5, 2026, by email reply.
- "I agree", Samaah Abdullah, December 5, 2026.
- "I agree", Jeremy Chan, December 5, 2026.
- "I agree", Akram Klai, December 5, 2026.
- "I agree", Tarun Kalyanasundaram, December 5, 2026.
- "I agree", Yuan Lu, December 5, 2026.
- "I agree", Zainab Siddiqui, December 5, 2026.
- "I agree", Aadya Uniyal, December 5, 2026.

**Interactive Mockup**:
[View our mockup](deliverables/D1/mockup.md)

**D4 Evaluation Build**:
[Download the grading APK for D4](https://expo.dev/artifacts/eas/oKrCdWkvnugosX5FP3chdLLyGrl0xxvbABVoYdhG2mA.apk)

For installation, testing, and usage instructions, see [Installation and Instructions for Use](#installation-and-instructions-for-use) and [Testing](#testing) above.
