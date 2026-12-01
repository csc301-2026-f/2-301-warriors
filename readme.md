# 301 Warriors

**NOTE**: The partner’s repo already had a D4 tag pointing to unrelated work, so the submission is tagged 301-warriors-D4. 
Here is the snapshot link: [https://github.com/cheapreats/ce/releases/tag/301-warriors-D3](https://github.com/cheapreats/ce/releases/tag/301-warriors-D4)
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
- Complete the checkout process through a Stripe-integrated payment workflow.
- Review and confirm payment details through Stripe's hosted payment experience.
- Handle payment states, including pending, successful, declined, cancelled, and expired transactions.

### Booking Confirmation and Digital Tickets
- Retrieve booking confirmation details following a successful payment and booking.
- Display the confirmed booking information, including the selected movie, theatre, showtime, seats, and ticket details.
- Provide users with digital ticket information so they can reference their completed bookings.
- Ensure users can distinguish between pending payments and successfully confirmed bookings.

### CAPTCHA and Bot-Detection Handling
- Detect provider-side CAPTCHA and bot-detection challenges.
- Capture challenge screenshots and provide Browserbase Live View for human intervention.
- Track pending challenges and verify their resolution on the backend before continuing the original operation.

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
5. **Payment:** Proceed through Stripe's hosted payment experience to complete the transaction.
6. **Booking Confirmation:** Retrieve and display the confirmed booking details and digital ticket information following successful payment and booking.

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
  <img src="deliverables/screenshots/booking_confirmation.jpg" alt="Cineplex seating map showing available, occupied, and accessible seats" width="250">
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

### 2. Open Ask Savi

Select the **Ask Savi** tab at the bottom of the screen.

### 3. Movie Discovery
**Use the suggestion chips to test this build.** Manually typed requests currently return the default AI response due to an LLM issue.

Tap one of the following suggestion chips:
- Movies near me
- Theatres in Waterloo
- Movies tonight
- Pick a movie for me

Review the displayed **theatre, movie, and showtime options**.

Select a theatre from the search results to view its available movies and showtimes. Savi automatically recommends a suitable movie, showtime, and seats based on your request. Select `Other Movies` to explore alternative movie and showtime options.

### 4. Seat Selection
After selecting a theatre, movie, and showtime, Savi automatically selects the best available seats based on the number of tickets.

To change the selection:
1. Click `Change Seats`.
2. Choose your preferred seats on the seating map.
3. Optionally switch to D-BOX seating.
4. Review the seating map, which indicates available, occupied, and accessible seats, with labels explaining each category.
5. Click `Use These Seats`, then click `Save` to proceed to the final booking summary.

### 5. Booking Summary and Checkout
Review your booking details and complete the checkout process:

1. **Review Pricing**: View the complete order breakdown, including adult and child ticket quantities, individual ticket prices, fees, taxes, and total cost.
2. **Edit Your Selection**: Click `Edit` to modify your booking:
   - Changing the theatre, movie, or showtime restarts the selection process.
   - Modifying seats or adult/child ticket quantities prompts you to select seats again.
3. **Refresh Quote**: Click `Refresh Quote` to retrieve updated pricing based on your latest selections.
4. **Continue to Payment**: Click `Continue to Payment` to proceed to Stripe's hosted payment experience and complete your transaction

### 6. Payment and Booking Confirmation
After completing payment through Stripe:

1. Return to the Savi Finance application.
2. Allow the application to retrieve and display the latest payment and booking status.
3. Review your booking confirmation and digital tickets, including the confirmed movie, theatre, showtime, and seat details.

**Important**: Payment and booking statuses are displayed in the application so users can distinguish between pending transactions and successfully confirmed bookings.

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

## Development and Project Maintenance

This project builds on Savi Finance's existing codebase. Future developers should understand the existing architecture and conventions before modifying shared application components.
​
### Repository Access and Setup 

Developers continuing this project require:
- Authorized access to the Savi Finance GitHub repository.
- Access to the relevant development environment and dependencies.
- Required configuration and credentials supplied by Savi Finance.
- Familiarity with the mobile application, Go backend, and Cineplex browser worker.

The project is maintained within the existing Savi codebase rather than as an independently deployable application.

For changes involving the Cineplex integration, begin by reviewing:
- `sba-mobile/` for mobile application functionality.
- `sf1/api/` for backend request handling and AI tool integration.
- `sf1/cineplex-browser-worker/` for browser automation and Cineplex interactions.

Run the relevant automated tests before submitting changes.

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
- `feat(cineplex)`: <feature-name> — New functionality.
- `fix(cineplex)`: <issue-name> — Bug fixes.
- `docs(cineplex)`: <change-name> — Documentation changes.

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

**Interactive Mockup**:
[View our mockup](deliverables/D1/mockup.md)

**D4 Evaluation Build**:
[Download the grading APK for D4](https://expo.dev/artifacts/eas/oKrCdWkvnugosX5FP3chdLLyGrl0xxvbABVoYdhG2mA.apk)

**Video walkthrough**:
[Watch the D4 app demo on Google Drive](https://drive.google.com/drive/u/1/folders/18oLroVJ1FSZAeyT1YzrUDWLdQUCYs5B4)

For installation, testing, and usage instructions, see [Installation and Instructions for Use](#installation-and-instructions-for-use) and [Testing](#testing) above.
