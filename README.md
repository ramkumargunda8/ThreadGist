🤖 ThreadGist: Reddit Discussion Summarizer
ThreadGist is an AI-powered Reddit bot designed to help users navigate high-traffic discussions by providing concise, high-quality summaries and sentiment analysis of comment trees.

🌟 Features
Smart Summarization: Distills long comment threads into a single response of max 200 words.

Sentiment Analysis: Provides a "vibe check" (Positive/Neutral/Negative) to gauge the community's reaction.

On-Demand Processing: Only runs when summoned via the !summarize command to minimize noise.

Privacy Focused: Includes opt-out links and respects moderator-specific configurations.

🛠️ Technical Stack
Language: Python

API Wrapper: PRAW (The Python Reddit API Wrapper)

LLM Model: Llama 3 (Running locally/via API) for summarization.

Sentiment Engine: Natural Language Toolkit (NLTK) / TextBlob.

🚀 How It Works
Trigger: A user mentions !summarize in a comment.

Data Fetching: The bot retrieves the top-level and relevant child comments using the Reddit API.

Processing: Text is cleaned and passed to the Llama 3 model.

Delivery: The bot posts a formatted Markdown table containing the summary and sentiment dashboard.

📜 Compliance & Ethics
Rate Limiting: Implements exponential backoff to strictly adhere to Reddit's API rate limits.

Transparency: All summaries include a disclaimer that they are AI-generated.

Moderator Friendly: Designed to be invited into subreddits; will not post in subreddits where it is not explicitly permitted.

