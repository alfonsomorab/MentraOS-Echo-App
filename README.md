# MentraOS Echo App

This app is designed to reproduce the echo cancellation issue described in [GitHub Issue #1036](https://github.com/Mentra-Community/MentraOS/issues/1036). It demonstrates the echo problem by taking transcribed speech and playing it back through the `.speak()` method, which should trigger echo loops if echo cancellation isn't working properly.

**Echo Test Functionality:**
- Captures speech via MentraOS transcription 
- Automatically plays back final transcripts using `session.audio.speak()`
- Tests for audio echo loops in the TTS → microphone → STT chain
- Provides visual feedback on glasses and console logging

This is a backend-only MentraOS app built with the `@mentra/sdk`. It runs as a server that handles MentraOS sessions and transcription events.

## Prerequisites

- Node.js 18+ and Bun installed
- MentraOS installed on your phone
- An MentraOS Developer Console account

## Quick Start

### 1. Setup Your Repo

1. Clone this repository locally: `git clone <repo-url>`

### 2. Set Up Environment

1. [Install bun](https://bun.sh/docs/installation)

2. cd into your repo, then type `bun install`

3. Create a `.env` file by copying the example:

  ```bash
  cp .env.example .env
  ```

  Edit `.env` with your app details:

  ```env
  PORT=3000
  PACKAGE_NAME=org.yourname.appname
  MENTRAOS_API_KEY=your_api_key_from_console
  ```

### 3. Register Your App

1. Go to [console.mentra.glass](https://console.mentra.glass/)
2. Click "Create App"
3. Set your package name (must match `.env`)
4. Enter your public URL (later, update this to your ngrok URL)
5. Add the MICROPHONE permission (required for transcriptions)
6. Copy the API key to your `.env` file

### 4. Run the Echo Test App

For development with hot reload:

```bash
bun run dev
```

For production:

```bash
bun run start
```

**Echo Testing:**
- Open the app from MentraOS manager app
- Speak into your connected device
- The app will automatically play back your words through `.speak()`
- Listen for potential echo/feedback loops
- Check console logs and glasses display for test status

### 5. Expose with ngrok

```bash
ngrok http --url=<YOUR_NGROK_URL> 3000
```

## Architecture

```
┌─────────────────────┐
│   MentraOS Manager  │
│        App          │
└──────────┬──────────┘
           │ Opens app session
           ▼
┌─────────────────────┐
│   Backend Server    │
│    (@mentra/sdk)    │
└──────────┬──────────┘
           │ Receives transcriptions & plays audio
           ▼
┌─────────────────────┐
│   MentraOS Session  │
│   (Smart Glasses)   │
└─────────────────────┘
```

## How It Works

### Echo Test Implementation

1. **Speech Capture**: MentraOS glasses capture audio and send to cloud for transcription
2. **Text Playback**: Final transcripts are automatically sent to `session.audio.speak()` 
3. **Echo Loop Detection**: If echo cancellation fails, the played audio gets re-captured by microphone
4. **Visual Feedback**: Glasses display shows "You said: [text]" when playing back
5. **Error Handling**: Console logs and display show audio playback failures

### Backend (Express + MentraOS SDK)

1. **Session Management**: Handles MentraOS sessions when users activate the app
2. **Echo Test Logic**: Routes transcriptions to `.speak()` method for echo testing
3. **Visual Display**: Shows transcribed text on glasses using `session.layouts.showTextWall()`
4. **Event Handling**: Listens for transcription, button press, and battery events

## Project Structure

```
MentraOS-Echo-App/
├── src/
│   └── index.ts              # Main backend server and app logic
├── .env.example              # Environment variables template
├── package.json              # Dependencies and scripts
├── tsconfig.json             # TypeScript config
└── README.md                 # This file
```

## Key Components

### Main Server Class (`ExampleMentraOSApp`)

Extends `AppServer` from `@mentra/sdk` and handles all app functionality:

```typescript
class ExampleMentraOSApp extends AppServer {
  protected async onSession(session: AppSession, sessionId: string, userId: string): Promise<void> {
    // Show welcome message
    session.layouts.showTextWall("Example App is ready!");

    // Handle transcriptions and echo test
    session.events.onTranscription(async (data) => {
      if (data.isFinal && data.text.trim().length > 0) {
        // Echo the transcribed text back through speak()
        await session.audio.speak(data.text, { volume: 0.8 });
      }
    });
  }
}
```

## Development Tips

1. **Hot Reload**: Use `bun run dev` for development with hot reloading
2. **Debugging**: Check both console output and glasses display for feedback
3. **Testing**: Test through the MentraOS manager app for proper session handling

## Common Issues

### App Not Loading
- Ensure your app URL in the Developer Console matches your ngrok URL
- Check that the server is running and accessible
- Verify your API key and package name are correct in `.env`

### No Transcripts Appearing
- Verify MICROPHONE permission is enabled in Developer Console
- Ensure you're speaking clearly near the device
- Check console logs for transcription events

### Echo Test Issues
- **No Audio Playback**: Check console for "Echo Test: Failed to play audio" messages
- **No Echo Detected**: This might indicate echo cancellation is working properly
- **Overwhelming Echo**: If feedback gets too loud, the app uses 0.8 volume to moderate it
- **Error Messages**: Check both console output and glasses display for error details


## Resources

- [Echo Cancellation Issue #1036](https://github.com/Mentra-Community/MentraOS/issues/1036)
- [MentraOS SDK Documentation](https://docs.mentra.glass/reference)
- [MentraOS Docs](https://docs.mentra.glass)
- [MentraOS Display Example App](https://github.com/Mentra-Community/MentraOS-Display-Example-App) (template used)
- [Discord Community](https://discord.gg/5ukNvkEAqT)