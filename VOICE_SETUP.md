# 🎤 Voice Conversation Setup Guide

Your AI tourism chatbot now supports **voice conversation**! Speak your travel questions directly to the bot.

## ✅ What's Working

- **Voice Input** - Click the microphone button and speak your question
- **AI Response** - Bot searches the web and generates travel advice  
- **Audio Output** - Click the speaker icon to hear responses read aloud
- **Full Conversation** - Natural back-and-forth voice chat

## 🔧 Setup: Enable Speech-to-Text

To transcribe your speech, you need to add an STT (Speech-to-Text) service. The chatbot uses **OpenAI Whisper API**, which is:
- ✅ Fast and accurate
- ✅ Cheap (~$0.02 per minute of audio)
- ✅ Works with any language/accent

### Step 1: Get OpenAI API Key

1. Go to https://platform.openai.com/api-keys
2. Sign up or log in with your OpenAI account
3. Click **"Create new secret key"**
4. Copy the key (it starts with `sk-...`)

### Step 2: Add to .env File

Open `travel chatbot/.env` and add:

```
OPENAI_API_KEY=sk-your-key-here
```

Save the file.

### Step 3: Restart the Backend

Stop the Flask server (Ctrl+C) and restart:

```bash
cd "c:\Users\patil\OneDrive\Desktop\tour\travel chatbot"
python app.py
```

### Step 4: Start Speaking!

1. Open the chatbot at http://localhost:8082
2. Click the **🎤 microphone button**
3. Speak your question: *"Budget places to visit in Himalayas"*
4. Wait for transcription and AI response
5. Click the **🔊 speaker icon** to hear the answer

## 💰 Cost

- OpenAI Whisper: ~$0.02 per minute of audio
- One 10-second question: ~$0.003 USD
- You only pay for what you use (no monthly minimum)
- Easy to set usage limits in your OpenAI account

## 🎯 Example Conversation

You say: *"Tell me about budget hotels in Goa"*
↓
Bot transcribes: "Tell me about budget hotels in Goa"
↓
Bot searches web for Goa hotels
↓
Bot responds: "Here are some budget-friendly hotels in Goa: 1. Casa Fiesta... 2. Shanti Mansions..."
↓
Click speaker to hear the response read aloud!

## ⚙️ Troubleshooting

### "Speech-to-text not configured"
- Check that OPENAI_API_KEY is added to .env
- Restart the Flask server
- Make sure there are no typos in the key

### "Cannot access microphone"
- Check browser permissions (Settings → Privacy → Microphone)
- Allow the browser to access your microphone
- Try a different browser if Chrome doesn't work

### "Could not understand audio"
- Speak more clearly
- Make sure there's no background noise
- Try a longer phrase (at least 3-4 words)

### Transcription is slow
- This is normal - Whisper API takes 2-5 seconds for processing
- Wait for the yellow "Transcribing..." indicator to finish

## 📊 Backend Logs

Check the Flask server logs to see transcription status:
```
[TRANSCRIBE] Using OpenAI Whisper API...
[TRANSCRIBE] Transcribed: Tell me about budget hotels in Goa
```

## 🔒 Security

- Your audio is sent to OpenAI's servers for transcription
- OpenAI has privacy protections for audio data
- No data is stored after transcription
- Check OpenAI's privacy policy if concerned

## 💡 Tips

- **Best results**: Speak clearly, use travel-related keywords
- **Faster response**: Ask specific questions ("Hotels in Kerala" not "Tell me about India")
- **Audio output**: Works without any API key - just click the speaker icon
- **Conversation context**: Bot remembers last 5 exchanges in the conversation

---

**Have questions?** Check the console logs (F12) for detailed error messages.

Ready to chat with your AI travel assistant? Click 🎤 and start speaking! 🗺️✈️
