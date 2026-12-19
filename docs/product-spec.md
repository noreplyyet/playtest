# Playtest — product spec (draft)

## Problem
- New Stellar apps ship every month but struggle to reach end users.
- When grant support ends and nobody uses the product, teams move to other ecosystems, so the support doesn't turn into lasting value.
- Projects are asked for traction, but there is no path to their first real users.
- Ecosystem posts reach the same small circle; there is no first wave of engagement.
- Incentives work (Drips shows it), but they exist for developers, not for end users.

## Who gets what
| Side | Gives | Gets |
|---|---|---|
| Player | Real usage, test reports, ideas | Share of the season pool, project bonuses, rank and badges |
| Project | A live mainnet app, missions, optional bonus pool | First real users, ranked bug reports with video, retention data for grant applications |
| Funder (e.g. SDF) | The shared season pool | Proof that funded apps are actually used, on-chain and verifiable |

## Three ways to earn
### 1. Use (quests)
- Defined by projects in the no-code **quest builder**: paste a contract address, pick a function (e.g. `send_batch`), set minimums (recipients, amount, network).
- Verified automatically from on-chain data. No screenshots.
- Reward modes: **once**, **every active week**, or **per action**.
- **Active weeks over clicks:** doing something 10 times in one week counts as one week. A season shows week boxes (WK1–WK4) and a week multiplier (e.g. ×1.3 → ×1.5).

### 2. Test (missions)
- Written by the project team: instructions, network, slots, deadline, required proof (screenshot, screen recording, tx hash, device info), max points.
- Players submit issue-style reports: title, type, severity, steps, expected vs actual, proof.
- **AI referee** pre-checks while writing (clear steps? proof attached? on-mission? likely duplicate?) and scores after submission on relevance, reproducibility, proof, originality. Projects can set the weights per mission.
- Points = score × mission max (e.g. 84/100 × 300 = 252). The **team confirms or adjusts** before points count. Duplicates score lower: the first clear report wins.
- The console groups similar reports into **boss bugs**.

### 3. Ideas (feedback)
- Per-project ideas board with upvotes and team status (new, under review, planned).
- Ideas the team adopts earn extra. Short experience surveys earn small points.

## Social and competition
- **Squads** of up to 5 players with a shared weekly goal; top squads split a squad bonus.
- **Captain commission:** when an invited player finishes their first quest, both get +100. The inviter then earns 10% of the points that player scores, **paid from the pool, not from the player**. Ambassadors earn from two levels down. Sign-ups alone earn nothing.
- **Leaderboards:** players, squads, countries, friends. Top countries unlock community rewards (e.g. support for a local ambassador event).

## Pools
- **Season pool:** funded by the program sponsor, split by points at season end.
- **Project bonus pool (optional):** a project adds its own reward (USDC, XLM, its token or perks) on top. Split modes:
  - **Pool** — by share of points on that app
  - **Top 10** — only the top 10 players on that app
  - **Fixed** — a set amount per confirmed report until it runs out
- Funds sit in a Soroban contract; players claim to their own wallet; unused funds return to the project.

## Anti-abuse
- Per-person cap (2% of the pool).
- Minimum amounts on quests; active-week logic instead of raw counts.
- Wallet history / funding-source clustering to flag sybils.
- Review window before payout; team confirmation on all reports.
- Social posts never earn points (keeps the program within X's rules on paid engagement).

## Project onboarding
- Request form on the landing page: project name, app link, contact, optional bonus pool size.
- Mainnet apps only for quests; testnet allowed for missions.

## North-star metric
Monthly **returning** users per project (how many stayed), not how many tried once.

## MVP (season 1)
- 3–5 projects, quests + missions + ideas, manual payout review.
- Later: squads and captain commission, quest builder self-serve, bonus pools, levels and badges.

## Open questions
- Pool size and sponsor; legal review of rewards by country.
- Which AI model scores reports and how appeals work.
- Build quest verification and payouts in-house or on an incentives engine with Stellar support (see landscape).
