# Playtest

**Play. Test. Get paid.** An end-user incentive program for the Stellar ecosystem.

Stellar has strong incentives for builders (SCF, Drips, hackathons) but almost none for the people who are supposed to *use* what gets built. Playtest is the user-side counterpart: players try live Stellar apps, run the tests teams ask for, share ideas, and split a monthly reward pool by score.

> Status: clickable design prototype. No backend, wallet or contracts yet. All names, numbers and users shown are sample data.

## Try the prototype

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
# or
python3 -m http.server 8000
```

A small **PROTOTYPE** bar in the bottom-right corner jumps between screens.

| Screen | File | Who |
|---|---|---|
| Landing page + team request form | `index.html` | Everyone |
| Player home (season map, games, high scores) | `play.html` | Player |
| Test mission (bug report with proof, referee check) | `mission.html` | Player |
| Squads, captain invites, country leaderboard | `squads.html` | Player |
| Project console (scoreboard, boss bugs, review queue) | `console.html` | Project team |
| Quest builder + bonus pool | `builder.html` | Project team |

### Publish with GitHub Pages
Settings → Pages → Source: *Deploy from a branch* → `main` / root. The site is plain HTML, so no build step is needed.

## How it works (short)

1. **Use** — on-chain quests, verified automatically. Active *weeks* count, not clicks: using an app in 4 different weeks beats 4 times in one day.
2. **Test** — missions written by the project team. Players submit issue-style reports with screenshots or video. An AI referee scores relevance, reproducibility, proof and originality; the team confirms before points count.
3. **Ideas** — suggestions and reviews on each project's board. Ideas the team adopts earn extra.

At season end the pool is split by points. Max 2% of the pool per person.

More detail: [`docs/product-spec.md`](docs/product-spec.md) · Landscape: [`docs/landscape.md`](docs/landscape.md)

## Repo layout

```
index.html  play.html  mission.html  squads.html  console.html  builder.html
assets/     logos and favicon
docs/       product spec and competitive landscape
```

Project logos (sendall, Zarf, Koul, Sub Rosa) belong to their owners and are used here only as placeholders for the prototype.
