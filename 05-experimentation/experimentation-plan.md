# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | B6 Driver Alerts: an instant upload status for proof-of-delivery (POD) photos. If a photo fails or doesn’t finish uploading within 10 seconds, the driver gets a red “Photo didn’t upload – retry” banner with vibration and sound, plus a one-tap Retry button, without leaving the stop screen. “✓ Uploaded” only shows after a confirmed success. With no signal, the photo is saved and retried automatically. The driver gets a warning but is never blocked from moving to the next stop. |
| Persona | The frontline delivery driver. They run dozens of stops a day, often one-handed, outdoors and against the clock, on routes with unreliable signal (UXR-01, UXR-06, UXR-11). |
| Expected outcome | Drivers find out at the doorstep whether their POD photo uploaded, and fix failures in the app. They stop retaking photos “three times” and texting the dispatcher, so more deliveries are recorded in RouteLogic at the stop, not rebuilt by coordinators afterwards. |
| Primary success metric | Doorstep in-app confirmation rate: the % of stops with a POD photo that uploads successfully within 2 minutes of arriving at the stop. |
| Baseline rate | About 65% of stops. Around 35% of POD photos fail silently on weak signal (UXR-07, BUG-2061). Confirm this number from the control group in week 1. |
| Guardrail metric | Compliance record completeness: the % of stops with all required fields and a POD attached. This is the objective, per-stop version of your M3 guardrail (Manager Compliance CSAT ≥ 3.9). CSAT moves too slowly to read within an A/B test. |
| Guardrail boundary | Completeness in the variant must not drop more than 2 points below control. Manager Compliance CSAT must stay at 3.9 or higher in the post-pilot survey. |
| Second guardrail | Average time at stop (arrival to tapping “Next stop”) must not rise more than 15 seconds compared with control. This catches a different harm: the alert and retry slowing drivers down, which would push them back to texting dispatch. |
| Minimum Detectable Effect | +5 pts (65% → 70% doorstep in-app confirmation rate) |
| Sample size per arm | ~1,380 stops per group (~2,760 total), randomised by driver: ~15 drivers per arm across the pilot accounts |
| Traffic split | 50 / 50, split by driver within each pilot account and balanced across Android and iOS |
| Test duration | 14 days (≥ 2 weekly cycles). The sample fills in about 3 days at ~1,200 stops a day, but running two full weeks covers weekday and weather variation. |
| Significance threshold | p < 0.05 (95% confidence), 80% power |

## Control vs. Variant
- **Control (A):** The driver takes a POD photo, and it uploads in the background with no status, no error message and no retry. On weak signal, about 35% of POD photos fail silently (UXR-07, BUG-2061). The driver leaves the doorstep not knowing whether the delivery was recorded, so they retake the photo “three times” or give up and text the dispatcher (UXR-01). Those deliveries end up in a chat thread instead of RouteLogic. Downstream, coordinators spend 14.6 min a day logging compliance against a 3-min benchmark, and only 48% get that far in their daily workflow (M3 Snapshot 2). Driver × Compliance CSAT is 2.8/5 at 64% adoption (M3 Snapshot 3). Estimated doorstep in-app confirmation rate: about 65%.
- **Variant (B):** One change: an upload status with a failure alert and one-tap retry for POD photos (B6 Driver Alerts, M4 PRD).

Screens:

- Stop screen (entry point): current stop address, recipient, and a large “Take POD photo” button usable with one thumb.
- Upload status (feature core): photo thumbnail with a live status of Uploading… → Failed. On failure, a full-width red alert banner “Photo didn’t upload – retry” with a large one-tap Retry button and a vibration/sound cue, all without leaving the stop.
- Delivery confirmed (success): big green “✓ Uploaded” with timestamp and time-from-arrival (e.g. “Confirmed in 0:48”), and a “Next stop” button.

Functional requirements:

- The system must show the upload status (Uploading / Failed / Uploaded) within 1 second of the photo being taken.
- The system must treat an upload with no success response within 10 seconds as Failed. No upload may stay “Uploading” with no result.
- The system must show the failure alert on the current stop screen, with no navigation required.
- The system must provide a Retry button at least 56px tall, reachable with one thumb in the bottom third of the screen.
- The system must show “✓ Uploaded” only after a confirmed success, never optimistically.
- The system must keep the “Next stop” button visible but marked “POD missing” until an upload succeeds, so the driver is warned but never blocked.
- **Held constant (isolation check):** Identical in both arms:

- App version and release build (the variant is behind a feature flag, assigned by driver)
- The three-screen delivery confirmation flow (the one-tap redesign is a “Won’t” in the PRD)
- Camera, photo capture, compression and the upload backend/API
- Route list, stop order, map and the route optimiser
- Existing notifications and dispatcher messaging; no new SMS, email or route-change alerts
- Offline behaviour for the route and stop list (no full offline mode)
- Required compliance fields and how records reach coordinators and managers
- Coordinator and manager dashboards and reporting
- Onboarding and training: no extra briefing for variant drivers beyond the in-app alert
- Pilot accounts, routes, device mix (Android/iOS) and test period: both arms run at the same time in the same accounts

## Hypothesis
> I believe that B6 Driver Alerts: an instant upload status for proof-of-delivery (POD) photos. If a photo fails or doesn’t finish uploading within 10 seconds, the driver gets a red “Photo didn’t upload – retry” banner with vibration and sound, plus a one-tap Retry button, without leaving the stop screen. “✓ Uploaded” only shows after a confirmed success. With no signal, the photo is saved and retried automatically. The driver gets a warning but is never blocked from moving to the next stop. for The frontline delivery driver. They run dozens of stops a day, often one-handed, outdoors and against the clock, on routes with unreliable signal (UXR-01, UXR-06, UXR-11). will result in Drivers find out at the doorstep whether their POD photo uploaded, and fix failures in the app. They stop retaking photos “three times” and texting the dispatcher, so more deliveries are recorded in RouteLogic at the stop, not rebuilt by coordinators afterwards., as measured by a +5 pts (65% → 70% doorstep in-app confirmation rate) change in Doorstep in-app confirmation rate: the % of stops with a POD photo that uploads successfully within 2 minutes of arriving at the stop. within 14 days (≥ 2 weekly cycles). The sample fills in about 3 days at ~1,200 stops a day, but running two full weeks covers weekday and weather variation.. We will protect Compliance record completeness: the % of stops with all required fields and a POD attached. This is the objective, per-stop version of your M3 guardrail (Manager Compliance CSAT ≥ 3.9). CSAT moves too slowly to read within an A/B test. throughout the test.

## Shipping criteria
> We will **ship** if Doorstep in-app confirmation rate: the % of stops with a POD photo that uploads successfully within 2 minutes of arriving at the stop. improves by ≥ +5 pts (65% → 70% doorstep in-app confirmation rate) at p < 0.05 (95% confidence), 80% power and Compliance record completeness: the % of stops with all required fields and a POD attached. This is the objective, per-stop version of your M3 guardrail (Manager Compliance CSAT ≥ 3.9). CSAT moves too slowly to read within an A/B test. does not reach Completeness in the variant must not drop more than 2 points below control. Manager Compliance CSAT must stay at 3.9 or higher in the post-pilot survey. after 14 days (≥ 2 weekly cycles). The sample fills in about 3 days at ~1,200 stops a day, but running two full weeks covers weekday and weather variation..
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 14 days (≥ 2 weekly cycles). The sample fills in about 3 days at ~1,200 stops a day, but running two full weeks covers weekday and weather variation., no results reviewed before this date.
