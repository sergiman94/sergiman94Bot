# sergiman94Bot

A Twitter bot built with Node.js that automatically retweets content based on keyword filters and posts random images from external image APIs at scheduled intervals.

## Description

This bot performs automated Twitter actions on a timed schedule:

- **Keyword-based retweeting**: Searches Twitter for tweets matching specific keyword patterns (e.g., words starting with "alien", "game", "hack") and retweets them at configurable intervals (5, 8, and 11 minutes).
- **Image posting**: Fetches random images from the [Pexels API](https://www.pexels.com/api/) and posts them as tweets with photographer credit (every 15 minutes).
- **Unsplash integration**: Supports fetching and posting random images from the [Unsplash API](https://unsplash.com/developers).
- **Real-time streaming**: Can track tweets in real time by keyword using the Twitter streaming API.
- **Audio notifications**: Plays a sound notification on successful retweet or image post.

## Tech Stack

- **Runtime**: Node.js
- **Twitter API client**: [twit](https://github.com/ttezel/twit) - Twitter API client for Node.js
- **HTTP requests**: [request](https://github.com/request/request) / [unirest](https://github.com/Kong/unirest-nodejs)
- **Word generation**: [an-array-of-english-words](https://github.com/words/an-array-of-english-words) - used to generate random words for search queries
- **Audio playback**: [play](https://www.npmjs.com/package/play) - plays sound notifications on successful actions

## Project Structure

```
sergiman94Bot/
├── app.js              # Main entry point - initializes the bot and schedules actions
├── src/
│   └── Bot.js          # Core bot logic with all Twitter API methods
├── models/
│   └── bot.js          # Example/reference Twit configuration and usage samples
├── assets/
│   ├── Audio/
│   │   └── anxious.mp3 # Notification sound played on successful actions
│   └── *.png           # Downloaded images (created at runtime)
├── node_modules/       # Installed dependencies
└── package-lock.json   # Dependency lock file
```

### Key Files

- **`app.js`**: The main entry point. Creates a `Main` class that wraps bot actions and sets up `setInterval` timers to run retweeting and image posting on a recurring schedule.
- **`src/Bot.js`**: Contains all bot functionality as methods on a `Bot` object, including:
  - `retweetWordFromDateByIds()` - Retweet tweets matching a word since a given date
  - `retweetFromWordFilter()` - Retweet tweets matching a keyword
  - `tweetText()` / `tweetInterval()` - Post text tweets
  - `getRealTimeTweetsByWord()` - Stream tweets in real time by keyword
  - `tweetUnsplashRandomImageFromWord()` - Fetch and post a random image from Unsplash
  - `tweetPexelRandomImageFromWord()` - Fetch and post a random image from Pexels
  - `downloadImage()` - Download an image from a URL to the local filesystem
  - `postMedia()` - Upload and post an image to Twitter
  - `getAccountCredentials()` - Verify and display account credentials

## Setup

### Prerequisites

- [Node.js](https://nodejs.org/) installed on your machine
- A Twitter Developer account with API keys (consumer key, consumer secret, access token, access token secret)
- (Optional) A [Pexels API](https://www.pexels.com/api/) key for image posting
- (Optional) An [Unsplash API](https://unsplash.com/developers) key for image posting

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/sergiman94/sergiman94Bot.git
   cd sergiman94Bot
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure your API credentials in `src/Bot.js` by updating the `Twit` configuration object with your own Twitter API keys:
   ```js
   var T = new Twit({
       consumer_key: 'YOUR_CONSUMER_KEY',
       consumer_secret: 'YOUR_CONSUMER_SECRET',
       access_token: 'YOUR_ACCESS_TOKEN',
       access_token_secret: 'YOUR_ACCESS_TOKEN_SECRET',
       timeout_ms: 60 * 1000,
       strictSSL: true,
   })
   ```

4. (Optional) Update the Pexels and Unsplash API keys in `src/Bot.js` if you want image posting functionality.

### Running the Bot

```bash
node app.js
```

The bot will start and execute the following scheduled actions:
| Action | Interval | Keyword Pattern |
|--------|----------|-----------------|
| Retweet | Every 5 minutes | Words starting with "alien" |
| Retweet | Every 8 minutes | Words starting with "game" |
| Retweet | Every 11 minutes | Words starting with "hack" |
| Post Pexels image | Every 15 minutes | Words starting with "minimal" |

## External APIs Used

- [Twitter API](https://developer.twitter.com/en/docs) - Core tweeting and retweeting functionality
- [Pexels API](https://www.pexels.com/api/documentation/) - Free high-quality stock photos
- [Unsplash API](https://unsplash.com/documentation) - Free high-quality images

## Author

Sergio Manrique ([@sergiman94](https://github.com/sergiman94))
