# milc AI: Advanced Screenshot Translator & Voice Command System

milc AI is a powerful desktop application that combines intelligent screenshot translation with advanced voice command capabilities on macOS. Built with Electron, it leverages multiple AI services including Google Cloud Vision, Translation APIs, and OpenAI to provide a comprehensive productivity experience for developers, designers, and anyone working with multilingual content.

This application goes beyond simple translation tools by offering real-time voice transcription, AI-powered text processing, intelligent template management, and seamless auto-paste functionality - all integrated into a modern, user-friendly interface.

## 🎯 Version 2.0.0 Features

### 🎤 Voice Command System
- **Real-time Voice Transcription**: Stream audio processing with intelligent voice activity detection
- **Multi-language Support**: Currently supports English and Japanese Voice Command
- **AI-Powered Processing**: Direct integration with OpenAI models (GPT-3.5, GPT-4, GPT-4o-mini)
- **Smart Template Selection**: AI automatically chooses and applies appropriate templates
- **Auto-paste Functionality**: Seamlessly paste results into any active application
- **Dynamic Window Targeting**: Intelligent detection of target applications for pasting

### 🤖 AI Integration
- **Multiple AI Models**: Support for GPT-3.5 Turbo, GPT-4, and GPT-4o-mini (default)
- **Template Management**: Create, edit, and organize reusable text templates
- **Intelligent Processing**: AI decides whether to use templates or process content directly
- **Clipboard Integration**: Use copied text as context for AI processing
- **Custom Prompts**: Configurable AI prompts for different use cases

### 🔐 Comprehensive Permission System
- **Upfront Permission Requests**: Automatic permission checking for voice and capture features
- **Microphone Access**: Required for voice transcription functionality
- **Screen Recording**: Required for screenshot capture features
- **Accessibility Permissions**: Optional but recommended for auto-paste functionality
- **User-Friendly Dialogs**: Clear explanations and direct links to System Preferences

### 📸 Advanced Screenshot Translation
- **Intelligent Text Replacement**: Seamless background sampling and text overlay
- **Interactive Capture Window**: Movable, resizable "Lup" window for precise captures
- **Screenshot Gallery**: Persistent on-screen gallery of recent captures
- **Dedicated Image Viewer**: Beautiful, frameless viewer for screenshot review
- **Multi-step Processing**: Clear feedback during extraction, translation, and image creation

### ⚡ Global Shortcuts & Productivity
- **Customizable Shortcuts**: User-configurable keyboard shortcuts for all features
- **Quick Voice Access**: Instant voice command overlay activation
- **Drag & Drop Support**: Enhanced window management and interaction
- **Modern UI**: Complete redesign with improved themes and user experience

## App Showcase

Below is a showcase of the milc AI interface and workflow.

**Main Application Window**
*The clean and modern interface with comprehensive feature access.*
![Main application window of milc AI](assets/screenshots/main-app.png)

**Interactive Capture Window**
*The "Lup" window allows you to precisely position and resize your capture area.*
![The interactive 'Lup' capture window](assets/screenshots/lup-capture.png)

**Live Translation Result**
*The translated text is displayed directly within the Lup after capture.*
![The translated text result shown in the Lup window](assets/screenshots/lup-result.png)

**Translation History**
*Access and manage all your previous translations in a comprehensive history view with search and organization features.*
![Translation history interface showing past translations](assets/screenshots/history-app.png)

**Template Management**
*Create, organize, and manage reusable text templates for common tasks with AI-powered selection and processing.*
![Template management interface with creation and organization tools](assets/screenshots/template-app.png)

**Global Shortcuts Configuration**
*Customize keyboard shortcuts for all features including voice commands, capture, templates, and more for enhanced productivity.*
![Global shortcuts configuration panel with customizable key bindings](assets/screenshots/shortcut-app.png)

**Screenshot Gallery**
*Your recent captures are always available in the persistent on-screen gallery.*
![The screenshot gallery feature](assets/screenshots/screenhot-gallery.png)

## 🚀 Quick Start

### Prerequisites
- macOS 10.14 or later
- Microphone access (for voice features)
- Screen recording permission (for capture features)
- Internet connection (for AI and translation services)

### Installation
1. Download the latest `.dmg` installer from releases
2. Mount the DMG and drag milc AI to Applications
3. Launch the app and grant required permissions when prompted
4. Configure your API keys (OpenAI and Google Cloud) in settings

### First Run Setup
1. **Permission Setup**: Grant microphone and screen recording permissions when prompted
2. **API Configuration**: Add your OpenAI API key for voice AI features
3. **Google Cloud Setup**: Configure Google Cloud credentials for translation (see detailed setup below)
4. **Customize Shortcuts**: Set up global keyboard shortcuts in the settings

## 🔧 API Setup

### OpenAI API Setup (Required for Voice Features)

1. **Get OpenAI API Key**:
   - Visit [OpenAI API](https://platform.openai.com/api-keys)
   - Create a new API key
   - Copy the key for use in the app

2. **Configure in App**:
   - Open milc AI settings
   - Navigate to AI Model settings
   - Paste your API key
   - Select your preferred model (GPT-4o-mini recommended)

### Google Cloud API Setup (Required for Translation Features)

#### Step 1: Create a Google Cloud Project
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Click "Create Project" or select an existing project
3. Give your project a name (e.g., "milc AI") and click "Create"

#### Step 2: Enable Required APIs
1. In the Google Cloud Console, go to "APIs & Services" > "Library"
2. Search for and enable these APIs:
   - **Cloud Vision API** (for text extraction from images)
   - **Cloud Translation API** (for translating text)

#### Step 3: Create Service Account Credentials
1. Go to "APIs & Services" > "Credentials"
2. Click "Create Credentials" > "Service Account"
3. Fill in the service account details (e.g., name: `milc-ai-service`)
4. Click "Create and Continue". Grant these roles:
   - `Cloud Vision API Service Agent`
   - `Cloud Translation API Service Agent`
5. Click "Continue" then "Done"

#### Step 4: Download the JSON Key File
1. In the "Credentials" page, click on your new service account's email
2. Go to the "Keys" tab, click "Add Key" > "Create New Key"
3. Choose "JSON" format and click "Create". A JSON file will be downloaded

#### Step 5: Setup the Credentials in the App
1. Create a `credentials` folder in your project root
2. Copy the downloaded JSON file into the `credentials` folder and **rename it to `google-cloud-key.json`**
3. The app will automatically detect and use this file upon restart

## 💻 Development

### Installation
```bash
git clone <repository-url>
cd ELECTRON-MILCAI-APP
npm install
```

### Development Commands
- **Run in Development Mode**: `npm run dev`
- **Build for Production**: `npm run build`
- **Build macOS Installer**: `npm run build:mac`
- **Start Production App**: `npm start`

### Project Structure
```
ELECTRON-MILCAI-APP/
├── src/
│   ├── main/
│   │   ├── main.js                    # Main Electron process
│   │   ├── preload.js                 # Preload script for security
│   │   └── services/
│   │       ├── openaiService.js       # OpenAI API integration
│   │       ├── storeService.js        # Settings and data management
│   │       ├── visionService.js       # Google Cloud Vision
│   │       ├── translationService.js  # Google Translation
│   │       └── screenshotService.js   # Screenshot capture
│   └── renderer/
│       ├── index.html                 # Main application window
│       ├── voice-overlay.html         # Voice command interface
│       ├── styles/                    # CSS stylesheets
│       └── scripts/                   # Frontend JavaScript
├── assets/
│   ├── icons/                         # Application icons
│   ├── screenshots/                   # Showcase images
│   └── installer/                     # Installer assets
├── credentials/                       # API credentials (gitignored)
│   ├── google-cloud-key.json         # Google Cloud service account
│   └── openai-key.json               # OpenAI API key
├── dist/                              # Built application packages
├── package.json                       # Project configuration
└── README.md                          # This file
```

## 🎯 Core Features

### Voice Command System
- **Real-time Transcription**: Stream audio with voice activity detection
- **AI Processing**: Direct prompt processing or template selection
- **Auto-paste**: Seamless integration with target applications
- **Language Support**: English and Japanese voice recognition
- **Smart Filtering**: Noise reduction and hallucination prevention

### Screenshot Translation
- **Intelligent Capture**: Interactive Lup window for precise selection
- **Text Recognition**: Google Cloud Vision for accurate OCR
- **Smart Translation**: Context-aware translation with Google Translate
- **Visual Integration**: Seamless text replacement preserving original styling
- **Gallery Management**: Persistent screenshot history and organization

### Template Management
- **Custom Templates**: Create reusable text templates for common tasks
- **AI Selection**: Automatic template selection based on voice commands
- **Category Organization**: Organize templates by purpose and context
- **Quick Access**: Keyboard shortcuts and voice activation
- **Dynamic Processing**: AI can modify templates or return exact content

### Global Shortcuts
- **Voice Activation**: Quick access to voice command overlay
- **Screenshot Capture**: Instant screenshot translation workflow
- **Template Access**: Direct template insertion and processing
- **Customizable Bindings**: User-configurable shortcut combinations
- **System Integration**: Works across all macOS applications

## 🛡️ Privacy & Security

- **Local Processing**: Voice transcription uses secure API calls
- **No Data Storage**: Voice recordings are processed in real-time and not stored
- **Secure Credentials**: API keys stored locally with proper encryption
- **Permission Management**: Granular control over system permissions
- **Open Source**: Full transparency in code and data handling

## 🔄 Release Notes

### Version 2.0.0 (Latest)
- **Complete UI Redesign**: Modern interface with improved user experience
- **Voice Command System**: Real-time voice transcription and AI processing
- **AI Integration**: Support for multiple OpenAI models with intelligent processing
- **Template Management**: Create, organize, and use text templates with AI selection
- **Auto-paste Functionality**: Seamless pasting into target applications
- **Comprehensive Permission System**: User-friendly permission management
- **Enhanced Shortcuts**: Improved global shortcut system with customization
- **Dynamic Window Management**: Smart application targeting and focus management
- **Performance Improvements**: Optimized audio processing and API integration

## 🤝 Contributing

We welcome contributions to milc AI! Please see our contributing guidelines and feel free to submit issues, feature requests, or pull requests.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙋‍♂️ Support

For support, feature requests, or bug reports, please open an issue on our GitHub repository or contact our support team.

---

*milc AI - Transforming the way you work with multilingual content through the power of AI and voice commands.*