# Filler Word Counter

<img src="public/demo.png" alt="Filler Word Counter Demo" width="600"/>

A full-stack app I built to explore real-time speech processing and AI-based text analysis. It listens to your speech in real-time and detects filler words (um, uh, like, you know) using an embedding-based semantic similarity approach rather than simple string matching.

## What I Learned

- **Real-time speech-to-text**: Streaming audio to Deepgram via WebSocket connections for live transcription
- **Web Workers**: Offloading text embedding and analysis to a dedicated worker thread so the UI stays responsive
- **Semantic similarity for NLP**: Using the `gte-small` model via Transformers.js to classify words by meaning rather than exact match, which handles edge cases much better
- **LangSmith for evaluation**: Setting up tracing and evaluation pipelines to measure detection accuracy and iterate on the approach
- **Stripe integration**: Implementing subscription billing with webhooks for payment event handling
- **Firebase Auth + Firestore**: User authentication and NoSQL data modeling for analytics storage

## How the Detection Works

1. **Text Embedding**: Spoken words are converted into vector representations using the `gte-small` model (Transformers.js, runs client-side)
2. **Few-Shot Semantic Search**: Each word is compared against curated examples of filler vs. meaningful words using cosine similarity
3. **Confidence Scoring**: Each detection gets a confidence score to reduce false positives
4. **Web Worker Processing**: All analysis runs in a separate thread for smooth real-time performance

## Tech Stack

**Frontend**: Next.js 15 (App Router), TypeScript, Tailwind CSS, Recharts

**AI/ML**: Transformers.js, Deepgram Speech Recognition, LangSmith

**Backend**: Firebase (Auth + Firestore), Stripe (subscriptions + webhooks)

## Project Structure

```
filler-word-counter/
└── src/
    ├── app/               # Next.js App Router pages and API routes
    ├── components/
    │   ├── counter/       # Core speech analysis UI
    │   ├── landing/       # Landing page components
    │   ├── navigation/    # Navbar
    │   ├── pricing/       # Stripe payment flow
    │   └── providers/     # Context providers (Deepgram, mic, theme)
    └── lib/
        ├── firebase/      # Auth and Firestore setup
        ├── langsmith/     # Evaluation and tracing utilities
        ├── services/      # Filler word detection logic
        ├── speech/        # Speech processing utilities
        └── stripe/        # Stripe client and server helpers
```

## Getting Started

### Prerequisites

- Node.js 18+
- Firebase project
- Deepgram API key
- Stripe account (for payment features)

### Setup

```bash
npm install

# Configure environment
cp .env.example .env.local
# Fill in your API keys

npm run dev
```

## Future Ideas

- **CrisperWhisper**: Convert to Transformers.js for fully client-side speech recognition (no Deepgram dependency)
- **POS tagging**: Pre-filter with part-of-speech tagging to reduce processing overhead
- **Custom patterns**: Let users define their own filler word sets
- **Offline mode**: Enable processing without network dependency

---

Built by [Gabe Vazquez](https://www.linkedin.com/in/gabeavazquez/)
