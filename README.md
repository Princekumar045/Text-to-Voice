# Text-to-Voice Web App

A modern web application that converts text into natural-sounding speech using AI-powered text-to-speech technology.

## Overview

This full-stack application provides an intuitive interface for users to input text and generate high-quality voice audio. Built with React and Node.js, it offers real-time text-to-speech conversion with customizable voice options and audio playback controls.

## Features

- **Text Input Interface**: Clean, user-friendly text editor for inputting content
- **Multiple Voice Options**: Choose from various voices, accents, and languages
- **Real-time Conversion**: Fast text-to-speech processing
- **Audio Playback Controls**: Play, pause, and download generated audio
- **Voice Customization**: Adjust speed, pitch, and volume
- **History Management**: Save and access previous conversions
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Dark Mode Support**: Eye-friendly theme options

## Tech Stack

### Frontend
- **React 18** - UI framework
- **Tailwind CSS** - Utility-first styling
- **Axios** - HTTP client
- **React Router** - Navigation
- **Lucide React** - Icons
- **Howler.js** - Audio playback

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **OpenAI API / Google Cloud TTS** - Text-to-speech service
- **Multer** - File upload handling
- **Dotenv** - Environment configuration
- **CORS** - Cross-origin resource sharing
- **Helmet** - Security middleware

### Development Tools
- **Vite** - Frontend build tool
- **ESLint** - Code linting
- **Prettier** - Code formatting
- **Nodemon** - Auto-restart server

## Local Setup

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn
- API key for text-to-speech service (OpenAI, Google Cloud, or similar)

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd text-to-voice
   ```

2. **Install backend dependencies**
   ```bash
   cd backend
   npm install
   ```

3. **Install frontend dependencies**
   ```bash
   cd ../frontend
   npm install
   ```

4. **Configure environment variables** (see Environment Variables section below)

5. **Start the backend server**
   ```bash
   cd backend
   npm run dev
   ```

6. **Start the frontend development server**
   ```bash
   cd frontend
   npm run dev
   ```

7. **Access the application**
   - Frontend: http://localhost:5173
   - Backend API: http://localhost:3000

## Environment Variables

### Backend (.env)
```env
# Server Configuration
PORT=3000
NODE_ENV=development

# Text-to-Speech API (choose one)
OPENAI_API_KEY=your_openai_api_key
GOOGLE_CLOUD_API_KEY=your_google_cloud_key
ELEVENLABS_API_KEY=your_elevenlabs_key

# Database (optional, for saving history)
MONGODB_URI=mongodb://localhost:27017/text-to-voice

# Security
JWT_SECRET=your_jwt_secret_key
CORS_ORIGIN=http://localhost:5173

# Rate Limiting
RATE_LIMIT_MAX=100
RATE_LIMIT_WINDOW_MS=900000

# File Storage
MAX_FILE_SIZE=5242880
UPLOAD_DIR=./uploads
```

### Frontend (.env)
```env
VITE_API_URL=http://localhost:3000/api
VITE_APP_NAME=Text-to-Voice
VITE_MAX_TEXT_LENGTH=5000
```

## API Endpoints

### Text-to-Speech
- `POST /api/tts/convert` - Convert text to speech
  - Body: `{ text, voice, speed, pitch }`
  - Returns: Audio file URL

- `GET /api/tts/voices` - Get available voices
  - Returns: Array of voice options

### History (Optional)
- `GET /api/history` - Get user's conversion history
- `POST /api/history` - Save conversion to history
- `DELETE /api/history/:id` - Delete history item

### Health Check
- `GET /api/health` - Check API status

## Deployment Notes

### Frontend Deployment (Vercel/Netlify)
1. Build the frontend: `npm run build`
2. Set environment variables in hosting platform
3. Deploy the `dist` folder
4. Update CORS settings in backend to allow production domain

### Backend Deployment (Railway/Render/Heroku)
1. Ensure all environment variables are set
2. Set `NODE_ENV=production`
3. Configure build command: `npm install`
4. Configure start command: `npm start`
5. Set up health check endpoint monitoring
6. Configure rate limiting for production traffic

### Production Considerations
- Enable HTTPS for secure API communication
- Implement request authentication/authorization
- Set up CDN for serving audio files
- Configure database backups (if using persistence)
- Monitor API usage and costs
- Implement proper error logging (Sentry, LogRocket)
- Add rate limiting to prevent abuse

## Roadmap

### Phase 1: Core Features ✓
- [x] Basic text-to-speech conversion
- [x] Voice selection
- [x] Audio playback controls

### Phase 2: Enhanced Features (Current)
- [ ] User authentication and accounts
- [ ] Conversion history and favorites
- [ ] Batch text processing
- [ ] SSML support for advanced speech control

### Phase 3: Advanced Features
- [ ] Custom voice cloning
- [ ] Multi-language support (30+ languages)
- [ ] Audio effects and post-processing
- [ ] Text file upload (.txt, .pdf, .docx)
- [ ] Export to multiple formats (MP3, WAV, OGG)

### Phase 4: Premium Features
- [ ] API access for developers
- [ ] Webhook integrations
- [ ] Team collaboration features
- [ ] Advanced analytics dashboard
- [ ] White-label options

## Contributing

Contributions are welcome! Please follow these steps:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## License

MIT License - see LICENSE file for details

## Support

For issues and questions:
- GitHub Issues: [repository-url]/issues
- Email: support@example.com
- Documentation: [docs-url]
