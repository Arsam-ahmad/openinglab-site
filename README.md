# OpeningLab

A dark-themed web app for learning chess openings. Pick an opening, drag the pieces, and see which replies real players choose and how those games turned out. Drill mode tests you on the book moves until you know the line by heart.

Built as Project 2 for MSIT 5650 (Advanced Cloud Computing) at UMass Lowell, Fall 2026. It runs as a serverless app on AWS.

**Live site:** https://YOUR-CLOUDFRONT-DOMAIN.cloudfront.net

![OpeningLab architecture](OpeningLab-architecture.png)

## Features

- **42 openings** in four groups: 1.e4 and 1.d4 (each split into White and Black), Hypermodern, and Gambits & tactical lines, including the Alien, Danish, Fried Liver and Stafford.
- **Filter pills** for White, Black, 1.e4, 1.d4, Hypermodern and Gambits, plus a search box.
- **Interactive board:** a move list on the left, a draggable board in the middle, and on the right the variation name, how many games reached the position, the White/draw/Black result split, and the top replies (also drawn as arrows on the board).
- **Drill mode:** play your side's book moves while the board answers. A wrong move shakes the board, and two misses show a hint arrow.
- **AI coach:** "Explain this position" asks Amazon Bedrock for a short plain-English explanation of the plans for both sides.

## How it works

1. **The site loads.** CloudFront serves `index.html` from a private S3 bucket. Only CloudFront can read the bucket, through Origin Access Control.
2. **The page asks for stats.** It calls `GET /explorer?fen=<position>` on API Gateway, which invokes one Lambda function.
3. **Lambda checks the cache first.** On a DynamoDB hit, it answers straight away. On a miss, it reads the Lichess token from Secrets Manager, fetches the stats from the Lichess opening explorer, and caches the result for 7 days.
4. **The coach.** `POST /coach` sends the opening, the moves and the position to Amazon Nova 2 Lite on Bedrock and returns its answer.
5. **Deploys are automatic.** Each push to this repo triggers CodePipeline, which copies the site into S3.
6. **Monitoring.** CloudWatch collects logs and metrics, an API 5xx alarm emails through SNS, and AWS Budgets alerts before monthly spend passes $5.

## AWS services

| Service | Tier | Role |
| --- | --- | --- |
| AWS Lambda | Tier 1 | Backend logic for `/explorer` and `/coach` |
| Amazon API Gateway (HTTP API) | Tier 1 | Public API with CORS and throttling |
| Amazon Bedrock (Nova 2 Lite) | Tier 1 | AI coach |
| AWS CodePipeline | Tier 1 | CI/CD from GitHub to S3 |
| Amazon S3 | Tier 2 | Private storage for the site |
| Amazon CloudFront | Tier 2 | HTTPS content delivery |
| Amazon DynamoDB | Tier 2 | 7-day cache of opening stats |
| AWS Secrets Manager | Tier 2 | Stores the Lichess API token |
| Amazon CloudWatch | Tier 2 | Logs, dashboard, alarm, Logs Insights |
| Amazon SNS | Tier 2 | Alarm emails |
| AWS Budgets | Tier 2 | Cost alert |

## Repository contents

| File | Purpose |
| --- | --- |
| `index.html` | The whole front end: layout, styles, opening catalogue and app logic in one file |
| `README.md` | This file |
| `OpeningLab-architecture.png` | Architecture diagram |

The Lambda code is not in this repo; it is deployed separately in the Lambda console. Everything here is copied to a public website, so this repo must never hold secrets. The Lichess token lives only in Secrets Manager.

## Configuration

The site switches from labelled demo data to live data once it knows the API address. Set it near the top of the script in `index.html`, with no trailing slash:

```js
const CONFIG = { API_BASE: 'https://YOUR-API-ID.execute-api.us-east-1.amazonaws.com' };
```

Commit the change and CodePipeline redeploys the site within about a minute.

## Run it locally

No build step is needed. From the repo folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. With `API_BASE` left empty, the site uses demo numbers and says so on the page.

## Credits

- Game statistics: [Lichess opening explorer](https://lichess.org/api#tag/Opening-Explorer)
- Board and pieces: [chessground](https://github.com/lichess-org/chessground) (GPL-3.0)
- Move rules: [chess.js](https://github.com/jhlywa/chess.js) (BSD-2-Clause)
- Fonts: Sora and Inter via Google Fonts

## Author

Arsam Ahmad, MS Computer Engineering, UMass Lowell
