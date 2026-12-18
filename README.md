# OpeningLab

**Every chess opening, one board.** OpeningLab is a web app for learning and practising chess openings. It combines an opening library, an interactive board, real game statistics and an AI coach in one place.

**Live site:** https://d3inh4hppm9dw6.cloudfront.net

## What it does

Most opening tools make you choose between a static reference that tells you the moves and an engine that tells you the best move without explaining why. OpeningLab sits in between: you explore a line, see how real players actually respond, and drill it until it sticks.

- **A curated library of 42 openings.** They are grouped the way players think about them: 1.e4 and 1.d4 (each split into playing White and playing Black), Hypermodern systems, and Gambits & tactical lines such as the Alien, Danish, Fried Liver and Stafford. Each opening shows as a small board card, and filter pills narrow the list by colour or family.
- **An interactive board.** Open any card to get a draggable board, the move list, and a stats panel showing the variation name, how many games reached the position, the White/draw/Black result split, and the most popular replies, also drawn as arrows on the board.
- **Real game data.** The statistics come from millions of rated games in the Lichess opening explorer, so the replies shown are the ones you will actually face.
- **Drill mode.** Play your side's book moves while the board answers. A wrong move is rejected, and repeated misses reveal a hint. Finished lines are marked as drilled.
- **An AI coach.** "Explain this position" gives a short plain-English explanation of the plans for both sides, written by a large language model on Amazon Bedrock.

## How it's built

OpeningLab is a fully serverless application on AWS, built for MSIT 5650 (Advanced Cloud Computing) at UMass Lowell, Fall 2026. It uses 11 AWS services.

![OpeningLab architecture](OpeningLab-architecture.png)

- **Front end:** a single-page app served worldwide over HTTPS by Amazon CloudFront from a private Amazon S3 bucket.
- **API:** Amazon API Gateway exposes two routes, `/explorer` for game statistics and `/coach` for AI explanations, both handled by one AWS Lambda function.
- **Caching:** Lambda checks an Amazon DynamoDB cache before calling Lichess, and keeps each position's stats for 7 days. Repeat visits are faster and send no extra traffic to Lichess.
- **AI:** the coach route sends the opening, moves and position to Amazon Nova 2 Lite on Amazon Bedrock.
- **Security:** the Lichess API token lives in AWS Secrets Manager, never in the browser or this repo. The Lambda role is limited to exactly the resources it uses. The API is rate-limited and only accepts browser calls from the site's own domain.
- **CI/CD:** every push to this repository triggers AWS CodePipeline, which deploys the new version automatically.
- **Operations:** Amazon CloudWatch collects logs and metrics and runs a dashboard and error alarm, Amazon SNS sends alert emails, and AWS Budgets watches the monthly spend.

## Design decisions

- **Serverless over servers.** Nothing runs or costs money while nobody is using the site, and it scales automatically when traffic arrives.
- **Cache first.** Opening positions repeat constantly, so caching them cuts response time and respects Lichess's rate limits.
- **Secrets stay server-side.** Lichess now requires a token for its explorer API, so every call goes through Lambda. Visitors never see a key.
- **A small, cheap model.** Short positional explanations don't need a large model. Nova 2 Lite keeps each answer to a fraction of a cent.
- **One-file front end.** The whole interface is one HTML file with no build step, so deploys are a simple copy.

## Built with

- **AWS:** Lambda, API Gateway, Bedrock, CodePipeline, S3, CloudFront, DynamoDB, Secrets Manager, CloudWatch, SNS, Budgets
- **Front end:** HTML, CSS and JavaScript, [chessground](https://github.com/lichess-org/chessground) for the board, [chess.js](https://github.com/jhlywa/chess.js) for move rules
- **Data:** the [Lichess opening explorer](https://lichess.org/api#tag/Opening-Explorer)

## Author

**Arsam Ahmad**, MS Computer Engineering (AI & ML), UMass Lowell
