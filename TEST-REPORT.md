# Automatic-status row headroom — 1.13.2 (6 December 2026)

Extended the spacing fix to include the automatic-window status row. Its longer
German failure message could still add a few pixels of overflow at 640×1024.
Tightened existing gaps around the summary, hints and status blocks; retained
font sizes, touch control dimensions and all messages. Short portrait windows
use denser spacing only at the existing tablet breakpoints.

All **616 simulated Chromium combinations** passed: eleven viewport sizes,
English/German, light/dark, local/public roles and seven states, including short
and long automatic-window messages. All ten tested tablet sizes fit vertically
and horizontally, including 640×1024 and 720×960; the phone remains scrollable.
The three existing Node regression checks and whitespace validation passed.
No production switching was used for testing.

## Previous validation

# Tablet vertical spacing — 1.13.1 (6 December 2026)

Reproduced a 7px vertical overflow at 768×1024 and 640×1024 with the overview's
status and Shelly controls visible. Reduced tablet header/main padding and card
spacing, providing 24px of additional headroom in these portrait layouts and
20px in compact landscape layouts. Shorter portrait windows also tighten existing
gaps; button sizes, text sizes and visible content remain unchanged. No overflow
clipping or page scaling is used; phones and long settings pages retain scrolling.

Validated 440 simulated Chromium combinations across eleven viewport sizes,
English/German, light/dark themes, local/public roles and idle, charging, waiting,
fault and phase-switching states. Every tested tablet viewport fits without
vertical or horizontal overflow: 800×1280, 800×1200, 800×1100, 768×1024, 640×1024,
720×960, 1280×800, 1280×720, 1280×700 and 1024×768. The reproduced 1024px-high
layouts end at 1007px; the short 720×960 layout ends at 943px. The 360px phone
keeps normal vertical scrolling and has no horizontal overflow. All three existing
Node display, download and public-role checks and the whitespace check passed.
Browser checks used simulated adapters only; no production output was switched.

## Previous validation

# Shelly fan and light — 1.13.0 (20 November 2026)

Linux regression validation: **544 tests, 26 explicit platform skips, zero
failures/errors** (22.553 seconds). This includes 21 new isolated Shelly cases
and additional server/gateway coverage for independent outputs, native timers,
duplicate requests across restart, ambiguous writes, persistence failures, device
identity, private-address restrictions, offline isolation and credential boundaries.
The existing Windows-DPAPI-only charging test failure was previously reproduced
on unchanged main and is explicitly skipped for this Linux run; its assertions
are unchanged. Native Windows DPAPI execution is not claimed by the Linux suite.

All three Node UI/display/download checks, JavaScript syntax and whitespace checks
passed. Simulated Chromium checks at 360×800, 800×1280 and 1280×800 confirmed no
horizontal overflow, compact 30px icon switches, a disabled offline fan, the five
dropdown choices, a saved 30-minute light preference, timed On and Off. No browser
exceptions occurred. All browser-test output commands used simulated adapters.

Read-only hardware preflight confirmed the light's exact Gen4 model and Off state;
the unpowered fan was unreachable as reported. The tablet was verified on 1.12.3
with its trusted certificate, a complete charging session and update readiness.
Deployment and the separately authorized live light check are recorded after they
complete. No car or heater commands are used for this feature's validation.

## Previous validation

# Public settings cleanup - 1.12.3

The home-network setup card is hidden through public access and remains visible locally/on the LAN. The public/LAN UI regression check and JavaScript syntax check pass. No permissions or charging behavior change.

## Previous validation

# Simplified settings diagnostics - 1.12.2

The SMARTFOX/Skoda connection-detail block and PDU table are hidden. Their DOM IDs remain for the existing status renderer. Show diagnostics, JSON download and recent actions remain available. Existing JS display/public-access checks pass. No charging/backend behavior changes.

## Previous validation

# Charging switch presentation and public visibility - 1.12.1

This release changes frontend presentation and visibility only. German uses Nur CitiFox / Automatik-Laden; English uses CitiFox only / Automatic charging. Both languages, including the time-window form, were verified in the simulated browser. The switches are styled touch controls with keyboard focus indication.

Public access hides the ownership switches and time-window form. Idle target changes through public access no longer call the unavailable policy operation. Inert-DOM regression checks cover visibility and disabled state, and the existing display/download tests passed. No backend permission changes were made.

Simulated overview checks found no vertical overflow at 800x1280, 800x1100, 640x1024, 640x900 and 1280x800; active phase preparation also fits at 640x900. A 390px phone has no horizontal overflow. The energy circles and four consumer controls remain visible. This does not prove fit at every Windows scaling/browser setting. Charging behavior is unchanged; no real car commands were sent.

## Previous validation

# Exclusive ownership and local automatic charging - 1.12.0

The final complete suite passed: 521 offline tests in 59.735 seconds, with three platform-specific skips. The new policy tests cover midnight boundaries, repeat prevention across restart, manual Stop suppression, automatic window-end Stop, manual-session independence and invalid/corrupt configuration. JavaScript display/public-role checks and syntax checks passed. Final focused energy/public-gateway/policy checks also passed. Simulated browser interaction confirmed both switches and the settings fields; the overview fits a 1280x720 viewport without vertical scrolling.

The main page now contains exclusive-ownership and automatic-charge checkboxes; the local time window is configured in Settings. Exclusive ownership retains Off outside a monitored session, including after target completion. The previously demonstrated return-to-A+ escape is closed only while exclusive ownership is enabled. Disabling it releases independent SMARTFOX control again.

No production vehicle charging test was performed. Real percentage accuracy, uninterrupted charging and reliable physical phase switching remain unverified. Local policy enforcement requires the backend and SMARTFOX connection to remain available; it is not a hardware interlock.

## Previous validation

# Phase preparation and local solar policy — 1.11.0

Validation on 27 October 2026: **511 offline tests passed in 153.519 seconds, with 3 Linux/Apache-only skips**. JavaScript syntax and the display, certificate-download and public-role checks passed. Coverage includes ordered phase preparation → vehicle Start → M+, queued command access, restart recovery without replaying Start, restoration, idle mode choices, local solar calculations and protected location setup. Target estimation and stop thresholds are unchanged.

Fake-adapter browser checks verified the phase countdown in German and English, Start disabled during a manual session, and target adjustment available. Sunrise/sunset appear only in Settings, without time inputs. The overview fits 800×1280, 640×1024 and 1280×800 without scrolling; the checked phone width has no horizontal overflow. Screenshots remain outside Git and are labelled simulated.

A supervised, idle hardware check changed only the automatic phase policy and restored its original value. Fresh vendor-form readback confirmed the selected policy and unchanged manual policy/current limit. The idle charger continued to report one physical phase: selecting three phases does not guarantee a completed physical switch before Start. No vehicle Start was sent by this validation. The complete new sequence and sustained charging power require a real charging test after installation; reliable 7.3 kW is not yet established.

Location and restoration records stay in the private Windows profile. Documentation uses installation placeholders; this is not a new audit or purge of earlier Git history.

## Previous validation

# Manual Start button and steady battery percentage — 1.10.10

Validation on 27 October 2026: the three Node display/download/public-permission checks, JavaScript syntax and whitespace checks passed. Regression coverage verifies that an active manual session disables Start while target adjustment and Stop remain available; idle A+ takeover, completed-session Start and explicit legacy retries remain available. No backend charging or estimation logic changed.

Fake-adapter browser QA confirmed Start disabled after starting, a live target change from 85% to 86% saved successfully, and Stop available afterwards. The percentage has no animation, scaling or opacity pulse. The unchanged overview fits a 1280×720 viewport without scrolling; no browser warnings/errors occurred. No real device commands or production restart were performed.

## Previous validation

# Documentation review — 27 October 2026

README shortened to 41 lines with two compact Mermaid diagrams. Current Markdown links and code fences were checked; installation-specific address/domain/account/path references were replaced with placeholders. The deployment guide is generic rather than a public installation log. Current charging/UI/refresh/gateway guidance was cross-checked against 1.10.9 source. This is a documentation-only change: no runtime tests were rerun, no code or device configuration changed, and no backend restart was needed. This does not purge earlier Git commits or claim a new complete source/history secret audit.

## Previous validation

# Vehicle refresh label and phone summary — 1.10.9

Validation on 27 October 2026: JS syntax, whitespace and the existing three Node display/download/public-permission checks passed. The vehicle-data request button now has a visible Refresh Car / Auto aktualisieren label and a tooltip explaining that it fetches available Škoda data without guaranteeing a newer vehicle timestamp. The request handler and backend refresh/cooldown/quota behavior are unchanged.

Simulated browser QA verified power and battery side by side at 320, 360, 390 and 428px phone widths without horizontal overflow; the charging animation uses a separate row only while charging. The overview still fits without scrolling at 800×1280, 640×1024 and 1280×800. Both DE/EN labels were checked, and no browser warnings/errors occurred. Screenshots are labelled simulated and kept outside Git. Charging, energy estimation, gateway behavior and all device commands are unchanged.

## Previous release

# Charging font balance — 1.10.8

Validation on 27 October 2026: JS syntax, Git whitespace and the three existing Node display/download/public-permission checks passed. The main charging-power value is slightly smaller and has one decimal place; the SOC inside the battery is larger. No charging, power measurement, estimation, gateway or other UI behavior changed.

Simulated browser QA verified 7.2 kW and 81.4%* with the target marker and vehicle-report footer retained. The overview fits without scrolling at 800×1280, 800×1000, 640×1024 and 1280×800. Both themes were checked; no browser errors or warnings occurred. The screenshot is labelled simulated and stored outside Git. No real-device commands were sent during display testing.

## Previous release

# Power-first charging display — 1.10.7

Validation on 27 October 2026: JavaScript syntax, whitespace checks and the three Node display/download/public-role checks passed. Only the charging summary was rearranged: measured Smartfox kW are prominent on the left; the larger battery shows the current vehicle/estimated percentage. The asterisk, last measured vehicle SOC/time and existing target marker remain distinct. The lightning icon still follows the existing recognized-charging state. Charging, stopping, energy estimation and gateway policy are unchanged.

Simulated browser QA checked both themes with 7.20 kW, estimated 81.4%*, last vehicle report 80% and target 85%. The overview fits without scrolling at 800×1280, 800×1000, 640×1024 and 1280×800; a 390px phone has no horizontal overflow. No real-device switching commands were sent. Screenshots remain outside Git and are labelled simulated. The preceding gateway release completed 474 Windows tests successfully with three Linux/Apache-only skips.

## Previous release

# Public gateway Windows validation — 1.10.6 (PR #2)

Validation on 27 October 2026: **474 offline tests ran in 65.229 seconds, successful with 3 Linux/Apache-only skips** on Windows. The gateway's 9 real loopback HTTPS/policy tests pass using disposable certificates from the existing Windows helper, without requiring the OpenSSL CLI or changing the trust store. The public-role UI test, charging-display test and certificate-download test also passed. JavaScript syntax and Git whitespace checks passed.

This PR includes the completed 1.10.5 charging display. Device/charging/energy/stopping modules are unchanged. Public access still requires explicit protected profile configuration and an authenticated the proxy server assertion; merely installing this release does not activate a public route. Local/LAN certificate downloads remain available; public downloads and administrative operations are hidden and denied. The three Apache integration tests require Linux and were not rerun here; see the server agent's separate Linux validation.

Read-only production check: the tablet's /health validated with its current public CA and hostname checking enabled. It reports version 1.10.4, commit 5d24163b. A sanitized status check showed A+, zero charging power and shutdown allowed at that moment. No production update, restart, switching command, trust-store change or public-server activation was performed. The protected gateway configuration stays outside Git. Production deployment requires separate verification and is not established by the offline suite.

## Previous release

# Compact charging summary — 1.10.5

Validation on 27 October 2026: JavaScript syntax, Git whitespace, `node tests/test_charging_display.js` and `node tests/test_certificate_download.js` passed. Rendering checks cover the target marker, HH:MM duration and expected arrival time, stale/zero power and phase-switching guards, and the distinction between an estimated SOC and the last timestamped vehicle report. No backend, charging, estimation or stopping logic changed; ETA still uses the existing 32.3 kWh / 90% / constant-power calculation rounded to five minutes.

Fake-adapter browser QA checked both themes with 81.4%* estimated SOC, a last vehicle report of 80%, a target of 85% and 7.20 kW. Power appears inside the simple battery, the target marker follows the selected slider value, and the normal button reads Start charging / Laden starten. The overview fits without scrolling at 800×1280, 800×1000, 640×1024 and 1280×800. A 390px-wide phone has no horizontal overflow. No browser warnings/errors were recorded. Screenshots are labelled simulated and stored outside Git; no real charger or car commands were sent.

## Previous release

# Battery polish and certificate download feedback — 1.10.4

Validation on 26 October 2026: JavaScript syntax, Git whitespace and `node tests/test_certificate_download.js` passed. The real browser handler was tested in an inert DOM against successful binary downloads, rejected/missing certificates, non-JSON gateway errors, unexpected HTML responses and retries after failures. The existing certificate endpoint and charging/backend logic were not changed; the 462-test backend suite passed for 1.10.3.

Fake-adapter browser QA checked the battery with 84% current / 85% target in both themes. The overview remained without scrolling at 800×1280, 800×1000, 640×1024 and 1280×800. The simulated Settings button handed its disposable public certificate to browser downloads and displayed the status without leaving the page. No successful download on the user's actual tablet is claimed: its exact URL and error are still needed. No trust-store changes or real device commands were made. Screenshots remain outside Git and are labelled simulated.

## Previous release

# Battery target display and public certificate download — 1.10.3

Validation on 26 October 2026: **462 offline tests passed in 101.297 seconds**. New real-loopback HTTPS tests verify certificate content/type/download filename, fixed-path handling, password/session/origin requirements, passwordless-LAN access, missing certificates and rejection of private-key text, malformed DER, appended material and oversized files. Existing diagnostic downloads retain their filename. JavaScript syntax and Git whitespace checks passed. Charging logic was not changed.

Fake-adapter browser QA verified a wider battery with separate Current/Target values, the estimate asterisk and live slider changes through 100%. Both themes and DE/EN labels were checked. Overview dimensions remained 800×1280, 640×1024 and 1280×800 without scrolling; narrow 360/390 px phones have no horizontal overflow and use a second row for battery/power. The Settings download completed with a disposable generated certificate; the test file was removed and the user's existing certificate remained unchanged. No certificate was installed into device trust stores. Screenshots are labelled simulated and stored outside Git. No browser warnings/errors and no real-device commands were recorded.

## Previous release

# External-link landing navigation — 1.10.2

Validation on 26 October 2026: **459 offline tests passed in 105.303 seconds**. New local HTTP and real loopback HTTPS tests allow an external-link top-level GET only for the static landing page. Cross-site session bootstrap, status/diagnostic reads, resource fetches, embedded documents, POSTs and foreign Origin requests remain blocked. Network password authentication is still required when configured, including for navigation; passwordless LAN mode retains its existing permissions. Charging logic and GUI are unchanged. This is not a public-gateway deployment or proof that every phone trusts the private certificate.

## Previous release

# Charging resumption and retained diagnostics — 1.10.1

Validation on 26 October 2026: **457 offline tests passed in 115.685 seconds**. Two new tests first reproduced premature stop after a pause following more than 65 minutes of successful power flow and failure to replenish an exhausted initial retry allowance after successful charging. They now pass with the initial deadline restricted to first startup and retry allowances reset only by stable measured power. Additional tests verify rejection of a single power spike, retained prior stop evidence after a new session/restart, bounded ten-session history and re-sanitization of nested/private input. Target calculations and the +5 uncertainty policy are unchanged.

Fake-adapter browser checks confirm the overview vehicle-test shortcut and inactive experimental Settings panel are hidden, Diagnostics remains reachable, and normal A+ manual-start controls remain available. Both themes were inspected at 800×1280 with no overview overflow and no JS warnings/errors. No real vehicle command or tablet update was performed. These reproduced software faults do not establish the cause of a historical 80% stop whose session was replaced before diagnostics were exported; the new history prevents that evidence loss for subsequent attempts.

## Previous release

# Manual charging with energy accounting — 1.10.0

Validation on 26 October 2026: **452 offline tests passed in 98.787 seconds** (`python -m unittest discover -s tests -v`). JavaScript syntax and Git whitespace checks passed. The 21 new cases cover power integration, delayed SOC rebasing at capture time, duplicate reports, A+ surplus takeover, start progress/idempotency and bounded retries, phase pause/resume, stale cloud/quota continuity, both target-stop paths, explicit mode selection, short/missing local data, target +5 uncertainty tolerance, recovery after measurement gaps, persistence/restart, target changes, access/disconnection gates, sanitized diagnostics and storage/internal-monitor failures. Existing native-limit, isolated-trial, HTTP/LAN security, update and device-adapter tests remain passing; two manual-dispatch tests now assert queued readiness and energy tracking instead of the superseded cloud freshness deadline.

Fake-adapter browser QA started manual charging while A+ supplied 1.37 kW with a seventy-minute-old vehicle report. The button was enabled, M+ takeover supplied 7.2 kW, the SOC estimate advanced with `*`, the age remained visible, the slider stayed editable and reload did not send another Start. Both light/dark overview screenshots are labelled simulated and kept outside Git. Layout measured no scroll at 800×1280, 640×1024 (125% tablet scaling) and 1280×800. A supplementary 640×800 portrait viewport required 36 px of vertical scrolling; its aspect ratio differs from the intended tablet, and no unrelated CSS/layout changes were made. Browser warnings/errors were empty. No real vehicle, SMARTFOX command or tablet deployment was performed by the agent.

These are software regression results, not a physical accuracy guarantee. Repeated real charging tests must verify the initial SOC/energy assumptions and actual stopping behavior. The user explicitly preferred continued charging over early aborts, tolerating roughly five extra percentage points under uncertain measurements; the new modelled upper-bound fallback implements that preference without changing the selected target.

## Previous release

# Sixty-minute supervised vehicle-stop trial — 1.9.7

Validation on 23 October 2026: **431 offline tests passed in 94.012 seconds**. Added cases verify an exact 3600-second runtime, continued proven charging after ten elapsed minutes, explicit inconclusive evaluation for a time fallback, honest historical ten-minute reports and preserved trial evidence after the normal 80% request. Exact-target SOC still does not trigger an app stop; the existing +2, device, phase and manual-stop guards remain.

Fake-adapter browser validation exercised the overview shortcut, explicit local Off, one 37% PUT returning HTTP 500, the overview Start opening the same explicit sixty-minute consent dialog, one subsequent vehicle Start and physical power proof. The overview identified the active vehicle-stop test and disabled its slider/normal Start. Manual Stop was labelled inconclusive, and the GUI diagnostic retained `runtime_limit_seconds: 3600`, timestamps and that evaluation after an explicit 80% request. No browser errors/warnings occurred. Both themes at 800×1280 measured scroll width 800 and scroll height 1280, including the completed/inconclusive state. Screenshots are labelled simulated and kept outside Git. No real devices, credentials or tablet service were used.

## Late phase-switching pause — 1.9.6

Validation on 23 October 2026: **427 offline tests passed in 91.971 seconds**. Nine additional scenarios cover phase switching after initial Start/power proof, switching before the first power proof, resumed-power confirmation without a second Start, a distinct no-resume fallback, unchanged time/SOC guards, bounded switching, manual Stop and restart cancellation. The earlier unflagged external power-stop test still passes.

A fake-adapter browser preview showed 0 kW during late phase switching, M+ retained and an explicit waiting message, with no automatic Stop or second Start. At 800×1280 the overview measured scroll width 800 and scroll height 1280 with no browser errors/warnings. The screenshot is labelled simulated and stored outside Git. No running tablet or real vehicle was modified. This correction does not establish whether the real vehicle accepts the limit.

## Supervised vehicle-stop trial — 1.9.5

Validation on 23 October 2026: **418 offline tests passed in 53.493 seconds** using `python -m unittest discover -s tests -v`. The 21 new trial tests cover one explicit Start after an uncertain HTTP 500, no additional limit write, no app stop at target, distinct external-power-drop/time/overshoot/manual causes, phase switching, restart cancellation, local Stop without cloud access, one vehicle Stop even if local Off fails, idempotency, persistence failure and sanitized diagnostics. New local HTTP and passwordless HTTPS tests retain explicit consent, session, origin and CSRF requirements. The isolated test also checks sending exactly 37 without rounding or starting.

All devices and cloud responses in these tests are simulated. No native vehicle-limit application or physical 37% stop is claimed. Real Citigo compatibility remains unconfirmed. The normal manual charging strategy is unchanged.

Browser validation used a separate fake-adapter backend on localhost: 35% SOC, exact 37% PUT returning HTTP 500, explicit confirmation, one subsequent Start, 7.3 kW proof, browser reload without another Start and manual local-first Stop. No browser errors or warnings were recorded. The overview measured 800×1280 with scroll width 800 and scroll height 1280 in both themes; screenshots are labelled simulated and kept outside the repository. Real credentials and hardware were not used.

## Previous isolated vehicle-limit test — 1.9.4

Validation on 23 October 2026: **394 offline tests passed in 51.440 seconds**, including **22 isolated-limit tests**, two new local HTTP tests and one passwordless HTTPS integration test. The command was `python -m unittest discover -s tests -v`.

The scenarios cover a missing current limit, one exact PUT, accepted/rejected/unknown outcomes, no automatic retry, request-ID replay prevention across restart, explicit 80% restoration, preserved Off, all Start/A+/M+ entry points blocked during isolation, active session/restoration rejection, current local Off/zero-power proof, quota/cooldown reserve, persistence failure before write, invalid saved state, exact newer readback, diagnostics sanitization, authentication, origin and CSRF checks. The existing normal charging tests are retained unchanged.

Browser QA used only simulated adapters. The German Settings test sent 90% then 80%, displayed HTTP 202 separately from missing/unconfirmed readback and ended isolation while SMARTFOX remained Off. The overview Start button was disabled during isolation. Main overview dimensions matched **800 × 1280** in both themes without page overflow; no JS warnings/errors appeared before the test server was stopped. Settings may scroll. No real vehicle or SMARTFOX command was sent by the agent.

This release enables a real capability test; it does **not** confirm Citigo native-limit support, deploy the 2.0 state-machine branch or change the ordinary SOC-monitored target algorithm. The user must inspect the actual vehicle setting if available. An accepted 80% restoration is explicitly unconfirmed when the API omits the limit. Ending isolation never automatically selects A+ or starts charging.

---

## Previous validation history

# Validation report · 1.9.3

Date: **23 October 2026**. Environment: Windows, Python 3.14. Device and vehicle requests in automated tests are simulated. Tests do not send real charging or heating commands, open a real firewall rule or alter the Windows certificate trust store.

## Existing baseline and new work

Version **1.9.3** restores the normal app-monitored start when the native limit is absent. New regressions reproduce 85% SOC / 87% target with missing readback: M+ then exactly one Start, no limit PUT, idempotency and an observed-target local Off/Stop. Readable native limits retain Off/PUT/exact-readback gating; a pending native preparation cannot be bypassed. Older SOC with an API read ten minutes old can trigger one budgeted GET and then Start without fabricating the capture time. The HTTP route calls the strategy dispatcher. All **369 offline tests pass**, including **43 native/strategy/transport tests**. Browser QA reproduced the released 85% / target 87% state with no native readback, an enabled manual Start, one click to M+/Start, then simulated 7.30 kW and the app-monitoring notice. The 800×1280 document fits exactly without scrolling or JavaScript errors. The preview explicitly forbids any limit PUT. Real SOC delays, quota exhaustion and physical stop accuracy remain unverified on the tablet; no real device commands are sent by tests.

Version **1.9.2** blocks a new native preparation with an omitted current vehicle limit before any device/vehicle write. It adds an explicitly confirmed local A+ handback only for a cancelled preparation with no vehicle Start, without claiming that the vehicle limit is restored. Tests cover no cloud requests during release, idempotency, persistence across restart, retained guard on bad local proof or failed A+, rejection after any Start/retarget and authenticated local/passwordless-network route protection. Separate target/restoration PUT evidence survives timeouts; HTTP 429 vehicle refusal is distinguished from quota exhaustion and arbitrary/private problem fields are excluded. The full **365-test offline suite** passes; the **40 native-control/transport tests** were repeated after the final eligibility adjustment. Browser QA at **800×1280** checked the recovery button, explicit warning dialog, cancellation without release, confirmed A+, enabled station dropdown, retained unconfirmed-limit warning and blocked new target start. Page and viewport dimensions match with no scrolling or JavaScript errors. The screenshot and all device responses are explicitly simulated. No real hardware commands or tablet restart were performed. Actual Citigo native target support remains unverified.

Version **1.9.1** reproduces the reported disabled-button state with a closed old 90% session, charger Off, 85% SOC captured 70 minutes ago and a successful API read ten minutes ago. The native 87% preflight is enabled without fabricating a new read time, sends only the limit PUT and never sends Start before a newer matching capture. A second test verifies that actual/raw Start retains the API-read gate and that limit preparation still rejects captures older than 24 hours. Version 1.9.0's real-start, quota, key, operation and local readiness protections remain. Browser QA using simulated hardware verified an enabled 87% button with a 90-minute-old SOC and ten-minute-old API read, followed by local-Off limit preparation on one click, no checkbox/JavaScript errors, and no overflow at 800×1280. All **357 offline tests** pass, including **36 native-control/transport tests**.

Current 1.9.0 validation also retains all 1.8.15/1.8.16 corrections and adds exact 87% success/rejection regressions, no automatic rounded retry, independent two-sample local charging-power proof, proof rejection for bad/stale/pre-start samples, explicit manual restoration versus API proof, local/session/CSRF and passwordless-home-network restoration protection. The final full offline suite passes **355 tests** (including 125 charging tests and 34 native-control/transport tests). The current official OpenAPI YAML was downloaded again on 23 October and is byte-for-byte identical to the inspected 22 October contract. Browser QA verified the native 87% flow at 800×1280: preparing local Off before confirmation, exact matching readback, M+ with simulated 7.30 kW, and a separate diagnostic start_confirmation_source of smartfox_power with a confirmation timestamp. There was no checkbox, scrolling or JavaScript error. The screenshot is explicitly labelled simulated; no real vehicle command was sent. No real device write is performed by these tests.

Version **1.9.0** makes every new GUI/HTTP manual start require a native vehicle limit (exact integer targets; no automatic rounding). Tests simulate a new matching post-write vehicle capture before enabling M+/Start, accepted-but-unconfirmed requests, missing capabilities, rejected/uncertain writes, changed limits, three bounded verification probes, quota gates, cancellation by Stop or explicit Off, phase preparation, restart without Start replay, retargeting during confirmed charging, retargeting while Off without Start, known previous limits and the user's explicit 80% fallback, stopped/readback-gated restoration, restoration failure/retry, failed local A+ return, native protection during cloud loss/quota exhaustion, three-call reserve and restoration-only use of that reserve. The previous native baseline passed **337 tests**, including 29 native-control/transport tests and authenticated local/passwordless-home-network restoration-route tests. Existing cloud-only tests remain in place for sessions saved before native control.

All vehicle/device requests in this validation are simulated. **No real `setChargingLimit`, charge-mode or charging-profile write was performed.** Earlier real Citigo diagnostics advertise `setChargingLimit` but omit the current target. A successful real limit-write/readback, charge-to-target and restore cycle remains unconfirmed; a missing native readback blocks Start. No physical accuracy guarantee or numeric SOC tolerance is claimed. Existing SMARTFOX M+ time/energy limits remain effective.

Earlier synthetic native mockups checked preparation, charging and local Stop at 800×1280, 640×1024, 534×854 and 1280×800 without overflow. The current exact-87% build was rechecked at 800×1280; restoration/retry and manual restoration are covered by automated native and HTTP tests.
Version **1.8.16** removes the older-SOC checkbox from manual Start and new-session M+. The GUI submits `allow_stale: true` automatically; low-level API callers can still omit or explicitly deny it. Actual data timestamps, age labels, the bounded older-data start gates, five-minute post-start freshness deadline, quota reserve, stop guard and phase readiness remain. The allowance no longer accidentally shortens the successful-read window for a genuinely fresh SOC; aged SOC still requires a successful read within five minutes. Three new regressions cover that distinction and historical quota/cooldown snapshots, including unknown quota remaining as null after a cooldown stop.

Browser QA used fake car and wallbox adapters only. A single manual Start with a 90-minute-old report succeeded without a checkbox and produced simulated 7.30 kW. The badge and capture timestamp stayed stale. At **800×1280**, document and viewport dimensions matched; no scrolling or JavaScript errors occurred. The fixed-size screenshot is labelled simulated. This does not validate a physical start or target stop. All **315 offline tests** pass, including **123 charging tests**.

Version **1.8.15** fixes a persistent Off hold caused by a delayed post-stop vehicle report whose SOC had become stale before it was read. The synthetic regression reproduces an 85% report with an 87% target, a precautionary `missing_soc` stop and a later non-charging capture, with housekeeping/cloud retry timers still pending. Recovery checks the vehicle identity and latest stop/start boundary, plus the existing fresh, settled local Off/zero-power proof for aged vehicle reports. It returns to A+ once, retains the unsuccessful stop cause and never repeats Start or Stop. Explicit user Off and explicitly closed sessions remain respected. Failed normal-mode restoration retains the guard for retry. The wallbox selector is disabled during the guard without adding layout height.

Six new test methods cover late confirmation, restart, explicit Off, negative evidence (pre-stop/future/charging/unavailable captures, bad local mode/power/read age, another VIN), failed A+ restoration and a closed session. All **120 charging tests** and the complete **312-test offline suite** pass. No real device command, tablet restart, native-limit write or browser interaction was performed for this release. The supplied real diagnostic identifies backend 1.8.14, `missing_soc` and an active stop guard; it is not included in the repository or package.

Version **1.8.14** stops an active session locally when known request quota/cooldown prohibits further SOC reads, before housekeeping throttling. It blocks new starts with a known budget below four remaining calls, while retaining local Stop and command reserve behavior. Four new regressions reproduce the frozen 81% / 83% target case with a ten-minute-old report and two calls left, cloud rate limiting, start-budget boundaries and target-report priority. Restart recovery now verifies precautionary Off without replaying Start; confirmation and restart retain the unsuccessful `request_quota` cause. The full offline suite passes **306 tests**. No exact SOC target or native limit enforcement is claimed.

Browser QA uses simulated data only. The notebook Settings page at **1920×1080** uses aligned network/appearance cards and consistent full-width diagnostics/update sections; remote device fields share a full-width card instead of leaving an empty second column. At widths up to 900 px, Settings use one column. The operating view retains no page overflow at **800×1280, 640×1024, 534×854 and 1280×800**. Dark and light Settings were checked. No live charging, heating or API commands were sent during these tests.

Version **1.8.13** fixes the diagnostic download using a fixed-name JSON attachment route plus a session-authenticated GUI Blob download. All **40 service/server** and **23 network/HTTPS tests** pass, including unauthenticated rejection, passwordless remote download, no device calls, UTF-8 JSON and no-store headers. A real browser click produced `CitiFoxCharger-Diagnostics.json`; the downloaded simulated report was parsed and checked for omitted VIN/API key. Only that synthetic test download was removed afterward. Charging logic, settings and target monitoring are unchanged.

Version **1.8.12** adds read-only native charging settings/capability flags and plug-lock state to the shared sanitized diagnostics. Five new tests cover per-vehicle advertised operations without enabling writes, known/unknown/malformed settings, partial operations, omission handling and privacy. The targeted adapter, diagnostics and service/server suites pass (65 tests). All requests in the new adapter tests are GETs; no real vehicle commands were sent. No start retry, charging-mode/limit/profile write or stop-timing change is introduced.

Version **1.8.11** adds authenticated local/HTTPS diagnostics with cached-only allowlisting, remote updates in both network modes with a confirmation step, and bounded pre-expiry freshness reads. Confirmed SOC-data/phase preparation safety stops retain their cause and are no longer labelled successful completion, including legacy completed safety-stop records restored after upgrade. Tests cover recovery from a fresh cloud response before expiry, bounded probes across restarts, quota/cooldown/stop gates, minimum spacing, unchanged safety shutdown, preserved stop cause, sanitized GET-only diagnostics, and remote authentication/origin/session/CSRF/update guards. The full offline suite passed **294 tests**, followed by passing final charging/service checks and the additional shared-updater network regression (**295 tests in total**). Remote and local listeners share one updater and the loopback control port. The simulated German dark and light safety-stop overview fits 800×1280, 640×1024, 534×854 and 1280×800; the optional older-data consent expands on request. The diagnostics view, download link, disabled remote device configuration, update confirmation and simulated reconnect were checked in the browser. No real vehicle or charger commands were sent during validation.

Version **1.8.10** replaces the charging animation car with a transparent logo-derived raster sprite. The fixed animation container, power-driven visibility and reduced-motion support remain in place. The server allowlists only its named PNG route; charging logic is unchanged. All 38 service/server tests pass, including the new PNG route. German/light and English/dark browser views fit 800×1280, 640×1024, 534×854 and 1280×800 without scrolling. Portfolio screenshots use simulated data and are both 800×1280 portrait JPEGs. Browser console shows no errors.

Version **1.8.9** corrects the synchronous readiness gate: the three-second settling window begins at observed readiness and resets if readiness is lost, within the existing fifteen-second deadline. Three regression tests reproduced the prior defect (late readiness, interrupted readiness and a brief signal at the deadline). This is a verified timing defect, not a confirmed explanation of the reported live multi-attempt start; a current device diagnostic is still needed. All **285 offline tests** pass, including those three new regressions. Deferred phase-switch handling, stop guards and command replay protection are unchanged.

Version **1.8.8** adds a browser-local date and clock inside the existing brand area, with refresh on focus/visibility and language changes. Charging and device communication are unchanged. Browser checks of the overview in German/light and English/dark at 800×1280, 640×1024, 534×854 and 1280×800 found no page overflow. The clock advanced to the next minute, switched date format with the language and produced no browser errors. Header/brand height remains 36 px (30 px at narrow widths); no content is clipped to force a fit.

Version **1.8.7** replaces the initial artwork with the user-selected smooth CI-color logo and a matching standalone icon, and versions the icon URL so browsers can refresh cached favicons. The smooth source composition was retained and recolored green/red with the built-in image tool. No charging, heating, network or monitoring logic was changed. All **38 service/server tests** pass with the new assets, including PNG content-type/signature and static-route allowlist checks. The preceding 1.8.5 full offline suite passed **282 tests**.

Browser QA used simulated hardware. Both light and dark themes were visually checked. At 800 × 1280, 640 × 1024, 534 × 854 and 1280 × 800, the overview's document width and height matched the viewport without scrolling, including a phase-switch countdown with additional status text. The stale-telemetry layout had already passed the same four dimensions in 1.8.6; its layout rules remain unchanged. In portrait, the overview bottom stayed below 1188 / 1005 / 827 pixels respectively; the header's fixed icon dimensions were retained. No real charging/heating commands were sent. The larger Settings page is allowed to scroll.

Earlier 1.8.x work added release metadata and page-only reload (1.8.1), compact tablet spacing (1.8.2), version identity in Settings (1.8.3) and the analogue-heater **Automatic · surplus** status (1.8.4). The 21 energy/lifecycle tests cover positive/zero/missing output and manual/schedule states. Metadata tests cover exact-root Git identity, ZIP metadata, invalid/mismatched metadata, missing Git and a public health response without private paths. Release ZIPs include metadata for their exact packaged Git commit. The previous page-only reload preview completed without invoking a backend restart route.

The complete 1.8.0 offline suite passed **276 tests**. Version 1.8.0 corrects analogue actuation display and automatic-on relay modes and adds local in-app updating. Tests cover a detached single update job, argument-safe same-profile startup, RAM-key/active-charge/shutdown gates, confirmed-local-stop launch, Git timeout, dead helpers, redacted state, CSRF/empty-body restrictions, remote denial, emergency Stop during an update, successful new-instance confirmation and recovery after failures without claiming success or starting charging. Existing real temporary Git repositories still cover protected fetch/fast-forward behavior. Per-command worker timeout is 120 seconds. Production Git, device commands and backend restarts were not exercised by automated tests.

Browser QA used simulated hardware and an explicitly labelled TEST preview. Manual analogue actuation of 100% was shown with an active indicator despite a zero kW estimate; an automatic-on Warmwasser relay showed Automatic with enabled mode choices. Off/A+/M+ remained the station choices. German/English display and local update progress were checked, including automatic page reload after simulated completion and no browser JavaScript errors. The overview fit 800 × 1280, 640 × 1024, 534 × 854 and 1280 × 800 without page overflow. No actual Git update or backend shutdown was initiated through the browser preview.

The complete 1.7.6 offline suite passed **260 tests**. Version 1.7.6 adds an immediate target-stop check before housekeeping throttling, and before unnecessary routine reads for an already known target report. New regressions verify a newly received target report during the ten-second interval, local Off before a further cloud read, and no effects after restart intent. Near-target scheduling tests cover two persisted advances on distinct recent reports, no GET from the scheduling helper, a minimum 60-second interval, equivalent timestamp formats, no allowance spent on an already fast schedule, and refusal for stale/unavailable data, insufficient quota, missing reset, cooldown, phase preparation, zero power, stop intent or a different VIN. Each allowance is persisted before the shared schedule is advanced. Diagnostics add allowlisted stop-trigger SOC/capture/read/decision times.

The complete 1.7.5 offline suite passed **254 tests**. Sixteen additions cover verified phase-state/timer decoding, invalid/disconnected telemetry, a nonblocking HTTP preparation response, stable fresh readiness, one deferred vehicle start, Stop/restart cancellation, fixed timeout, target/access/mode loss, uncertain outcomes without replay and allowlisted diagnostic fields. Device requests are simulated. The browser phase view was checked in German and English, including Stop, at 800 × 1280, 640 × 1024, 534 × 854 and 1280 × 800 without page overflow. The optional countdown is a device value, not a locally fabricated timer.

The 1.6.2 update/window checkpoint passed **202 tests** and was pushed to the private repository before the English migration. Version 1.7.0 renames the Python package and command/document files, translates CLI/backend/documentation to English, retains an optional German/English browser view and adds explicit passwordless HTTPS setup. That release was pushed before the separate 1.7.1 light-theme contrast adjustment.

The complete 1.7.3 offline suite passed **230 tests**; the prior 1.7.2 suite passed 218 tests. The prior 1.7.1 suite passed 208 tests. Version 1.7.2 adds the post-update startup choice and distinguishes browser startup from backend-only startup. Test coverage includes the following behavior; hardware limitations are separate.

For 1.7.4, **28 targeted Git-update, startup-choice and Windows command-window tests passed**. This release changes update/file handling and ignore rules; charging and network logic are unchanged from the validated 1.7.3 baseline.

Version 1.7.3 fixes a reported deadlock after the tablet slept on a low battery: the vehicle showed unreachable/unknown command outcome, the UI disabled Stop using cloud permissions, and backend shutdown required a stop intent. Local stop availability is now separate from cloud capability. Every stop secures Off before cloud access. Tests cover offline stop, failed local Off, mode changes, shutdown intent and no fabricated vehicle confirmation. The recovery command was also exercised against the actual 1.6.2 backend code with simulated devices: it secured Off, recorded the stop, passed the legacy shutdown guard and did not replay a start. The reported tablet itself remains unmodified until the user installs the package.

### Charging, profiles and lifecycle

- Strict Modbus reads, schema/range/unit checks and no write route.
- Per-VIN SOC and capabilities, original capture times, key expiry, partial/error responses, request quota and cooldown.
- M+ and physical readiness before one vehicle start; failure/unknown outcomes and bounded retries without automatic starts.
- Editable target with no new start, fresh/old above-target stops, explicit Off persistence and no reopening of a stopping session.
- Regression for 82% target with an old 86% report, including blocked/offline cloud access. Local Off is attempted before cloud stop and retried independently of cloud backoff.
- Initial five-minute new-data deadline, bounded later data loss, maximum monitored report age, recovery and restart without extending deadlines.
- Off hold until a newer non-future stopped report, resistance to external mode changes and preservation across explicit close/restart.
- Exit guard requiring explicit stop, a settling period, fresh local readback in the required mode (Off for a guarded stop), non-charging status and at most 0.1 kW. No fabricated cloud confirmation.
- Persisted key requirement, cache/quota/session recovery, instance locking, same-profile restart and no device actions after shutdown intent.
- Windows power requests with no display requirement and proper cleanup. Background startup and Brave/default-browser selection.
- New profiles use the English folder; existing historical profiles retain their credentials and lock without movement or duplication.

### Heating and energy

Tests cover all three output modes, fixed vendor name/type assignments, existing analog manual percentage, relay timer cancellation, readback failures and idempotency. Energy tests cover units, import/export sign, house consumption formula, temperature slot assignment and missing 850 °C values. Relay power is never invented.

### HTTPS access and diagnostics

Tests generate native Windows certificates and use real loopback TLS with full chain/IP verification. Private keys remain DPAPI encrypted and temporary loading files are removed. Host/Origin/session/CSRF checks, local-only administration, shared monitor lifecycle, bad configuration and authenticated resource coverage are exercised.

The explicitly passwordless mode is tested separately. Missing credentials are accepted only after explicit valid configuration; existing configurations remain protected. HTTPS, remote permission boundaries and session/CSRF still apply. Empty setup password writes no hash or plaintext password. A missing session in this mode does not create an unwanted Basic Authentication prompt.

Diagnostics tests check old-backend compatibility, GET-only collection, clearly marked offline fallback and the exclusion of VIN, credentials, session tokens, raw responses and arbitrary text.

### Git updater and command windows

Real temporary local Git repositories test fast-forward, tracked edits, allowed untracked reports, diverged history, missing remote, unexpected origin, ZIP bootstrap/reuse and refusal to overwrite an unrelated directory. Version 1.7.4 adds regression checks for diagnosis aliases created before new ignore rules arrive, arbitrary local filenames with spaces/Unicode, staged new program files, ignored/untracked incoming collisions, file/directory conflicts and an ignored file created after preflight. Local data must survive every case. Updates apply the exact fetched commit without auto-stash or overwriting ignored files. Fake backend control tests protect active monitoring and RAM-only credentials. Actual Windows batch processes verify that Update, Stop, Setup-Network and Setup-Firewall wait for a key after both success and failure and preserve return codes. Update.cmd remains safe when its own file changes during the Git update. No production backend is stopped for these tests.

Startup-choice tests cover explicit browser/backend-only selection, empty input/cancellation/EOF with no start, invalid choices, startup failures, and no menu after a failed update. Launch uses a fresh Python process from the returned Git folder, retaining a custom port and profile with spaces. Real Windows start scripts run harmless argument-recording stubs; backend-only startup is verified to suppress browser opening for both new and reused instances. The updater menu flag is checked in actual batch execution. No real browser, vehicle or energy manager is started by these tests.

## Hardware evidence and limits

A later 1.7.5 report confirms an automatic target stop for an 87% target at 13:41:20 Vienna time. The vehicle reported 88% and interrupted charging at 13:41:36; completion was recorded at 13:41:41, with Smartfox returned to A+ at 0 kW. The report does not contain the SOC/capture that triggered the stop, so it cannot distinguish delayed SOC data from stop latency. This motivated the timing and diagnostic additions; the 1.7.6 optimizations have not yet been validated on a real full charge cycle. The public API documentation was rechecked: the current stated quota is 20 requests/hour/VIN, response headers are authoritative, and a 429 Retry-After must be respected. No refresh/wake endpoint or native Citigo percentage limit is added.

The user separately reported a start at 85% toward an 86% target followed by 0 kW after an uncertain duration. The supplied 1.7.4 live diagnostic report, generated at 11:56 Vienna time, records a start at 11:40:20, an unconfirmed start outcome and active monitoring with no saved stop intent, stop guard or stop cause. Smartfox remains M+, ready (status 2), at 0 kW. The unchanged 85% vehicle capture is from 11:42:24, despite a successful cloud query at 11:55:45. This supports that the app had not requested a stop by report time; it does not identify whether the car or charger interrupted power. Later missing-data protection can still request a precautionary stop. The new diagnostic allowlist includes vehicle state and verified phase/readiness fields. A real phase-switch-to-charging cycle remains necessary. Direct remote inspection was blocked by an untrusted TLS certificate; validation was not disabled. This release must not be presented as proof that the reported interruption or real target-stop behavior is resolved.

The installed Pro 2 / Charger 1 / EM3 00.01.16.08 firmware and local display fields were read. A+ → M+ → A+ was read back successfully after user authorization. SOC and start/stop capabilities were received from the actual Citigo, and the user confirmed physical charging after a start.

The user reported early interruptions and a failure to stop automatically at 82%, continuing to 86% until manually stopped. The supplied report came from backend **1.6.0**. It records the manual stop request at **08:14:44**, an 86% vehicle capture at **08:14:56**, and completion at **08:15:04**, Vienna time on 17 October. At report generation, local power was 0 kW and mode A+. The saved report does not contain earlier SOC history or prove that 86% was known before the manual stop. Quota reservation observed after the session is not by itself proof of the earlier cause.

Version 1.6.1 corrected identified stop gaps, but the exact tablet incident cause and a successful complete automatic percentage-stop cycle on the real car still require confirmation. Delayed telemetry can overshoot a local target. The app does not configure a verified native 82% vehicle limit or implement an unverified wake-up operation.

The tablet network listener had not been set up, as confirmed by the user. A physical second-device HTTPS/certificate-import test remains outstanding. No real passwordless listener is enabled as part of development. Explicit sleep, shutdown, mobile connectivity loss and long-term tablet power behavior are not covered by a continuous hardware trial. The app cannot monitor while Windows is actually asleep or powered off.

## Browser validation

Preview uses fake hardware and an explicit TEST label. The new light theme was checked at 800 × 1280, 640 × 1024, 534 × 854 and 1280 × 800 without page overflow. English/German switching, translated backend status and target-save messages, number/date formatting, language persistence after reload and a target change during simulated charging were verified. Dark mode was checked separately at 640 × 1024. The browser reported no JavaScript errors. These checks must not be confused with a real charging session.

Light mode now uses darker secondary text, stronger control borders, clearer status colours and readable disabled controls. Computed palette contrast ratios are 6.29:1 for secondary text on white, 5.80:1 on device tiles, 5.39:1 on the page background and 7.26:1 for the primary button text. These are checks of the listed colour pairs, not a complete accessibility certification. No charging, heating or polling behavior changed in the theme adjustment.

The simulated 800 × 1280 browser check verified an unreachable vehicle with an enabled Stop button. Clicking Stop produced verified local Off at 0 kW, kept cloud confirmation pending, blocked A+/M+ during the hold and enabled backend exit after the existing settling/readback checks. The displayed normal-mode note identifies the Off hold. This is simulated UI evidence, not a change to the physical tablet.
