# Reddit Finance Aggregator

A read-only content discovery tool for trending financial discussions on Reddit.

## 📊 Purpose

This application helps finance enthusiasts stay informed about market trends and community sentiment by aggregating high-quality content from multiple finance subreddits.

## 🎯 Features

- Fetches trending posts from finance-related subreddits
- Filters content by upvote score and recency
- Read-only operations (no posting, voting, or commenting)
- Respects Reddit's API rate limits
- OAuth 2.0 authentication

## 📡 Subreddits

- r/wallstreetbets
- r/stocks
- r/investing
- r/personalfinance
- r/crypto

## 🔧 Technical Details

- **API Endpoints**: Read-only GET requests to `/r/{subreddit}/hot.json`
- **Authentication**: OAuth 2.0 (script-type application)
- **Rate Limiting**: Max 60 requests per minute with exponential backoff
- **Data Collected**: Post title, score, timestamp, media URLs, permalink
- **No User Data**: Does not collect personal information

## 🚀 Usage

This is a personal learning project to understand Reddit's API. The bot runs server-side and aggregates data into an external dashboard for educational purposes.

## 📋 License

Personal use only - Educational project
