# Full-Stack AI Tourism Assistant
## Chatbot + Voice Agent with Gemini & Serper API

### Overview

This is a complete full-stack application that combines:
- **Frontend**: React (Vite + TypeScript + Tailwind CSS)
- **Backend**: Flask (Python)
- **AI Engine**: Google Gemini API
- **Web Search**: Serper API (real-time Google search)
- **Voice**: Web Speech API (browser-based speech recognition)

The system allows users to ask travel questions via text or voice, enriches responses with real-time web data, and returns beautiful formatted answers using Gemini AI.

---

## BACKEND SETUP (Flask)

### 1. Install Dependencies

Navigate to the `travel chatbot` folder and install required packages:

```bash
cd "travel chatbot"
.\.venv\Scripts\pip install -r requirements.txt
```

**Dependencies:**
- `Flask` - Web framework
- `flask-cors` - Enable CORS
- `google-generativeai` - Gemini API client
- `requests` - HTTP client for Serper API
- `python-dotenv` - Environment variable management

### 2. Set Environment Variables

Create/update `.env` file in `travel chatbot/` directory:

```env
# Get from https://aistudio.google.com/app/apikey
GEMINI_API_KEY=your_gemini_api_key_here

# Get from https://serper.dev (includes free credits)
SERPER_API_KEY=your_serper_api_key_here
```

**How to get API keys:**

1. **Gemini API Key:**
   - Visit: https://aistudio.google.com/app/apikey
   - Click "Get API Key" → "Create API key in new project"
   - Copy the key to `.env`

2. **Serper API Key:**
   - Visit: https://serper.dev
   - Sign up (free tier includes 100 searches/month)
   - Get your API key from dashboard
   - Copy to `.env`

### 3. Run Flask Backend

```bash
cd "travel chatbot"
.\.venv\Scripts\python app.py
```

**Expected output:**
```
[INIT] Gemini API Key loaded: True
[INIT] Serper API Key loaded: True
[OK] Gemini API key loaded successfully
[OK] Serper API key loaded successfully
 * Running on http://0.0.0.0:5000
```

---

## FRONTEND SETUP (React)

### 1. Navigate to Frontend Directory

```bash
cd Himalayasnew
```

### 2. Install Dependencies (Already Done)

Voice components use:
- `react` - UI framework
- `tailwind-css` - Styling
- `lucide-react` - Icons
- `react-markdown` - Markdown rendering
- `remark-gfm` - GitHub-flavored markdown

### 3. Run Development Server

```bash
npm run dev
```

**Expected output:**
```
VITE v5.4.21  ready in 1000 ms
➜ Local: http://localhost:8081/
```

---

## API ENDPOINTS

### 1. **POST /chat** - Text Chat
Send a text query and get an AI response enriched with web search results.

**Request:**
```json
{
  "message": "Best places to visit in Kerala?"
}
```

**Response:**
```json
{
  "response": "Here are the best places to visit in Kerala...\n\n## Top Destinations\n- Munnar (Hill Station)\n- Backwaters in Alleppey\n..."
}
```

**Process:**
1. Receives user message
2. Searches web using Serper API for top 5 results
3. Formats search results into context
4. Sends combined prompt to Gemini
5. Returns formatted response

---

### 2. **POST /voice** - Voice Chat
Accept audio input, transcribe, generate response, and optionally convert back to audio.

**Request:**
```json
{
  "audio": "base64_encoded_audio_data",
  "mimeType": "audio/webm",
  "fallbackText": "What's the best time to visit Goa?" // Optional
}
```

**Response:**
```json
{
  "transcript": "What's the best time to visit Goa?",
  "response": "The best time to visit Goa is from November to March...",
  "audioResponse": "base64_encoded_response_audio" // If TTS integrated
}
```

**Note:** Full voice-to-text and text-to-speech requires:
- Google Cloud Speech-to-Text API (for audio transcription)
- Google Cloud Text-to-Speech API (for audio response)
- Or use browser Web Speech API (implemented on frontend)

---

### 3. **POST /reset** - Reset Conversation
Clear conversation history on the backend.

**Request:**
```json
{}
```

**Response:**
```json
{
  "message": "Conversation reset successfully"
}
```

---

### 4. **GET /health** - Health Check
Check backend status and API configuration.

**Response:**
```json
{
  "status": "healthy",
  "gemini_configured": true,
  "serper_configured": true
}
```

---

## FRONTEND COMPONENTS

### 1. **Chatbot.tsx** - Main Chat Component
The main chatbot UI with floating button, messages, and input field.

**Features:**
- Floating chat button (bottom-right)
- Chat window with message history
- Beautiful markdown rendering
- Loading animations
- Error handling
- Suggested prompts

**Usage:**
```tsx
import { Chatbot } from '@/components/Chatbot';

// In your App.tsx:
<Chatbot />
```

---

### 2. **VoiceInput.tsx** - Voice Recognition Component
Handles speech-to-text using Web Speech API.

**Features:**
- Real-time speech recognition
- Browser-native (no external API call required)
- Fallback for unsupported browsers
- Visual feedback (animated button when listening)
- Supports English (can extend to other languages)

**Usage:**
```tsx
import { VoiceInput } from '@/components/VoiceInput';

const [transcript, setTranscript] = useState('');

<VoiceInput 
  onTranscript={setTranscript} 
  isLoading={false}
/>
```

**Props:**
- `onTranscript`: Callback when speech is recognized
- `isLoading`: Disable button while processing

---

## PROMPT ENGINEERING

The backend automatically formats prompts like this:

```
You are TravelBuddy, an expert Indian travel planning AI assistant.

User Query: Best places in Kerala?

Web Search Results:
1. Munnar: A picturesque hill station in Kerala known for tea plantations...
2. Alleppey: The Venice of the East, famous for its backwaters...

Based on the user query and the search results above, provide a helpful, accurate, and concise answer about travel in India.

When planning a trip, provide:
1. Best travel route and transport options with estimated costs
2. Day-by-day itinerary (if planning a trip)
3. Budget breakdown (accommodation, food, transport, activities)
4. Weather information for the destination
5. Important travel tips, permits, and safety information

Be friendly, enthusiastic, and make the user excited about their trip!
```

---

## CONVERSATION FLOW

### Text Chat Flow:
```
User Input
    ↓
POST /chat
    ↓
Search Web (Serper API)
    ↓
Format Results + User Query
    ↓
Send to Gemini API
    ↓
Get Response
    ↓
Store in Conversation History
    ↓
Return to Frontend (Markdown rendering)
```

### Voice Chat Flow:
```
User Voice Input
    ↓
Web Speech API (Browser)
    ↓
Transcribe to Text
    ↓
Send to /chat endpoint (same as text)
    ↓
Get Response
    ↓
Optional: Convert to Speech (requires TTS setup)
    ↓
Return to Frontend
```

---

## CONVERSATION HISTORY

The backend maintains the last 5 messages (user + bot) for context:

```python
conversation_history = [
    {"role": "user", "content": "Tell me about Manali"},
    {"role": "assistant", "content": "Manali is a beautiful..."},
    {"role": "user", "content": "What about weather?"},
    {"role": "assistant", "content": "Weather in Manali..."},
    ...
]
```

This helps Gemini understand context for follow-up questions.

---

## ERROR HANDLING

### Missing API Keys

**Error:**
```
[WARNING] GEMINI_API_KEY not found!
[WARNING] SERPER_API_KEY not found!
```

**Solution:**
1. Check `.env` file in `travel chatbot/` folder
2. Verify keys are correctly set
3. Restart Flask server

### Backend Connection Error

**Frontend shows:**
```
Error connecting to the server. Is the Flask backend running on http://localhost:5000?
```

**Solution:**
1. Ensure Flask is running: `python app.py`
2. Check port 5000 is not blocked
3. Verify CORS is enabled in Flask

### Speech Recognition Not Supported

**Error:**
```
Speech Recognition not supported in this browser
```

**Solution:**
- Use Chrome, Edge, or Safari (Firefox has limited support)
- Fall back to text input
- Update browser to latest version

---

## PRODUCTION DEPLOYMENT

### 1. Flask Configuration

Update `app.py` for production:

```python
if __name__ == '__main__':
    app.run(
        debug=False,  # Always False in production
        host='0.0.0.0',
        port=5000,
        threaded=True,
        use_reloader=False
    )
```

### 2. Use Gunicorn Server

```bash
gunicorn -w 4 -b 0.0.0.0:5000 app:app
```

### 3. Frontend Build

```bash
cd Himalayasnew
npm run build
```

### 4. Environment Variables

Use secure methods:
- GitHub Secrets (for CI/CD)
- .env files (local only, never commit)
- Environment variable manager (production)

---

## COST CONSIDERATIONS

### Gemini API
- **Free tier:** Up to 60 requests/minute
- **Pricing:** Based on input/output tokens
- Check: https://ai.google.dev/pricing

### Serper API
- **Free tier:** 100 searches/month
- **Paid:** $2.50/month for 200 searches
- Check: https://serper.dev/pricing

### Total Monthly Cost (Low Volume)
- Free tier: $0 (if under limits)
- Small production: ~$10-20/month

---

## EXTENDED FEATURES (TODO)

1. **Text-to-Speech Integration**
   - Google Cloud Text-to-Speech API
   - ElevenLabs API (better quality)

2. **Audio Processing on Backend**
   - Google Cloud Speech-to-Text API
   - Full end-to-end voice support

3. **Database Integration**
   - Store conversation history
   - User preferences
   - Search history

4. **Advanced Features**
   - Multi-language support
   - Itinerary generation with calendar
   - Booking integration
   - Real-time price checking

---

## TROUBLESHOOTING

### Issue: Blank Response from Gemini

**Cause:** API key invalid or quota exceeded

**Solution:**
1. Verify API key in `.env`
2. Check Gemini API quotas
3. Test with simple query

### Issue: Slow Responses

**Cause:** Web search or Gemini API latency

**Solution:**
1. Check internet connection
2. Reduce search results count (currently 5)
3. Use faster Gemini model (gemini-1.5-flash)

### Issue: Web Search Returns No Results

**Cause:** Serper API key invalid or no relevant results

**Solution:**
1. Verify Serper API key
2. Try more specific queries
3. Check Serper dashboard for usage

---

## TECHNICAL STACK SUMMARY

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Frontend | React + Vite + TypeScript | User interface |
| Styling | Tailwind CSS | Beautiful UI |
| Markdown | react-markdown + remark-gfm | Format responses |
| Voice | Web Speech API | Speech recognition |
| Icons | lucide-react | UI icons |
| Backend | Flask + Python | API server |
| AI | Google Gemini API | Response generation |
| Search | Serper API | Web search |
| HTTP | requests | API calls |
| Environment | python-dotenv | Configuration |

---

## NEXT STEPS

1. ✅ Get Gemini API key
2. ✅ Get Serper API key
3. ✅ Update `.env` file
4. ✅ Install backend dependencies
5. ✅ Start Flask server
6. ✅ Start frontend dev server
7. ✅ Test with travel queries
8. 📋 Deploy to production (Verify, Render, Railway, etc.)

---

## SUPPORT & RESOURCES

- **Gemini API Docs:** https://ai.google.dev
- **Serper API Docs:** https://serper.dev/docs
- **Flask Documentation:** https://flask.palletsprojects.com
- **React Documentation:** https://react.dev
- **Web Speech API:** https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API

---

## Code Comments & Structure

All code includes detailed comments explaining:
- Function purposes
- Parameter descriptions
- Return values
- Error handling
- API integration points

Production-ready code with:
- ✅ Type safety (TypeScript)
- ✅ Error handling
- ✅ Logging
- ✅ CORS enabled
- ✅ Input validation
- ✅ Environment variable management
