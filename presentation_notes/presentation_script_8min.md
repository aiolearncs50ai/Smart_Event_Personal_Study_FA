# Smart Event Intelligence — 8-Minute Speaker Script & Judge Q&A

**iWISE AI & Web Programming Challenge · Challenge 20**

> **Target time:** 8 minutes (leaving 2–5 minutes for Judge Q&A).
> **Note:** Open `reports/dashboard.html` before presenting so you can read the exact values shown on screen if any number varies slightly between runs.

---

## Live Demo Setup (3 Ways to Open the Dashboard)

1. **Online (GitHub Pages):** `https://aiolearncs50ai.github.io/smart-event-intelligence/reports/dashboard.html`
2. **Offline (no internet):** Double-click `reports/dashboard.html` in any browser.
3. **Local server + REST API:** Activate `.venv` inside the project folder, run `python -m smart_event.cli serve --port 8000`, and open `http://127.0.0.1:8000`.

---

## Speaker Script (8 Minutes)

### Part 1 — Problem and Datasets (0:00 – 2:00)
*Slide 1 → Slide 2*

Hello everyone. Thank you for your time.

When 150 people register for a workshop, they do not all come. If we guess too high, we waste food, money, and seats. If we guess too low, the room gets too full, and we miss the chance to invite people from the waitlist.

For Challenge 20, we built **Smart Event Intelligence**. Before an event starts, our system gives four things: the chance that each person will come, an Attend or Not Attend label, the expected total number of people, and clear advice for capacity and the waitlist.

There is no official dataset for this challenge, so we used two datasets. They are different, and each has a clear job.

The first is **simulated**: 14,075 registrations and 150 events. It has room capacity, waitlists, ticket price, calendar invites, and email opens. We use it to test our full capacity advice.

The second is **real**: the Kaggle Medical Appointment dataset, with 110,527 real visits. It shows real human behavior, but it has no room capacity, no waitlist, and no calendar or email data. We use it to prove that our predictions are accurate on real people.

In the real data, about a third of visits are same-day walk-ins, and almost all of them come. So we added a track called **Advance-Only**. It checks only bookings made at least one day before.

---

### Part 2 — How the Model Works (2:00 – 3:30)
*Slide 3 → Slide 4 → Slide 5*

Our system has three main ideas.

First, **no data leakage**. We calculate a person’s history only from earlier events, never from the future. An automatic `pytest` test checks this by changing future answers and confirming that past features do not change.

Second, **calibrated probabilities**. We compared five models and ranked them by calibrated Brier score. Logistic Regression with isotonic calibration was best on all four tracks, although the differences between models were small. We chose it because it is simple and explainable. Its ROC-AUC is about `0.76` on simulated events and `0.73` on real data.

A quick note about **F1-score**. In the real data, about 80% of people come. A lazy model that says “everyone comes” gets an F1 of `0.898`, but it learns nothing: its Balanced Accuracy is only `0.500`. So we tune for Balanced Accuracy. Our model gets `0.672`. Our F1 is lower on purpose, because the model really separates people who come from people who do not.

Third, **capacity planning**. We do not just count labels. We add the calibrated probabilities using the Poisson-Binomial distribution, and we add a noise factor for things like bad weather. Compared fairly with a fixed historical average, our system cuts cost by about `41%` on simulated events and `35%` on real data.

---

### Part 3 — Live Demo on `EVT-121` (3:30 – 6:30)
*Slide 6 → open `reports/dashboard.html`*

> **▶ ACTION:** **Evaluation Track** → `"Educational Events (Simulated) — Unseen Future Events"`. Then **Tab 1 (`Capacity Simulator`)** → select **`EVT-121`**.

This is our dashboard. I start with the simulated educational track, because it has real capacity and waitlists. This is `EVT-121`, a webinar with `152` seats. `190` people registered: `152` confirmed and `38` on the waitlist.

Our model predicts `140.2` attendees, with an 80% range from `123` to `158`. So it recommends inviting `19` people from the waitlist and preparing `147` catering units. In reality, `143` people came. We can also change the seat cost and see the budget change live.

> **▶ ACTION:** **Tab 4 (`Live Tester & CSV Upload`)** → **Calendar Invite Status** = `Accepted`, then `Declined`.

Now let’s test one person. With the calendar invite **Accepted**, the chance of attending is `89.9%`. This person is in the **Committed** group.

The chart shows the top reasons: green pushes the chance up, red pushes it down.

Now I change the invite to **Declined**. The chance drops to `56.5%`. This person moves to the **Persuadable** group, so we should send a reminder. And “Calendar: declined” becomes the biggest red bar.

> **▶ ACTION:** Same **Tab 4**, scroll down → click **`Run Demo on EVT-121`** → **`Download Action Playbook`**.

Finally, one click scores all `190` registrations. We get an action playbook: who to invite from the waitlist, and who needs a reminder. We can download it as a CSV. Locally, it uses our Python REST API. On GitHub Pages, it runs offline inside the browser.

---

### Part 4 — Honest Limits and Ending (6:30 – 8:00)
*Slide 7 → Slide 8*

Before I finish, here are four honest limitations.

First, the educational data is simulated. And on the real medical data, capacity is assumed, so the cost savings there are a benchmark, not a real clinic cost.

Second, for late sign-ups, our 80% range covers only `65%` of cases. In that test, a simple average was slightly cheaper than our buffer, but our buffer cut overflow events from `20%` to about `9%`.

Third, the noise factor reached its limit of `6.0` on educational data because of shared shocks like weather or exams.

Fourth, on the Advance-Only track, ROC-AUC is `0.60`, because the Kaggle data has no calendar or email information.

The main message is simple: **calibrated probabilities, not yes-or-no labels, are what make capacity planning reliable.**

All results can be reproduced with one command, and `8` out of `8` tests pass in GitHub Actions. We also clearly disclose that we used **Antigravity, Hydrogen model only**, to help write code structure, the web dashboard, and documents.

Thank you very much. I am ready for your questions.

---

## Judge Q&A (Short Answers)

1. **Why did Logistic Regression beat XGBoost?**
   “We ranked models by calibrated Brier score, and Logistic Regression was best, but the differences were small. We chose it because it is simple, fast, and easy to explain.”

2. **Why is your medical F1 lower than All-Attend?**
   “About 80% of people come, so saying ‘everyone comes’ gives a high F1 but zero information. We tune for Balanced Accuracy to really catch no-shows, and we use probabilities for capacity.”

3. **How do you stop data leakage?**
   “We split events by date. History uses only earlier events. And a `pytest` test changes future labels to prove past features do not change.”

4. **Where is the web programming part?**
   “A live GitHub Pages dashboard with a capacity simulator, local explanations, a one-click CSV demo, a playbook download, and a local Python REST API at `/api/predict`.”

5. **Why two datasets, and how are they different?**
   “The simulated one has capacity, waitlists, and event features, so it tests our full capacity advice. The real Kaggle one proves prediction accuracy on real people, but it has no real capacity, so we assumed it as 90% of registrations.”

6. **Why is the Advance-Only AUC only `0.60`?**
   “It is a harder, more honest problem. Same-day walk-ins almost always come, so removing them leaves less signal. We report it openly.”
