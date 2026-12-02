# GTM Launch Plan, RouteLogic (B2B)

| Field | Value |
|---|---|
| Feature | B6 Driver Alerts (“POD didn’t upload, retake now”). When a proof-of-delivery photo fails or times out, the driver gets an alert on the stop screen at the doorstep within seconds, with vibration and sound. They can retry with one tap without leaving the stop, and they only see a clear “✓ Uploaded” once the upload is actually confirmed. |
| Goal | Engagement |
| Launch tier | M, Targeted |

## Goal & Audience
- **Goal:** Engagement, The feature lives inside the RouteLogic driver app that drivers already use, so there’s nobody new to make aware and nothing new to sell. The problem is behavior. Drivers already have the app, but they work around it: they retake photos “three times” and text the dispatcher instead of confirming in the app, because about 35% of POD photos fail silently (UXR-07). The launch succeeds only if drivers trust the app again and confirm each stop in it. That shows up as the doorstep in-app confirmation rate rising from about 65% to 90% or more. It also matters now because 4 of 5 churning accounts cite complexity and our largest account is trialing a leaner competitor. Visible frontline usage is the evidence we need before renewal talks.
- **Target audience:** Existing frontline delivery drivers at current RouteLogic customer accounts who already use the driver app to capture POD photos. The focus is on drivers who run routes with weak or unreliable signal (rural, underground and dense urban stops), where silent upload failures happen most. Rollout starts with drivers at the 3 pilot accounts and our largest enterprise account, then expands to all driver-app users. The secondary audience is the coordinators at those accounts. They receive the flagged no-POD stops and are the ones who stop texting drivers for confirmation.

## Launch Tier
- **M, Targeted**, Reach: this goes to existing users only: frontline drivers who already use the driver app, plus the coordinators at their accounts. It doesn’t reach managers or new markets, and nothing about it needs press or a public campaign.

Revenue impact: it’s indirect but real. The feature doesn’t add a new SKU or price. It goes after the main churn driver, since 4 of 5 churning accounts cite complexity. It also protects our largest enterprise account, which is trialing a leaner competitor, by showing that drivers can complete compliance in the app.

What silence would risk: if we ship without telling drivers, they’ll keep their old habits. They’ll retake photos “three times” and text dispatch, and they’ll treat the new alert as noise. The confirmation rate wouldn’t move from about 65%, and coordinators would keep rebuilding records by hand. Silence would waste the feature.

Why not L or XL: it’s one focused feature inside an existing flow. A multi-channel campaign would be over-investing. Driver habits change through in-app guidance and coordinator briefings, not through marketing.

## Channels
1. **Owned: Owned: in-app guidance on the driver app’s stop screen. Drivers already open the app at every stop, so this reaches them at the exact moment the feature matters. A one-time first-run tip appears the first time they take a POD photo after the update: “We’ll now tell you if your photo didn’t upload. One tap to retry, and ✓ means you’re done.” A short “What’s new” card follows at the start of the next route. Drivers work one-handed against the clock, so the message has to sit inside the flow they’re already in, not in an email they’ll never read.**
2. **Owned: Owned: a CSM-led rollout and coordinator/dispatcher briefing. Coordinators and dispatchers are the people drivers listen to, and they’re the ones receiving the “delivered” texts today. Customer Success runs a 15-minute briefing for each pilot account and for our largest account. Coordinators then pass one message to drivers at the morning stand-up and in the dispatch WhatsApp group: “Trust the ✓ — no more texting deliveries.” This is how we change the habit, because drivers take their cue from dispatch, not from RouteLogic marketing.**
3. **Earned: Earned: pilot results as proof, plus word of mouth from dispatch. We’d turn the pilot data into a short customer story, something like “In-app confirmations rose from about 65% to 90%, and coordinators stopped rebuilding compliance records by hand.” CSMs and account managers share it with fleet managers and operations leads at renewal conversations, starting with our largest account. Managers are the buyers who are weighing the leaner competitor, and proof from peer fleets carries more weight with them than our own claims. No paid channels, because the audience is internal to our user base and an M-tier launch doesn’t justify paid spend**

## Enablement & Assets
Customer Success: a coordinator briefing deck (5 slides covering what changed, what drivers will see, what flagged stops mean and how to stop the text workaround), a 60-second demo video of the fail → retry → ✓ Uploaded flow, and a ready-to-paste WhatsApp/stand-up message for dispatchers.

Sales / account managers: a one-pager for managers that leads with compliance completeness and time saved, plus the pilot results story to use at renewals.

Support: an FAQ and troubleshooting guide covering “Saved – will upload when signal returns”, what happens after 3 failed retries, phone on silent, and duplicate POD concerns. It includes a macro for “my photo says failed but I’m sure it sent”.

In-app: first-run tip copy, the “What’s new” card and release notes.

Shared language across all teams: “Know at the doorstep, fix with one tap, ✓ means done.”

## Ownership, Budget & Timeline
- **Ownership & budget:** Ownership:
Me (PM): overall launch owner. Go/no-go decision, success dashboard, and the weekly confirmation-rate readout.

Lead engineer (one of the 2 on the pilot team): production readiness, the event logging behind the doorstep confirmation rate, and rollback if false “✓ Uploaded” appears.

Product designer: first-run tip, “What’s new” card and the 60-second demo video.

Lead CSM for our largest account: coordinator briefings at the pilot accounts and our largest account, plus the WhatsApp/stand-up message for dispatchers.

Product marketing manager: one-pager for managers, release notes and the pilot results story.

Support team lead: FAQ, troubleshooting macros and tagging of POD-related tickets.

Account manager for our largest account: using the pilot results at the renewal conversation.

Budget:
No paid media. The tier is M and the audience is our existing users, so the external spend is close to €0.

Main cost is people’s time, about 2–3 days of CSM time for briefings across 4 accounts, about 2 days of design for in-app assets and the demo video, and about 2 days of PMM time for the one-pager and story.

Gap: no in-app messaging tool. If the driver app has no first-run or “What’s new” component, the 2 engineers have to build it. Building it competes with pilot fixes, so it needs to be flagged and approved before the plan is locked.

Gap: no pilot results yet. The customer story and the manager one-pager depend on real numbers, so they can’t be finished until Phase 2.

Gap: no driver-facing support channel. Drivers can’t easily reach Support today, so we rely on coordinators to pass issues on.

Risk: coordinator time. Customers have to give up 15 minutes per account for the briefing, which needs a commitment from each account’s ops lead.
- **Timeline:** Phase 1 – Beta (weeks 1–4): run the pilot with 3 accounts. Week 1 sets the baseline confirmation rate, weeks 2–4 run the alert flow. We brief pilot coordinators, test the first-run tip, collect FAQs from real Support tickets, and check the guardrails: Manager Compliance CSAT at 3.9 or higher, compliance completeness, and 0 false “✓ Uploaded”. This phase ends in a go/no-go decision against the ≥90% target.

Phase 2 – Launch moment (weeks 5–6): roll out to all driver-app users, turning on the first-run tip and “What’s new” card for everyone. CSMs brief coordinators, starting with our largest account. We publish release notes, send the manager one-pager, and Support goes live with its macros.

Phase 3 – Post-launch (weeks 7–12): track confirmation rate, coordinator compliance time and the guardrails weekly. We publish the pilot results story and use it in renewal conversations at our largest account. We then decide what’s next based on the data: promote the Should-have auto-retry if repeat failures continue, or move on to the one-tap confirmation redesign.

## Success Metrics
- **Metrics:** - Doorstep in-app confirmation rate (primary): the share of stops with a POD uploaded successfully within 2 minutes of arrival. It should go from about 65% or less to 90% or more within 6 weeks of launch.

- Photo retakes per stop: the average number of POD photos taken per stop should drop from about 3 on weak-signal routes toward 1.2 or fewer. This shows drivers trust “✓ Uploaded” instead of photographing “just in case”.

- Coordinator compliance time: daily time spent logging compliance should fall from 14.6 minutes to 5 minutes or less, because fewer records need rebuilding by hand.

Guardrail: Manager Compliance CSAT stays at 3.9 or higher, and compliance record completeness holds or improves.
- **Bad signal to watch for:** - The alert fires but the confirmation rate stays flat. If drivers see the “didn’t upload” alert often but the rate stays under about 75%, they’re ignoring it or skipping the retry. That’s an adoption problem (the alert is noise, or the briefings didn’t land), not a technical one. - The confirmation rate rises but retakes don’t fall. Drivers still don’t trust the “✓”, so the messaging and first-run tip aren’t working. - The confirmation rate rises but coordinator time stays at about 14.6 minutes. Drivers are fixed, but the coordinator workflow is still broken, which means the value isn’t reaching the people who feel the churn pain. - Many stops get stuck in “Saved – will upload” or hit 3 failed retries. The problem is signal, not behavior, and the alert can’t fix it. - Manager Compliance CSAT drops below 3.9. Speed came at the cost of audit quality, so we stop the rollout.
- **Likely post-launch decision:** Iterate. The most likely outcome is that the confirmation rate jumps on routes with weak signal but stalls on routes with no signal. In that case drivers are notified, but a manual retry can’t succeed. I would then promote the Should-have offline queue with automatic retry to a Must, and tune how often the alert fires.  - Double down: if we reach 90% or more, retakes fall to 1.2 or fewer and the guardrails hold, we put the proof in front of our largest account at renewal and fund the next feature, the one-tap confirmation redesign (cutting three screens to one). - Pivot: if drivers confirm in the app but coordinator compliance time doesn’t fall, we shift effort to the coordinator side and auto-capture compliance data from dispatch actions. - Deprioritize: we pause the rollout only if Manager Compliance CSAT drops below 3.9 or any false “✓ Uploaded” appears.
