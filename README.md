# AI Demo - Gemini Joke Generator

A mobile app developed for my Mobile Software Development class that demonstrates practical implementation of AI/ML in Android applications using Google's Gemini API.

## Project Description

This Android application showcases how to integrate Google's generative AI (Gemini) into a mobile app to generate jokes and funny responses. Users can interact with the AI through text prompts or by capturing images with their device camera, and the app will generate AI-powered responses based on the input.

## Features

- **Text-based AI Generation**: Send text prompts to Gemini and receive AI-generated responses
- **Image-based AI Generation**: Capture photos using the device camera and ask the AI to tell jokes about the image
- **Camera Integration**: Take pictures using the device's built-in camera to use as input for AI analysis
- **Real-time Feedback**: Shows generation status and handles errors gracefully
- **Permission Management**: Handles camera permissions with user-friendly prompts

## Tech Stack

### Architecture & UI
- **Jetpack Compose**: Modern declarative UI framework for Android
- **MVVM Architecture**: ViewModel pattern for state management
- **Material Design 3**: Latest Material Design components

### AI & APIs
- **Gemini 2.0 Flash(Google Generative AI)**: Fast and efficient generative model for natural language and vision tasks

### Key Libraries
- **androidx.lifecycle**: ViewModel and LiveData for lifecycle-aware components
- **androidx.navigation**: Navigation between screens (prepared for future expansion)
- **coil**: Image loading and caching library
- **accompanist-permissions**: Simplified permissions API wrapper

### Build System
- **Gradle 8.9.1**: Build automation
- **Kotlin 2.0.21**: Modern JVM language with coroutine support

## Requirements

### Minimum & Target SDK
- **Minimum SDK**: 24 (Android 7.0)
- **Target SDK**: 35 (Android 15)
- **Compile SDK**: 35

### Device Permissions
- `android.permission.INTERNET` - Required for API calls to Gemini
- `android.permission.CAMERA` - Required for capturing images

## Getting Started

### Prerequisites
- Android Studio (latest version recommended)
- Android SDK 35
- Gemini API key

### Setup Instructions

1. **Clone the Repository**
   ```bash
   git clone <repository-url>
   cd AIDemo
   ```

2. **Open in Android Studio**
   - Open Android Studio
   - Select "Open an existing Android Studio project"
   - Navigate to the AIDemo directory

3. **Configure API Key (safe for git)**
    - Copy `local.properties.example` to `local.properties`
    - Add your Gemini key to `local.properties`:
       ```properties
       GEMINI_API_KEY=YOUR_GEMINI_API_KEY_HERE
       ```
    - The app reads this value from `local.properties` via Gradle and exposes it through `BuildConfig.GEMINI_API_KEY`.
    - `local.properties` is already gitignored, so your key is not pushed to the repository.

4. **Build and Run**
   - Click **Run** or use `Shift + F10` (Windows) / `Control + R` (Mac)
   - Select an Android device or emulator to deploy

## Usage

1. **Request Permissions**: On first launch, grant camera permissions when prompted
2. **Text Generation**: 
   - Enter a prompt in the text field (default: "Tell me a joke")
   - Tap "Generate" to send the prompt to Gemini
   - The AI response will appear below
3. **Image Generation**:
   - Tap "Launch camera" to capture a photo
   - Enter a prompt (e.g., "Tell me a joke about this image")
   - Tap "Generate with Image" to send both the image and prompt to the AI

## Project Structure

```
AIDemo/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/com/example/aidemo/
│   │       │   ├── MainActivity.kt              # Entry point
│   │       │   ├── ComposeFileProvider.kt       # File provider for images
│   │       │   └── ui/
│   │       │       ├── screen/
│   │       │       │   ├── GenAIScreen.kt       # Main UI composable
│   │       │       │   └── GenAIViewModel.kt    # ViewModel with AI logic
│   │       │       └── theme/
│   │       │           ├── Color.kt
│   │       │           ├── Theme.kt
│   │       │           └── Type.kt
│   │       ├── res/                            # Resources
│   │       └── AndroidManifest.xml
│   └── build.gradle.kts                        # Module-level build config
├── gradle/
│   └── libs.versions.toml                      # Dependency versions
├── build.gradle.kts                            # Project-level build config
└── settings.gradle.kts
```

## AI Implementation Details

### Model Configuration
- **Model**: Gemini 2.0 Flash
- **Temperature**: 0.7 (balanced creativity and consistency)
- **Top P**: 0.9 (nucleus sampling)
- **Top K**: 32 (limits diversity)
- **Max Output Tokens**: 4096

### Safety Settings
- Blocks dangerous content at MEDIUM_AND_ABOVE threshold
- Promotes responsible AI usage

### Capabilities
- **Text-only prompts**: Generate jokes and responses from text input
- **Vision**: Analyze images and generate contextual responses
- **Single-turn conversations**: Each prompt is independent (no conversation history)

## Key Components

### GenAIViewModel
Manages AI generation logic with two main functions:
- `generateStory()`: Text-only generation
- `generateContentWithPromptAndImage()`: Vision + text generation

### GenAIScreen
Composable UI that handles:
- Permission requests and management
- Camera launcher for photo capture
- Text input for prompts
- Display of AI-generated responses

### MainActivity
Entry point that sets up the Scaffold and applies the app theme.

## Important Notes

- **API Key Security**: The app reads the key from local `local.properties` (not committed to git). For production, use a backend proxy/service so keys are never shipped in the client app.
- **Error Handling**: The app catches exceptions and displays error messages to the user
- **Permission Handling**: Uses Accompanist permissions library for simplified permission management

## Learning Outcomes

This project demonstrates:
- Integration of third-party AI APIs in Android apps
- Handling images and camera input in Kotlin
- Coroutine usage for async operations
- Jetpack Compose for modern Android UI development
- Permission management best practices
- MVVM architecture pattern

## Resources

- [Google Generative AI SDK](https://ai.google.dev/tutorials/kotlin_quickstart)
- [Jetpack Compose Documentation](https://developer.android.com/compose)
- [Android Permissions Guide](https://developer.android.com/guide/topics/permissions/overview)
- [Gemini API Documentation](https://ai.google.dev/docs)

## License

This project is part of the Mobile Software Development class curriculum.

## Author

Jason Lin

---

**Note**: Never commit `local.properties` or real API keys. Share `local.properties.example` with placeholders only.
