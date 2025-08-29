# JarvisAssistant (macOS)

An LLM-powered macOS assistant with a secure action-execution pipeline, local voice chat, and a holographic Jarvis-style UI icon. Built with SwiftUI and Swift Concurrency.

## Key Features

- Agent Orchestration
  - Task queue with Chat and Action task types, lifecycle management (pending → processing → completed/failed), and robust error handling.
  - Action plan security validation and guarded execution through macOS accessibility APIs.
  - See: Agent logic in `Agent/AgentOrchestrator.swift`.

- LLM Integration
  - Pluggable LLM service with optional local model support via Ollama.
  - See: `LLM/LLMService.swift` and `LLM/OllamaClient/`.

- Voice Chat (Local, Private)
  - On-device speech recognition and menu bar integration for push-to-talk style interaction.
  - See: `Services/SpeechRecognitionService.swift` and UI bindings in `App/MenuBar/`.

- System Health & Telemetry
  - Lightweight system health monitor and app-wide state via `AppState`.
  - See: `Services/SystemHealthService.swift` and `App/AppState.swift`.

- Logging (Jarvis-like live logs)
  - Centralized log pipeline that publishes log updates for immediate UI consumption.
  - See: `Services/LogService.swift` and subscription in `App/AppState.swift`.

- Holographic Jarvis Icon
  - A SwiftUI-rendered, animated holographic logo with iridescent rotating rim, shimmer sweep, and activity pulse.
  - See: `App/Views/JarvisIcon.swift` and `preview/holographic_icon.svg` for a standalone SVG preview.

## Project Structure

```
JarvisAssistant/
├── Agent/                 # Orchestrator, tasks, executors
├── App/                   # SwiftUI app, views, state, menu bar
├── Assets.xcassets/       # App assets & icon set
├── LLM/                   # LLM service, prompts, Ollama client
├── Memory/                # DB and keychain
├── Modules/               # Optional feature modules (Calendar, Music, etc.)
├── Perception/            # Screen capture, OCR, UI element utilities
├── Security/              # Permissions, safety checks, kill switch
├── Services/              # LogService, SpeechRecognitionService, SystemHealth
└── preview/               # Standalone SVG preview of the Jarvis icon
```

## Requirements

- macOS (Ventura or later recommended)
- Xcode (recent version with Swift 5.9+ and SwiftUI)
- Optional: Ollama for local LLMs (if you choose to run models locally)

## Getting Started

1. Open the project
   - Open `JarvisAssistant.xcodeproj` in Xcode.
2. Resolve packages
   - Xcode will fetch Swift Package Manager dependencies (e.g., SQLite.swift).
3. Configure signing
   - Select your Team in the project Signing & Capabilities if building for distribution.
4. Build & run
   - Choose the JarvisAssistant scheme and run. A menu bar item will appear.

## Using the App

- Menu Bar
  - Click the menu bar item to open the popover UI (chat input, status, voice toggle).
- Voice Chat
  - Toggle the microphone in the UI to start/stop on-device speech recognition.
- Chat & Actions
  - Type or speak queries. The agent may plan and execute actions (guarded by security checks).

## Holographic Icon

- SwiftUI component: `JarvisIcon(isActive: Bool, size: CGFloat)`
  - `isActive` animates the pulsing ring and shimmer.
  - `size` controls the rendered diameter in points.
- Where it appears
  - Integrated in menu bar popover header and main window header/chat bubbles.
- Preview the standalone SVG
  - Open `preview/holographic_icon.svg` in a browser or an SVG viewer.

## Logging

- Log pipeline publishes entries you can bind to in UI
  - Access via `AppState.shared.logs` or subscribe directly to `LogService.shared.$logs`.
- Intended for real-time feedback similar to a "Jarvis console".

## Local LLMs (Optional)

- If you want local inference, configure the Ollama service and ensure a compatible model is available.
- Endpoint and model configuration can be adjusted in LLM-related code (`LLMService` / `OllamaClient`).

## Testing

- Unit/UI tests live under `JarvisAssistantTests/` and `JarvisAssistantUITests/`.
- Run tests from Xcode’s Test navigator or the Product → Test menu.

## Security Notes

- The app requests required permissions (accessibility, microphone) at runtime.
- Actions are validated by a security service before execution. Review and extend checks in `Security/`.
- Do not hardcode API keys or secrets in source control.

## License

Specify your license here. If closed source, retain all rights and usage restrictions.
