# Email Writer Assistant

AI-powered email reply generator combining a Chrome extension, React web app, and Spring Boot backend using Google Gemini API.

## Project Structure

- **email-writer-ext/**: Chrome extension for Gmail integration
- **email-writer-react/**: React frontend (Vite + Material-UI)
- **email-writer-sb/**: Spring Boot backend REST API (Java 21)

## Stack

| Component | Tech |
|-----------|------|
| Extension | JavaScript, CSS |
| Frontend | React, Vite, Material-UI, Axios |
| Backend | Spring Boot 3.4.1, Java 21 |
| AI | Google Gemini API |

## Quick Start

**Prerequisites**: Node.js, Java 21+, Maven, Chrome

**Backend**:
```bash
cd email-writer-sb
mvn spring-boot:run
```

**Frontend**:
```bash
cd email-writer-react
npm install && npm run dev
```

**Extension**: 
1. `npm run build` in react folder
2. Go to `chrome://extensions`, enable Developer mode
3. Load unpacked `email-writer-ext/`

## Configuration

Set API key in `email-writer-sb/src/main/resources/application.properties`:
```properties
gemini.api.url=https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=
gemini.api.key=YOUR_API_KEY
```

## How It Works

1. User inputs email content and optionally selects tone
2. Frontend sends request to backend (`POST /api/email/generate`)
3. Backend calls Gemini API with prompt
4. Generated reply is returned and displayed

