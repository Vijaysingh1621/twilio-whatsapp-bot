# 🛡️ AI Fact-Checker WhatsApp Bot

<div align="center">

![Version](https://img.shields.io/badge/version-2.0.0-blue.svg)
![License](https://img.shields.io/badge/license-ISC-green.svg)
![Node](https://img.shields.io/badge/node-%3E%3D14.0.0-brightgreen.svg)

**An intelligent WhatsApp bot that fact-checks messages, URLs, images, and audio using advanced AI technologies.**

_Fighting misinformation, one message at a time._

[Features](#-features) • [Architecture](#-architecture) • [Setup](#-setup--installation) • [Usage](#-usage-examples) • [Contact](#-contact)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Usage Examples](#-usage-examples)
- [System Architecture](#-system-architecture)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Setup & Installation](#-setup--installation)
- [API Endpoints](#-api-endpoints)
- [How It Works](#-how-it-works)
- [Security Features](#-security-features)
- [Deployment](#-deployment)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)

---

## 🌟 Overview

The **AI Fact-Checker WhatsApp Bot** is a comprehensive misinformation detection system that leverages multiple AI services and APIs to verify content from various sources. The bot seamlessly integrates with WhatsApp through Twilio's Business API, providing real-time fact-checking capabilities for text, audio, images, and URLs.


## 🖼️ Usage Examples

### Instagram Post Analysis

![Instagram Analysis](./public/instagram.png)

**How it works**:

1. User sends Instagram URL
2. Custom API extracts post content using Supadata
3. Gemini API formats the content
4. Perplexity AI fact-checks the claims
5. Result sent back to user

### Lottery Scam Verification

![Lottery Scam](./public/lottery.png)

**Detection features**:

- URL reputation check
- Domain age analysis
- Scam pattern recognition
- Warning indicators

### Image Text Analysis (OCR)

![OCR Analysis](./public/ocr.png)

**Process**:

1. User uploads image with text
2. Google Vision API extracts text
3. Extracted text sent to Perplexity AI
4. Fake news analysis performed
5. Verification result returned

---

## 📱 How to Connect to WhatsApp

### Quick Start (3 Easy Steps)

#### Step 1: Add Bot Number

Add this WhatsApp number: **+1 (415) 523-8886**

#### Step 2: Join the Service

Send this activation code: **`join basket-subject`**

#### Step 3: Start Using!

Once connected, you can send:

- 📝 Text messages for fact-checking
- 🎤 Voice messages for audio analysis
- 📷 Images with text for OCR analysis
- 🔗 URLs (Instagram, YouTube, websites)

---

### Key Highlights

- ✅ **Multi-Format Support**: Text, Audio, Images, and URLs
- 🤖 **AI-Powered Analysis**: Advanced fact-checking with Perplexity AI
- 🌐 **Social Media Integration**: Instagram & YouTube content extraction
- 🔍 **OCR Technology**: Image text recognition via Google Cloud Vision
- 🎤 **Speech Recognition**: Audio transcription with Google Cloud Speech
- 📊 **Intelligent Scraping**: Custom API service with multiple scraper backends

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                          USER INTERACTION                            │
│                                                                       │
│  📱 WhatsApp User  ──────► 📤 Sends Message (Text/Audio/Image/URL)  │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       TWILIO WEBHOOK HANDLER                         │
│                                                                       │
│  🔔 Receives incoming message via Twilio WhatsApp API               │
│  🔍 Identifies message type (text/audio/image/URL)                  │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                 ┌───────────────┼───────────────┐
                 │               │               │
                 ▼               ▼               ▼
    ┌────────────────┐ ┌──────────────┐ ┌─────────────────┐
    │  🎤 AUDIO      │ │  📷 IMAGE    │ │  🔗 URL/TEXT    │
    │   PROCESSING   │ │  PROCESSING  │ │   PROCESSING    │
    └────────┬───────┘ └──────┬───────┘ └────────┬────────┘
             │                 │                   │
             ▼                 ▼                   ▼
    ┌─────────────────────────────────────────────────────┐
    │      GOOGLE CLOUD SERVICES                          │
    │                                                      │
    │  🗣️  Speech-to-Text API                            │
    │      • Transcribes audio messages                   │
    │      • Multi-language support (Hindi, English, etc) │
    │                                                      │
    │  👁️  Vision API (OCR)                              │
    │      • Extracts text from images                    │
    │      • Detects text in multiple languages           │
    └──────────────────────────┬──────────────────────────┘
                               │
                               ▼
    ┌──────────────────────────────────────────────────────┐
    │  🌐 INSTAGRAM & YOUTUBE CONTENT EXTRACTION           │
    │                                                       │
    │  Custom API Service (Deployed on Render)             │
    │  https://fact-check-service-api.onrender.com         │
    │                                                       │
    │  ┌─────────────────────────────────────────────┐    │
    │  │  📊 Multiple Scraper Integration            │    │
    │  │                                              │    │
    │  │  • Supadata API - Instagram/YouTube scraping│    │
    │  │  • Scraper API - Backup content extraction  │    │
    │  │  • Custom parsers for various platforms     │    │
    │  │                                              │    │
    │  │  Returns: Video transcripts, captions,      │    │
    │  │           post content, metadata            │    │
    │  └─────────────────────────────────────────────┘    │
    │                                                       │
    │  ┌─────────────────────────────────────────────┐    │
    │  │  ✨ Gemini API Integration                  │    │
    │  │                                              │    │
    │  │  • Content formatting and structuring       │    │
    │  │  • Enhanced readability                     │    │
    │  │  • Metadata enrichment                      │    │
    │  └─────────────────────────────────────────────┘    │
    └──────────────────────┬───────────────────────────────┘
                           │
                           ▼
    ┌──────────────────────────────────────────────────────┐
    │  🧠 AI FACT-CHECKING ENGINE                          │
    │                                                       │
    │  Perplexity AI (Sonar Model)                         │
    │  • Analyzes extracted/transcribed content            │
    │  • Cross-references with verified sources            │
    │  • Generates comprehensive fact-check report         │
    │  • Provides credibility ratings                      │
    │                                                       │
    │  Output Format:                                      │
    │  ✅ VERIFIED - Confirmed accurate                   │
    │  ❌ FALSE - Confirmed misinformation                │
    │  ⚠️ PARTIALLY TRUE - Mixed accuracy                 │
    │  ❓ UNVERIFIED - Insufficient information           │
    └──────────────────────┬───────────────────────────────┘
                           │
                           ▼
    ┌──────────────────────────────────────────────────────┐
    │  📝 RESPONSE FORMATTING                              │
    │                                                       │
    │  • Character limit optimization (1500 chars)         │
    │  • Clear status indicators                           │
    │  • Structured analysis with sources                  │
    │  • User-friendly language                            │
    └──────────────────────┬───────────────────────────────┘
                           │
                           ▼
    ┌──────────────────────────────────────────────────────┐
    │  📤 TWILIO RESPONSE HANDLER                          │
    │                                                       │
    │  Sends formatted fact-check result back to user      │
    │  via WhatsApp                                        │
    └──────────────────────┬───────────────────────────────┘
                           │
                           ▼
    ┌──────────────────────────────────────────────────────┐
    │  📱 USER RECEIVES FACT-CHECK RESULT                  │
    │                                                       │
    │  WhatsApp message with complete analysis             │
    └──────────────────────────────────────────────────────┘

                    DATA FLOW SUMMARY

    User Message → Twilio → Processing Layer → APIs/Services
         ↓
    Google Cloud (Audio/Image) + Custom Scraper API (URLs)
         ↓
    Perplexity AI (Fact-Checking Analysis)
         ↓
    Formatted Response → Twilio → User
```

---

## 🚀 Features

### Core Capabilities

#### 1. 📝 Text Message Fact-Checking

- Direct AI analysis of text claims
- Source citation and verification
- Multi-language input support

#### 2. 🎤 Audio Message Processing

- **Google Cloud Speech-to-Text Integration**
- Transcription of voice messages
- Support for 50+ languages including:
  - Hindi (hi-IN)
  - English (en-US)
  - Spanish (es-ES)
  - French (fr-FR)
  - And many more...
- Automatic language detection
- Audio format support: OGG, MP3, WAV

#### 3. 📷 Image Analysis & OCR

- **Google Cloud Vision API**
- Text extraction from images
- Fake news detection in screenshots
- Analysis of social media posts
- Meme fact-checking
- Support for multiple image formats

#### 4. 🔗 URL Content Extraction

##### Instagram & YouTube Integration

The bot uses a **custom API service deployed on Render** specifically designed for social media content extraction:

**API Endpoint**: `https://fact-check-service-api.onrender.com`

**Features**:

- **Multiple Scraper Backends**:

  - **Supadata API**: Primary scraper for Instagram posts/reels and YouTube videos
  - **Scraper API**: Fallback service for reliable content extraction
  - Custom parsers for different content types

- **Gemini API Integration**:
  - Content formatting and enhancement
  - Better readability and structure
  - Metadata enrichment
  - Intelligent content summarization

**Supported Platforms**:

- ✅ Instagram (Posts, Reels, Stories)
- ✅ YouTube (Videos, transcripts, captions)
- ✅ General web URLs
- ✅ News articles
- ✅ Blog posts

#### 5. 🛡️ Scam Detection

- URL reputation analysis
- Phishing link identification
- Lottery and financial scam detection
- Malicious website warnings

---

## 🏗️ Tech Stack

### Backend Framework

- **Node.js** (v14+) - Runtime environment
- **Express.js** (v5.1.0) - Web framework
- **JavaScript (ES6+)** - Modern JavaScript with module support

### AI & Machine Learning Services

#### Perplexity AI (Sonar Model)

- Advanced fact-checking engine
- Real-time information retrieval
- Source-backed verification
- Multi-domain knowledge base

#### Google Cloud Platform

1. **Speech-to-Text API**

   - Audio transcription
   - 50+ language support
   - High accuracy speech recognition

2. **Vision API**
   - Optical Character Recognition (OCR)
   - Text detection in images
   - Multi-language text extraction

#### Custom Scraper API (Render Deployment)

- **Supadata API**: Instagram and YouTube content scraping
- **Scraper API**: General web scraping with proxy rotation
- **Gemini API**: Content formatting and enhancement
- Deployed on Render for high availability
- RESTful API interface

### Communication & Integration

- **Twilio WhatsApp Business API** (v5.8.0)
  - Message sending/receiving
  - Media file handling
  - Webhook integration

### Utilities & Libraries

- **Axios** (v1.11.0) - HTTP client
- **Body-Parser** (v2.2.0) - Request parsing
- **dotenv** (v17.2.1) - Environment configuration
- **OpenAI SDK** (v5.15.0) - Perplexity AI integration

---


## 🛠️ Setup & Installation

### Prerequisites

1. **Node.js** (v14 or higher)

   ```bash
   node --version  # Check your version
   ```

2. **Google Cloud Platform Account**

   - Enable Speech-to-Text API
   - Enable Vision API
   - Create service account with API access
   - Download JSON credentials

3. **Twilio Account**

   - Sign up at [Twilio](https://www.twilio.com)
   - Get WhatsApp sandbox or approved number
   - Note your Account SID and Auth Token

4. **Perplexity AI API Key**
   - Sign up at [Perplexity AI](https://www.perplexity.ai)
   - Generate API key from dashboard

### Installation Steps

#### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/fact-check-bot.git
cd fact-check-bot
```

#### 2. Install Dependencies

```bash
npm install
```

#### 3. Set Up Google Cloud Credentials

**Option A: Using Environment Variable (Recommended)**

```bash
# Linux/Mac
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/your/service-account-key.json"

# Windows (PowerShell)
$env:GOOGLE_APPLICATION_CREDENTIALS="C:\path\to\your\service-account-key.json"

# Windows (CMD)
set GOOGLE_APPLICATION_CREDENTIALS=C:\path\to\your\service-account-key.json
```

**Option B: Using .env File**
Add to your `.env`:

```env
GOOGLE_PROJECT_ID=your-project-id
```

#### 4. Configure Environment Variables

Create a `.env` file in the project root:

```env
# Twilio Configuration
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=your_auth_token_here

# Perplexity AI
PERPLEXITY_API_KEY=pplx-xxxxxxxxxxxxxxxxxxxxxxxx

# Google Cloud (if not using GOOGLE_APPLICATION_CREDENTIALS)
GOOGLE_PROJECT_ID=your-gcp-project-id

# Server Configuration
PORT=3000
NODE_ENV=production

# Optional: Public URL for webhooks (ngrok or production URL)
PUBLIC_URL=https://your-domain.com
```

#### 5. Start the Server

**Development Mode**:

```bash
npm start
```

**With Logging**:

```bash
npm start | tee server.log
```

#### 6. Configure Twilio Webhook

1. Go to Twilio Console → WhatsApp → Sandbox Settings
2. Set webhook URL to: `https://your-domain.com/whatsapp`
3. Set HTTP Method to: `POST`
4. Save configuration

---

## 🔧 API Endpoints

### Main Webhook

```
POST /whatsapp
```

**Purpose**: Main endpoint for receiving WhatsApp messages from Twilio

**Request Body** (from Twilio):

- `From`: Sender's WhatsApp number
- `Body`: Message text
- `MediaUrl0`: URL of attached media (if any)
- `MediaContentType0`: MIME type of media

**Response**: TwiML XML response

---

### Test Endpoints

#### Health Check

```
GET /test
```

**Response**:

```json
{
  "status": "Server is working!",
  "timestamp": "2025-12-23T10:30:00.000Z"
}
```

#### Test Webhook

```
POST /test-webhook
```

**Purpose**: Test Twilio webhook integration
**Response**: Test TwiML message

#### Simple Test

```
POST /test-simple
```

**Purpose**: Simple message test
**Response**: Basic TwiML response

---

## 💡 How It Works

### Processing Pipeline

#### 1. **Message Reception**

```javascript
app.post("/whatsapp", async (req, res) => {
  // Receive message from Twilio
  const { From, Body, MediaUrl0, MediaContentType0 } = req.body;
});
```

#### 2. **Content Type Detection**

- Check for media attachments (audio/image)
- Check for URLs in text
- Process plain text messages

#### 3. **Content Extraction**

**For Audio Messages**:

```javascript
// Download audio from Twilio
const audioBuffer = await downloadMedia(MediaUrl0);

// Transcribe with Google Cloud Speech
const transcript = await transcribeAudio(audioBuffer, MediaContentType0);
```

**For Images**:

```javascript
// Download image
const imageBuffer = await downloadMedia(MediaUrl0);

// Extract text with Google Vision OCR
const extractedText = await extractTextFromImage(imageBuffer);
```

**For URLs**:

```javascript
// Extract URL from message
const url = extractURL(Body);

// Call custom scraper API
const content = await getTranscriptFromAPI(url);
```

#### 4. **AI Fact-Checking**

```javascript
// Send to Perplexity AI
const analysis = await openai.chat.completions.create({
  model: "sonar-pro",
  messages: [
    {
      role: "system",
      content: "You are a fact-checker...",
    },
    {
      role: "user",
      content: contentToCheck,
    },
  ],
});
```

#### 5. **Response Formatting**

- Limit to 1500 characters for WhatsApp
- Add status indicators (✅❌⚠️)
- Include sources and confidence level
- Format for readability

---

## 📊 Supported Input Types

### 1. Text Messages

**Input**: Plain text message
**Example**: "Is the earth flat?"
**Output**: Fact-check with sources

### 2. Audio Messages (Voice Notes)

**Supported Formats**:

- OGG (WhatsApp default)
- MP3
- WAV
- FLAC

**Supported Languages**:

- Hindi (hi-IN)
- English (en-US, en-GB)
- Spanish (es-ES, es-MX)
- French (fr-FR)
- German (de-DE)
- And 40+ more...

### 3. Images

**Supported Formats**:

- JPEG/JPG
- PNG
- WEBP
- BMP

**Use Cases**:

- Screenshots of social media posts
- News article images
- Memes with text
- Infographics

### 4. URLs

**Supported Platforms**:

#### Instagram

- Posts: `https://www.instagram.com/p/[post-id]/`
- Reels: `https://www.instagram.com/reel/[reel-id]/`
- Stories: `https://www.instagram.com/stories/[username]/`

#### YouTube

- Videos: `https://www.youtube.com/watch?v=[video-id]`
- Shorts: `https://www.youtube.com/shorts/[short-id]`

#### General Web

- News articles
- Blog posts
- Any webpage with content

---

## 🔒 Security Features

### Input Validation

- URL sanitization
- File type verification
- Size limit enforcement
- Malicious content filtering

### API Security

- Authentication for all external API calls
- Rate limiting to prevent abuse
- Request timeout handling
- Error logging without exposing sensitive data

### Privacy Protection

- No storage of user messages
- Real-time processing only
- No conversation history retained
- Secure credential management

### Error Handling

```javascript
try {
  // Process message
} catch (error) {
  console.error("Error:", error);
  // Send user-friendly error message
  // Never expose internal errors to users
}
```

---

## 🚀 Deployment

### Local Development with ngrok

#### 1. Install ngrok

```bash
npm install -g ngrok
```

#### 2. Start Your Server

```bash
npm start
```

#### 3. Expose Local Server

```bash
ngrok http 3000
```

#### 4. Configure Twilio

Use the ngrok HTTPS URL in your Twilio webhook:

```
https://abc123.ngrok.io/whatsapp
```

---

### Production Deployment Options

#### Option 1: Render (Recommended)

```bash
# Connect your GitHub repo to Render
# Set environment variables in Render dashboard
# Deploy automatically on git push
```

**Render Configuration**:

- Build Command: `npm install`
- Start Command: `npm start`
- Add all environment variables from .env

#### Option 2: Heroku

```bash
# Install Heroku CLI
heroku login
heroku create your-app-name

# Set environment variables
heroku config:set TWILIO_ACCOUNT_SID=ACxxxxx
heroku config:set TWILIO_AUTH_TOKEN=xxxxx
heroku config:set PERPLEXITY_API_KEY=pplx-xxxxx

# For Google Cloud credentials
heroku config:set GOOGLE_APPLICATION_CREDENTIALS="$(cat path/to/key.json)"

# Deploy
git push heroku main
```

#### Option 3: Google Cloud Run (with Docker)

```dockerfile
# Use provided Dockerfile
docker build -t fact-checker .
docker run -p 3000:3000 fact-checker
```

Deploy to Cloud Run:

```bash
gcloud run deploy fact-checker \
  --source . \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated
```

#### Option 4: Railway

1. Connect GitHub repository
2. Add environment variables
3. Deploy automatically

#### Option 5: AWS EC2

```bash
# SSH into EC2 instance
ssh -i your-key.pem ubuntu@your-ip

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Clone and setup
git clone your-repo
cd fact-check-bot
npm install

# Use PM2 for process management
npm install -g pm2
pm2 start index.js --name fact-checker
pm2 startup
pm2 save
```

---

## 📈 Monitoring & Logging

### Console Logging

The bot provides comprehensive logging:

```
✅ Successful operations
❌ Errors and failures
📡 API calls and responses
🔄 Processing status
📤 Message delivery
⏰ Timeout warnings
```

### Key Log Messages

```javascript
console.log("Starting fact-check bot...");
console.log("OpenAI client initialized");
console.log("Google Cloud clients initialized");
console.log("🔄 Calling fact-check API for URL:", url);
console.log("✅ API Response - Transcript:", transcript);
```

### Performance Metrics

- Track response times
- Monitor API usage
- Log error rates
- Track user engagement

---

## 🤝 Contributing

We welcome contributions! Here's how you can help:

### Contribution Guidelines

1. **Fork the Repository**

   ```bash
   git clone https://github.com/yourusername/fact-check-bot.git
   ```

2. **Create a Feature Branch**

   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make Your Changes**

   - Write clean, documented code
   - Follow existing code style
   - Add comments where necessary

4. **Test Your Changes**

   - Test all affected functionality
   - Ensure no breaking changes

5. **Commit Your Changes**

   ```bash
   git add .
   git commit -m "Add: Description of your changes"
   ```

6. **Push to Your Fork**

   ```bash
   git push origin feature/your-feature-name
   ```

7. **Submit a Pull Request**
   - Describe your changes clearly
   - Reference any related issues
   - Wait for review

### Areas for Contribution

- 🐛 Bug fixes
- ✨ New features
- 📝 Documentation improvements
- 🎨 UI/UX enhancements
- 🌍 Language support
- 🧪 Test coverage

---

## 🔄 Changelog

### Version 2.0.0 (Current)

- ✅ Custom scraper API integration
- ✅ Gemini API for content formatting
- ✅ Multi-scraper support (Supadata, Scraper API)
- ✅ Enhanced Instagram and YouTube support
- ✅ Improved error handling
- ✅ Better response formatting

### Version 1.0.0

- Initial release
- Basic fact-checking functionality
- Twilio WhatsApp integration
- Google Cloud APIs integration

---

## 📄 License

This project is licensed under the **ISC License**.

```
ISC License

Copyright (c) 2025 Vijay Singh

Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted, provided that the above
copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.
```

---

## 🆘 Support & Resources

### Documentation

- 📖 [Complete API Documentation](https://github.com/yourusername/fact-check-bot/wiki)
- 🎥 [Video Tutorials](https://youtube.com/playlist)
- 💡 [FAQ](https://github.com/yourusername/fact-check-bot/wiki/FAQ)

### Community

- 💬 [Discord Server](https://discord.gg/your-invite)
- 🐦 [Twitter](https://twitter.com/yourhandle)
- 📧 [Mailing List](https://groups.google.com/yourgroup)

### Issue Reporting

Found a bug? Have a feature request?

- 🐛 [Report Bug](https://github.com/yourusername/fact-check-bot/issues/new?template=bug_report.md)
- 💡 [Request Feature](https://github.com/yourusername/fact-check-bot/issues/new?template=feature_request.md)

---

## 🙏 Acknowledgments

This project wouldn't be possible without these amazing services and technologies:

### Core Services

- **[Google Cloud Platform](https://cloud.google.com)** - Speech-to-Text & Vision APIs
- **[Perplexity AI](https://www.perplexity.ai)** - Advanced fact-checking engine
- **[Twilio](https://www.twilio.com)** - WhatsApp Business API integration

### Scraping & Data Services

- **[Supadata API](https://supadata.ai)** - Instagram & YouTube content extraction
- **[Scraper API](https://www.scraperapi.com)** - Reliable web scraping infrastructure
- **[Google Gemini API](https://ai.google.dev)** - Content formatting and enhancement

### Deployment & Infrastructure

- **[Render](https://render.com)** - Hosting for scraper API service
- **[ngrok](https://ngrok.com)** - Local development tunneling

### Open Source Libraries

- **[Node.js](https://nodejs.org)** - JavaScript runtime
- **[Express.js](https://expressjs.com)** - Web framework
- **[Axios](https://axios-http.com)** - HTTP client

---

## 📞 Contact

### Author

**Vijay Singh**

- 📧 Email: [itisvijaysingh@gmail.com](mailto:itisvijaysingh@gmail.com)
- 💼 GitHub: [@yourusername](https://github.com/yourusername)
- 🔗 LinkedIn: [your-linkedin](https://linkedin.com/in/your-profile)
- 🐦 Twitter: [@yourhandle](https://twitter.com/yourhandle)

### Project Links

- 🏠 Homepage: [https://github.com/yourusername/fact-check-bot](https://github.com/yourusername/fact-check-bot)
- 📖 Documentation: [Wiki](https://github.com/yourusername/fact-check-bot/wiki)
- 🐛 Issues: [Issue Tracker](https://github.com/yourusername/fact-check-bot/issues)
- 📦 Releases: [Changelog](https://github.com/yourusername/fact-check-bot/releases)

---

## 🌟 Star History

If you find this project useful, please consider giving it a ⭐️ on GitHub!

[![Star History Chart](https://api.star-history.com/svg?repos=yourusername/fact-check-bot&type=Date)](https://star-history.com/#yourusername/fact-check-bot&Date)

---

## 📊 Project Stats

![GitHub stars](https://img.shields.io/github/stars/yourusername/fact-check-bot?style=social)
![GitHub forks](https://img.shields.io/github/forks/yourusername/fact-check-bot?style=social)
![GitHub issues](https://img.shields.io/github/issues/yourusername/fact-check-bot)
![GitHub pull requests](https://img.shields.io/github/issues-pr/yourusername/fact-check-bot)
![GitHub last commit](https://img.shields.io/github/last-commit/yourusername/fact-check-bot)

---

<div align="center">

**Made with ❤️ by [Vijay Singh](https://github.com/yourusername)**

_Fighting misinformation, one message at a time._

[⬆ Back to Top](#️-ai-fact-checker-whatsapp-bot)

</div>
