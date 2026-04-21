# Chatbot Integration Guide

## ✅ What Has Been Implemented

### 1. **Backend (Flask)** - `travel chatbot/app.py`
- ✅ `/chat` endpoint accepting POST requests with JSON: `{"message": "user input"}`
- ✅ Returns JSON: `{"response": "bot reply"}`
- ✅ CORS enabled for frontend-backend communication
- ✅ `get_bot_response(user_message)` function for chatbot logic
- ✅ Conversation history management (last 5 messages for context)
- ✅ Integration with Groq AI (Llama 3.3-70B model)
- ✅ Error handling with user-friendly responses

### 2. **Frontend (React + TypeScript)** - `Himalayasnew/src/components/Chatbot.tsx`
- ✅ Floating chat button (bottom-right corner)
- ✅ Click to open/close chat window
- ✅ Message display with auto-scroll
- ✅ User message styling (blue, right-aligned)
- ✅ Bot message styling (white, left-aligned with border)
- ✅ Input field with send button
- ✅ Loading indicator (animated dots)
- ✅ Error handling with error messages
- ✅ Predefined suggestions (4 quick-start queries)
- ✅ Keyboard support (Enter to send)
- ✅ Full Tailwind CSS styling
- ✅ Icons from lucide-react

### 3. **Integration** - `Himalayasnew/src/App.tsx`
- ✅ Chatbot component imported and added
- ✅ Appears on all pages (fixed position)
- ✅ No conflicts with existing routes

---

## 🚀 How to Use

### Step 1: Start the Flask Backend
```bash
cd "travel chatbot"
python app.py
```

The server will start at `http://localhost:5000`

**Requirements:**
- Python 3.7+
- `.env` file with `GROQ_API_KEY` (get from [Groq Console](https://console.groq.com))
- All dependencies from `requirements.txt` installed

### Step 2: Start the Vite Frontend
In another terminal:
```bash
cd Himalayasnew
npm install  # if not done already
npm run dev
```

The frontend will run at `http://localhost:5173`

### Step 3: Open Your Browser
- Navigate to `http://localhost:5173`
- Click the floating chat button in the bottom-right corner
- Start chatting with TravelBuddy!

---

## 📋 Features

### User Experience
- **Floating Chat Button**: Visible on all pages, bottom-right corner
- **Chat Window**: Modal with header, message area, and input
- **Auto-scroll**: Automatically scrolls to the latest message
- **Typing Animation**: Shows loading dots while bot is thinking
- **Quick Suggestions**: 4 predefined travel questions to get started
- **Error Handling**: Clear error messages if backend is unreachable

### API Communication
- **Endpoint**: `POST http://localhost:5000/chat`
- **Request Body**: `{"message": "user question"}`
- **Response**: `{"response": "bot answer"}`
- **Timeout**: Fetch with error handling if server unavailable

### Chat Features
- **Conversation History**: Maintains last 5 exchanges for context
- **Intelligent Responses**: Uses Groq's Llama 3.3-70B model
- **Travel Expertise**: Trained with destination data and travel knowledge
- **Markdown Support**: Bot responses can include formatting

---

## 🔧 Configuration

### Backend Configuration (`travel chatbot/app.py`)
- **AI Model**: `llama-3.3-70b-versatile`
- **Temperature**: 0.7 (balance between creative and consistent)
- **Max Tokens**: 1500 (response length limit)
- **History**: Stores last 5 message pairs

### Frontend Configuration (`src/components/Chatbot.tsx`)
- **Backend URL**: `http://localhost:5000` (change in `fetch()` if needed)
- **Chat Button Position**: Bottom-right (fixed)
- **Window Size**: 384px wide, max 600px tall
- **Suggestions**: Edit the `suggestions` array to customize

---

## 📝 Example Usage

### Starting the Chatbot
```
User: "Plan a 3-day trip to Manali with a budget of 10,000"
Bot: "📍 Route & Transport
🗓️ Day-wise Itinerary
💰 Budget Breakdown
🌦️ Weather Insights
🚦 Travel Tips"
```

### Predefined Suggestions
1. "Best places in Manali"
2. "Hotels and resorts in Goa"
3. "Budget trip to Kerala"
4. "Adventure activities in Himalayas"

---

## 🛠️ Customization

### Change Chat Button Style
Edit `Chatbot.tsx` line with `bg-gradient-to-r from-blue-600 to-blue-700`

### Change Backend URL
In `Chatbot.tsx`, line with `fetch('http://localhost:5000/chat'`, change URL

### Add More Suggestions
Edit the `suggestions` array in `Chatbot.tsx`:
```typescript
const suggestions: SuggestionItem[] = [
  { id: '1', text: 'Your custom suggestion' },
  // ... more suggestions
];
```

### Change Chat Window Size
Edit the `w-96 max-h-[600px]` classes in the chat window div

---

## ⚠️ Common Issues & Solutions

### Issue: "Error connecting to the server..."
**Solution**: Make sure Flask backend is running on `http://localhost:5000`
```bash
cd "travel chatbot"
python app.py
```

### Issue: "API Key not found"
**Solution**: Create `.env` file in `travel chatbot` folder:
```
GROQ_API_KEY=your_api_key_here
```

### Issue: Chat window not appearing
**Solution**: Check browser console for errors (F12), ensure Chatbot component is imported in App.tsx

### Issue: Messages not sending
**Solution**: 
- Check if backend is running
- Check browser Network tab (F12) for failed requests
- Verify CORS is enabled on Flask

---

## 📦 Dependencies

### Already Installed
- `react` - UI framework
- `react-router-dom` - Routing
- `lucide-react` - Icons
- `tailwindcss` - Styling
- `framer-motion` - Animation (for component entrance)

### No Additional packages needed!

---

## 🎯 Next Steps

1. **Test the integration**: Start both servers and test the chatbot
2. **Customize suggestions**: Edit quick-start questions
3. **Adjust styling**: Modify Tailwind classes to match your design
4. **Add features**: Typing animation, emoji reactions, etc.
5. **Deploy**: Upload backend to cloud service, frontend to Vercel/Netlify

---

## 📚 Files Modified/Created

| File | Status | Description |
|------|--------|-------------|
| `travel chatbot/app.py` | Modified | Added `get_bot_response()` function |
| `Himalayasnew/src/components/Chatbot.tsx` | Created | Complete chatbot UI component |
| `Himalayasnew/src/App.tsx` | Modified | Integrated Chatbot component |

---

## 🎉 You're All Set!

Your chatbot integration is complete. Start the servers and enjoy intelligent travel assistance on your tourism website!

