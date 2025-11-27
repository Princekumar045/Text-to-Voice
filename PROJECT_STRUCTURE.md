# Text-to-Voice Project Structure

```
text-to-voice/
│
├── README.md                      # Comprehensive project documentation
├── .gitignore                     # Git ignore rules
├── PROJECT_STRUCTURE.md           # This file - project tree structure
│
├── backend/                       # Node.js/Express backend
│   ├── package.json               # Backend dependencies
│   ├── server.js                  # Main server entry point
│   ├── .env.example               # Environment variables template
│   │
│   ├── controllers/               # Request handlers
│   │   └── ttsController.js       # Text-to-speech conversion logic
│   │
│   ├── routes/                    # API route definitions
│   │   ├── tts.js                 # TTS conversion routes
│   │   └── health.js              # Health check endpoint
│   │
│   ├── middleware/                # Express middleware
│   │   ├── errorHandler.js        # Global error handling
│   │   └── rateLimiter.js         # Rate limiting configuration
│   │
│   ├── services/                  # Business logic (to be created)
│   │   └── ttsService.js          # TTS API integration
│   │
│   ├── models/                    # Database models (optional)
│   │   └── User.js                # User model for authentication
│   │
│   └── utils/                     # Helper functions
│       └── validator.js           # Input validation utilities
│
├── frontend/                      # React frontend
│   ├── package.json               # Frontend dependencies
│   ├── index.html                 # HTML entry point
│   ├── vite.config.js             # Vite configuration
│   ├── tailwind.config.js         # Tailwind CSS configuration
│   ├── postcss.config.js          # PostCSS configuration
│   ├── .env.example               # Frontend environment variables
│   │
│   ├── public/                    # Static assets
│   │   ├── vite.svg               # Vite logo
│   │   └── favicon.ico            # Site favicon
│   │
│   └── src/                       # Source code
│       ├── main.jsx               # React entry point
│       ├── App.jsx                # Root component
│       ├── index.css              # Global styles + Tailwind imports
│       │
│       ├── pages/                 # Page components
│       │   ├── Home.jsx           # Main conversion page
│       │   ├── About.jsx          # About page
│       │   └── History.jsx        # Conversion history page
│       │
│       ├── components/            # Reusable components
│       │   ├── Layout.jsx         # Page layout wrapper
│       │   ├── Header.jsx         # Site header
│       │   ├── Footer.jsx         # Site footer
│       │   ├── TextInput.jsx      # Text input component
│       │   ├── VoiceSelector.jsx  # Voice selection dropdown
│       │   ├── AudioPlayer.jsx    # Audio playback controls
│       │   ├── VoiceSettings.jsx  # Speed/pitch controls
│       │   └── LoadingSpinner.jsx # Loading indicator
│       │
│       ├── services/              # API and external services
│       │   ├── api.js             # Axios API client
│       │   └── audioService.js    # Audio handling utilities
│       │
│       ├── hooks/                 # Custom React hooks
│       │   ├── useAudio.js        # Audio playback hook
│       │   └── useTTS.js          # TTS conversion hook
│       │
│       ├── context/               # React context providers
│       │   ├── AuthContext.jsx    # Authentication context
│       │   └── ThemeContext.jsx   # Theme (dark mode) context
│       │
│       └── utils/                 # Utility functions
│           ├── constants.js       # App constants
│           └── helpers.js         # Helper functions
│
├── uploads/                       # Temporary file uploads (gitignored)
├── audio/                         # Generated audio files (gitignored)
│
└── docs/                          # Additional documentation
    ├── API.md                     # API endpoint documentation
    ├── DEPLOYMENT.md              # Deployment guide
    └── CONTRIBUTING.md            # Contribution guidelines
```

## Key Files Description

### Backend
- **server.js**: Main Express server with middleware setup
- **ttsController.js**: Handles text-to-speech conversion requests
- **tts.js**: Defines TTS API routes (POST /convert, GET /voices)
- **health.js**: Health check endpoint for monitoring
- **errorHandler.js**: Centralized error handling middleware
- **rateLimiter.js**: Rate limiting to prevent abuse

### Frontend
- **main.jsx**: React app initialization and root rendering
- **App.jsx**: Main app component with routing setup
- **Home.jsx**: Main page with text input and conversion UI
- **Layout.jsx**: Shared layout with header and footer
- **TextInput.jsx**: Multi-line text input with character counter
- **VoiceSelector.jsx**: Dropdown for selecting voices
- **AudioPlayer.jsx**: Audio controls (play, pause, download)
- **api.js**: Axios configuration and API methods

### Configuration
- **package.json** (both): Dependencies and scripts
- **vite.config.js**: Vite dev server and build config
- **tailwind.config.js**: Tailwind CSS customization
- **.env.example**: Template for environment variables

## Quick Start Commands

```bash
# Install backend dependencies
cd backend
npm install

# Install frontend dependencies  
cd frontend
npm install

# Run backend (terminal 1)
cd backend
npm run dev

# Run frontend (terminal 2)
cd frontend
npm run dev
```

Visit http://localhost:5173 to use the app!
