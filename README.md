# Transcendent Intake — Reddit Data API access request

This repository documents the purpose and scope of **Transcendent Intake**, a personal,
non-commercial, **read-only** research and monitoring tool, for the purpose of a Reddit Data API
access request. It contains documentation only. No credentials, tokens, or private data are stored
here.

## What it is

A local Python tool that runs on my own computer. It combines several public sources (web search,
email alerts, public product pages, public video metadata) into short personal summaries so I can
decide which discussions are worth reading manually. Reddit is **one optional, read-only signal
source** among several, not the core of the tool.

It uses the **official Reddit Data API** (only after approval), respects rate limits, and sends a
clear, descriptive User-Agent.

## What it does

- Reads **public** posts and comments from a small, fixed set of relevant subreddits.
- Stores only basic public metadata: title, subreddit, URL/permalink, score, comment count, timestamp.
- Produces short personal summaries and ranking signals for my own use.
- Respects API rate limits and uses a clear User-Agent.

## What it does NOT do

- Does not post, comment, vote, follow, message, or moderate.
- Does not read private messages, private communities, or deleted content.
- Does not scrape private content or circumvent Reddit's limits.
- Does not train machine-learning or AI models on Reddit data.
- Does not sell, share, license, or commercialize Reddit data.
- Does not profile users, infer sensitive attributes, or re-identify users.
- Does not combine Reddit data with off-platform identifiers.
- Does not use multiple accounts for the same use case.

## Subreddits

Read-only access is limited to a small, fixed list of topical subreddits, for example:
`r/MTB`, `r/bikewrench`, `r/whichbike`, `r/cycling`, `r/cscareerquestions`,
`r/cscareerquestionsCAD`, `r/cybersecurity`, `r/netsec`, `r/selfhosted`, `r/LocalLLaMA`,
`r/learnpython`, `r/webscraping`, `r/redditdev`.

## Why not Devvit

Devvit is for Reddit-hosted apps, games, subreddit experiences, and moderation tools. This is a
**local** personal tool that runs on my own machine, writes to my own local files, and compares
public Reddit discussions against external sources. It is not a Reddit-hosted app, so it does not
fit the Devvit model.

## Compliance

Use of the Reddit Data API here is intended to comply with the Reddit Data API Terms, the
Responsible Builder Policy, and applicable rate limits. Access is read-only and for personal,
non-commercial use only.
