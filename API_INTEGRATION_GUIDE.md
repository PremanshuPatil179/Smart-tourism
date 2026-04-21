# API Integration Examples & Best Practices

## Table of Contents
1. Backend API Integration
2. Frontend Integration Examples
3. Advanced Prompt Engineering
4. Error Handling Patterns
5. Performance Optimization

---

## BACKEND API INTEGRATION

### Flask Setup with Gemini & Serper

#### Basic Configuration Structure

```python
from flask import Flask, request, jsonify
from flask_cors import CORS
import google.generativeai as genai
import requests
from dotenv import load_dotenv
import os

# Initialize
app = Flask(__name__)
CORS(app)
load_dotenv()

# Configure APIs
GEMINI_API_KEY = os.getenv('GEMINI_API_KEY')
SERPER_API_KEY = os.getenv('SERPER_API_KEY')

genai.configure(api_key=GEMINI_API_KEY)

# Conversation context
conversation_history = []
MAX_HISTORY = 5
```

#### Web Search Integration (Serper API)

```python
def search_web(query: str, num_results: int = 5) -> list:
    """
    Fetch web search results with error handling and formatting.
    """
    if not SERPER_API_KEY:
        return []
    
    try:
        headers = {
            "X-API-KEY": SERPER_API_KEY,
            "Content-Type": "application/json"
        }
        
        payload = {"q": query, "num": num_results}
        response = requests.post(
            "https://google.serper.dev/search",
            headers=headers,
            json=payload,
            timeout=10
        )
        response.raise_for_status()
        
        results = []
        for result in response.json().get("organic", [])[:num_results]:
            results.append({
                "title": result.get("title", ""),
                "snippet": result.get("snippet", ""),
                "link": result.get("link", "")
            })
        
        return results
    except requests.exceptions.Timeout:
        print("[ERROR] Serper API timeout")
        return []
    except requests.exceptions.ConnectionError:
        print("[ERROR] Unable to connect to Serper API")
        return []
    except Exception as e:
        print(f"[ERROR] Search failed: {e}")
        return []
```

#### AI Response Generation (Gemini API)

```python
def generate_response(
    user_query: str,
    search_results: str,
    conversation_context: list = None,
    model: str = "gemini-1.5-pro"
) -> str:
    """
    Generate intelligent response with multi-turn context awareness.
    """
    if not GEMINI_API_KEY:
        return "API not configured"
    
    try:
        # Build system prompt
        system_prompt = """You are TravelBuddy, an expert travel assistant for India.
        
Your responsibilities:
1. Provide accurate travel information
2. Help with itinerary planning
3. Suggest budget-friendly options
4. Consider seasonal factors
5. Be enthusiastic about travel

When users ask about trips:
- Break down costs by category
- Provide day-by-day schedules
- Include practical tips
- Mention weather/climate info
- Suggest transportation options

Format responses clearly with sections and bullet points."""

        # Build messages with context
        messages = []
        if conversation_context:
            messages.extend(conversation_context[-4:])  # Last 2 exchanges
        
        messages.append({"role": "user", "content": user_query})
        
        # Create model instance and generate
        model_instance = genai.GenerativeModel(model)
        
        # Add search results to context
        enriched_query = f"{user_query}\n\nWeb context: {search_results}"
        
        response = model_instance.generate_content(
            enriched_query,
            generation_config=genai.types.GenerationConfig(
                max_output_tokens=1500,
                temperature=0.7,
                top_p=0.9
            )
        )
        
        return response.text
    
    except Exception as e:
        print(f"[ERROR] Gemini failed: {e}")
        return f"Error generating response: {str(e)}"
```

---

## FRONTEND INTEGRATION EXAMPLES

### React Hook for Chat API Calls

```tsx
import { useState, useCallback } from 'react';

interface ChatMessage {
  role: 'user' | 'bot';
  content: string;
  timestamp: Date;
}

export const useChatAPI = (apiUrl: string = 'http://localhost:5000') => {
  const [messages, setMessages] = useState<ChatMessage[]>([]);
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const sendMessage = useCallback(async (userMessage: string) => {
    if (!userMessage.trim()) return;

    setIsLoading(true);
    setError(null);

    try {
      // Add user message to UI immediately
      const newUserMessage: ChatMessage = {
        role: 'user',
        content: userMessage,
        timestamp: new Date()
      };
      setMessages(prev => [...prev, newUserMessage]);

      // Call backend
      const response = await fetch(`${apiUrl}/chat`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ message: userMessage }),
        signal: AbortSignal.timeout(30000) // 30s timeout
      });

      if (!response.ok) {
        const errorData = await response.json();
        throw new Error(errorData.error || 'API request failed');
      }

      const data = await response.json();
      
      // Add bot response
      const botMessage: ChatMessage = {
        role: 'bot',
        content: data.response,
        timestamp: new Date()
      };
      setMessages(prev => [...prev, botMessage]);

    } catch (err) {
      const errorMsg = err instanceof Error ? err.message : 'Unknown error';
      setError(errorMsg);
      
      // Add error message to chat
      setMessages(prev => [...prev, {
        role: 'bot',
        content: `❌ Error: ${errorMsg}`,
        timestamp: new Date()
      }]);
    } finally {
      setIsLoading(false);
    }
  }, [apiUrl]);

  return { messages, isLoading, error, sendMessage };
};
```

### Using the Hook in a Component

```tsx
import { useChatAPI } from '@/hooks/useChatAPI';
import { Message } from '@/components/Message';

export const ChatWidget: React.FC = () => {
  const { messages, isLoading, error, sendMessage } = useChatAPI();
  const [input, setInput] = useState('');

  const handleSend = async () => {
    await sendMessage(input);
    setInput('');
  };

  return (
    <div className="chat-container">
      <div className="messages">
        {messages.map(msg => (
          <Message
            key={`${msg.timestamp.getTime()}-${msg.role}`}
            message={msg}
          />
        ))}
        {isLoading && <LoadingIndicator />}
      </div>

      {error && <ErrorBanner message={error} />}

      <form onSubmit={e => { e.preventDefault(); handleSend(); }}>
        <input
          value={input}
          onChange={e => setInput(e.target.value)}
          disabled={isLoading}
          placeholder="Ask about travel..."
        />
        <button type="submit" disabled={isLoading || !input.trim()}>
          Send
        </button>
      </form>
    </div>
  );
};
```

### Voice Input Integration

```tsx
export const VoiceChat: React.FC = () => {
  const { sendMessage, isLoading } = useChatAPI();
  const [isListening, setIsListening] = useState(false);

  const startListening = () => {
    const SpeechRecognition = (window as any).SpeechRecognition || 
                             (window as any).webkitSpeechRecognition;
    
    if (!SpeechRecognition) {
      alert('Speech Recognition not supported');
      return;
    }

    const recognition = new SpeechRecognition();
    recognition.lang = 'en-US';
    recognition.continuous = false;

    recognition.onstart = () => setIsListening(true);

    recognition.onresult = (event: any) => {
      let transcript = '';
      for (let i = event.resultIndex; i < event.results.length; i++) {
        transcript += event.results[i][0].transcript;
      }
      
      if (transcript.trim()) {
        sendMessage(transcript);
      }
    };

    recognition.onerror = (event: any) => {
      console.error('Speech error:', event.error);
    };

    recognition.onend = () => setIsListening(false);

    recognition.start();
  };

  return (
    <button 
      onClick={startListening} 
      disabled={isLoading || isListening}
      className={isListening ? 'listening' : ''}
    >
      🎤 {isListening ? 'Listening...' : 'Voice Input'}
    </button>
  );
};
```

---

## ADVANCED PROMPT ENGINEERING

### Dynamic Prompt Building

```python
def build_smart_prompt(
    user_query: str,
    search_results: list,
    user_context: dict = None,
    conversation_history: list = None
) -> str:
    """
    Build sophisticated prompts with multiple context layers.
    """
    
    # Base instruction
    base_prompt = """You are TravelBuddy, an expert travel assistant.
Your responses must be:
- Accurate and fact-based
- Formatted with markdown for readability
- Broken into clear sections
- Enthusiastic and helpful
"""

    # User context (if available)
    context_str = ""
    if user_context:
        context_str = f"""
User Profile:
- Budget: {user_context.get('budget', 'Not specified')}
- Travel style: {user_context.get('travel_style', 'Not specified')}
- Duration: {user_context.get('duration', 'Not specified')}
"""

    # Search results
    search_str = "\nRecent Web Information:\n"
    for i, result in enumerate(search_results, 1):
        search_str += f"{i}. {result['title']}\n   {result['snippet']}\n"

    # Conversation context
    history_str = ""
    if conversation_history and len(conversation_history) > 2:
        history_str = "\nPrevious context in this conversation:\n"
        for msg in conversation_history[-4:]:
            if msg['role'] == 'user':
                history_str += f"- User asked about: {msg['content'][:60]}...\n"

    # Build full prompt
    full_prompt = f"""{base_prompt}{context_str}{search_str}{history_str}

User Query: {user_query}

Please provide a comprehensive, helpful response that:
1. Directly addresses the user's question
2. Uses the search results for current information
3. Includes practical tips and recommendations
4. Provides a rough budget breakdown if applicable
5. Mentions best time to visit and weather
6. Suggests transportation and accommodation options

Format your response with clear sections using markdown headers."""

    return full_prompt
```

### Task-Specific Prompting

```python
def get_response_for_task(task_type: str, user_query: str, search_results: str) -> str:
    """
    Use different prompts based on task type for better results.
    """
    
    task_prompts = {
        "budget_planning": """Focus on cost-effective options, hidden gems, and money-saving tips.
Provide detailed budget breakdown by category.""",
        
        "itinerary": """Create a detailed day-by-day itinerary with:
- Morning, afternoon, evening activities
- Estimated travel times
- Recommended meals and restaurants
- Photography spots
- Local experiences""",
        
        "safety_info": """Provide detailed safety information including:
- Safe areas and areas to avoid
- Travel insurance recommendations
- Emergency contacts and health services
- Cultural etiquette to respect
- General safety tips""",
        
        "seasonal_guide": """Focus on seasonal factors:
- Best and worst months to visit
- Weather patterns and temperature
- Festivals and events happening
- Seasonal prices and crowd levels""",
    }

    task_prompt = task_prompts.get(task_type, "")
    
    full_prompt = f"""You are TravelBuddy, a travel assistant.

Task Type: {task_type.replace('_', ' ').title()}
{task_prompt}

Search Results: {search_results}

User Query: {user_query}

Provide a comprehensive response focused on the task type above."""

    return generate_response(user_query, full_prompt)
```

---

## ERROR HANDLING PATTERNS

### Comprehensive Error Handler

```python
from functools import wraps
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

def handle_api_errors(f):
    @wraps(f)
    def decorated(*args, **kwargs):
        try:
            return f(*args, **kwargs)
        except requests.exceptions.Timeout:
            logger.error(f"Timeout in {f.__name__}")
            return {"error": "Request timed out. Please try again."}, 408
        except requests.exceptions.ConnectionError:
            logger.error(f"Connection error in {f.__name__}")
            return {"error": "Connection failed. Check internet."}, 503
        except ValueError as e:
            logger.error(f"Invalid data in {f.__name__}: {e}")
            return {"error": "Invalid input provided"}, 400
        except Exception as e:
            logger.error(f"Unexpected error in {f.__name__}: {e}")
            return {"error": "An unexpected error occurred"}, 500
    return decorated

@app.route('/chat', methods=['POST'])
@handle_api_errors
def chat():
    data = request.get_json()
    message = data.get('message', '').strip()
    
    if not message:
        raise ValueError("Message cannot be empty")
    
    response = get_bot_response(message)
    return jsonify({"response": response})
```

### Frontend Error Handling

```tsx
const handleError = (error: unknown): string => {
  if (error instanceof TypeError) {
    return 'Network error. Please check your connection.';
  }
  
  if (error instanceof SyntaxError) {
    return 'Server returned invalid response.';
  }
  
  if (error instanceof Error) {
    return error.message;
  }
  
  return 'An unexpected error occurred';
};

const sendMessage = async (message: string) => {
  try {
    const response = await fetch('/chat', {
      method: 'POST',
      body: JSON.stringify({ message })
    });
    
    if (!response.ok) {
      if (response.status === 429) {
        throw new Error('Rate limited. Please wait a moment.');
      }
      if (response.status === 503) {
        throw new Error('Backend is unavailable.');
      }
      throw new Error(`Server error: ${response.status}`);
    }
    
    return await response.json();
  } catch (error) {
    const message = handleError(error);
    console.error(message);
    throw new Error(message);
  }
};
```

---

## PERFORMANCE OPTIMIZATION

### API Response Caching

```python
from functools import lru_cache
from datetime import datetime, timedelta

class CachedSearchResults:
    def __init__(self, max_age_minutes=30):
        self.cache = {}
        self.max_age = timedelta(minutes=max_age_minutes)
    
    def get(self, query: str):
        if query not in self.cache:
            return None
        
        cached_data, cached_time = self.cache[query]
        if datetime.now() - cached_time > self.max_age:
            del self.cache[query]
            return None
        
        return cached_data
    
    def set(self, query: str, data):
        self.cache[query] = (data, datetime.now())

search_cache = CachedSearchResults()

def search_web_with_cache(query: str):
    # Check cache first
    cached = search_cache.get(query)
    if cached:
        print(f"[CACHE] Hit for: {query}")
        return cached
    
    # Fetch from API
    results = search_web(query)
    search_cache.set(query, results)
    return results
```

### Frontend Debouncing & Request Cancellation

```tsx
import { useRef, useCallback } from 'react';

export const useDebouncedChat = (delay = 500) => {
  const timeoutRef = useRef<NodeJS.Timeout>();
  const abortControllerRef = useRef<AbortController>();

  const sendMessage = useCallback(async (message: string) => {
    // Cancel previous request
    if (abortControllerRef.current) {
      abortControllerRef.current.abort();
    }
    
    // Cancel previous timeout
    if (timeoutRef.current) {
      clearTimeout(timeoutRef.current);
    }

    // Create new abort controller
    abortControllerRef.current = new AbortController();

    // Debounce the request
    timeoutRef.current = setTimeout(async () => {
      try {
        const response = await fetch('/chat', {
          method: 'POST',
          body: JSON.stringify({ message }),
          signal: abortControllerRef.current!.signal
        });
        // Handle response...
      } catch (error) {
        if (error instanceof DOMException && error.name === 'AbortError') {
          console.log('Request cancelled');
        } else {
          console.error('Error:', error);
        }
      }
    }, delay);
  }, [delay]);

  return sendMessage;
};
```

### Batch Multiple Web Searches

```python
import asyncio
from concurrent.futures import ThreadPoolExecutor

async def search_multiple_topics(topics: list) -> dict:
    """
    Search for multiple topics in parallel for efficiency.
    """
    with ThreadPoolExecutor(max_workers=3) as executor:
        loop = asyncio.get_event_loop()
        
        tasks = {
            topic: loop.run_in_executor(executor, search_web, topic)
            for topic in topics
        }
        
        results = {}
        for topic, task in tasks.items():
            results[topic] = await task
        
        return results

# Usage:
topics = ["Kerala backwaters", "Goa beaches", "Manali weather"]
results = asyncio.run(search_multiple_topics(topics))
```

---

## MONITORING & LOGGING

### Structured Logging

```python
import json
from datetime import datetime

def log_request(user_query: str, search_results_count: int, model: str):
    log_data = {
        "timestamp": datetime.now().isoformat(),
        "event": "chat_request",
        "query_length": len(user_query),
        "search_results": search_results_count,
        "model": model
    }
    print(json.dumps(log_data))

def log_response(processing_time: float, response_length: int, status: str):
    log_data = {
        "timestamp": datetime.now().isoformat(),
        "event": "chat_response",
        "processing_time_ms": processing_time * 1000,
        "response_length": response_length,
        "status": status
    }
    print(json.dumps(log_data))
```

### Frontend Analytics

```tsx
const trackEvent = (eventName: string, data: Record<string, any>) => {
  if (typeof window !== 'undefined' && (window as any).gtag) {
    (window as any).gtag('event', eventName, data);
  }
};

const sendMessage = async (message: string) => {
  const startTime = performance.now();
  
  try {
    const response = await fetch('/chat', {
      method: 'POST',
      body: JSON.stringify({ message })
    });
    
    const duration = performance.now() - startTime;
    
    trackEvent('chat_message', {
      message_length: message.length,
      response_time: Math.round(duration),
      success: response.ok
    });
    
    return response.json();
  } catch (error) {
    trackEvent('chat_error', {
      error_type: error instanceof Error ? error.name : 'unknown'
    });
    throw error;
  }
};
```

---

## Testing Examples

### Backend Unit Tests

```python
import pytest
from unittest.mock import patch, MagicMock

def test_search_web_success():
    with patch('requests.post') as mock_post:
        mock_post.return_value.json.return_value = {
            "organic": [
                {"title": "Test", "snippet": "Test snippet"}
            ]
        }
        
        results = search_web("test query")
        assert len(results) == 1
        assert results[0]['title'] == "Test"

def test_search_web_timeout():
    with patch('requests.post') as mock_post:
        mock_post.side_effect = requests.exceptions.Timeout()
        
        results = search_web("test query")
        assert results == []

def test_chat_endpoint_empty_message():
    response = app.test_client().post(
        '/chat',
        json={"message": ""}
    )
    assert response.status_code == 400
    assert "empty" in response.json['error'].lower()
```

### Frontend Component Tests

```tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import { Chatbot } from './Chatbot';

describe('Chatbot Component', () => {
  it('sends message on button click', async () => {
    render(<Chatbot />);
    
    const input = screen.getByPlaceholderText(/ask about/i);
    const button = screen.getByRole('button', { name: /send/i });
    
    fireEvent.change(input, { target: { value: 'Hello' } });
    fireEvent.click(button);
    
    await waitFor(() => {
      expect(screen.getByText(/hello/i)).toBeInTheDocument();
    });
  });
});
```

---

These patterns provide a solid foundation for building robust, scalable AI applications. Adapt them to your specific needs and always test thoroughly before deployment!
