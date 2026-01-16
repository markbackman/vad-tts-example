# VAD / STT example

Here’s how it works:

- Speech input is detected by VAD. Once the VAD detects a user has stopped speaking (set to 0.8sec of silence, but you can modify), it pushes a `VADUserStoppedSpeakingFrame`.
- There’s a custom `FrameProcessor` that looks for that frame. When received, it pushes a `TTSSpeakFrame`, which is a way to directly tell the TTS what to say. In my example, it just says one thing, but you can get as complicated as you’d like.
- Then, the TTS service handles the `TTSSpeakFrame` and uses it to generate audio.

### Prerequisites

#### Environment

- Python 3.10 or later
- [uv](https://docs.astral.sh/uv/getting-started/installation/) package manager installed

#### AI Service API keys

You'll need API keys from three services:

- [Cartesia](https://play.cartesia.ai/sign-up) for Text-to-Speech

### Setup

Navigate to the quickstart directory and set up your environment.

1. Install dependencies:

   ```bash
   uv sync
   ```

2. Configure your API keys:

   Create a `.env` file:

   ```bash
   cp env.example .env
   ```

   Then, add your API keys:

   ```ini
   CARTESIA_API_KEY=your_cartesia_api_key
   DAILY_API_KEY=your_daily_api_key
   ```

   > Tip: Optionally, add `DAILY_SAMPLE_ROOM_URL` to join the same Daily room. Without this, a new room will be created programmatically, which you can find in your console where you run the bot code.

### Run your bot locally

The bot can be run with two different transports:

- Daily WebRTC
- SmallWebRTC: An open source P2P WebRTC transport

1. Using Daily:

   ```bash
   uv run bot.py -t daily
   ```

   You'll see the Daily URL created in the console.

2. Using SmallWebRTC:

   ```bash
   uv run bot.py
   ```

   **Open http://localhost:7860 in your browser** and click `Connect` to start talking to your bot.

> 💡 First run note: The initial startup may take ~20 seconds as Pipecat downloads required models and imports.
