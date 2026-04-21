# React Frontend Integration Guide

## Quick Start: Using the Travel Planner API

This guide shows you how to integrate the `/plan-trip` API into your React components.

---

## 1. Basic Setup

### Step 1: Configure API URL

Add to your `.env` file:
```env
REACT_APP_API_URL=http://localhost:5000
```

During development, it defaults to `http://localhost:5000` if not set.

### Step 2: Start Your Flask Backend

```bash
cd "travel chatbot"
python app.py
```

You should see:
```
 * Running on http://127.0.0.1:5000
```

---

## 2. Using the API Module

### Import the API Module

```typescript
import tripPlannerAPI from "@/lib/tripPlannerAPI";
```

### Simple Example: Plan a Trip

```typescript
import { useState } from "react";
import tripPlannerAPI from "@/lib/tripPlannerAPI";

export function SimpleTripPlanner() {
  const [loading, setLoading] = useState(false);
  const [itinerary, setItinerary] = useState(null);
  const [error, setError] = useState("");

  const handlePlanTrip = async () => {
    setLoading(true);
    setError("");

    const result = await tripPlannerAPI.planTrip({
      destination: "Sikkim",
      days: 3,
      budget: 30000,
      travel_style: "family"
    });

    setLoading(false);

    if (result.success && result.data) {
      setItinerary(result.data);
    } else {
      setError(result.error || "Failed to plan trip");
    }
  };

  return (
    <div>
      <button onClick={handlePlanTrip} disabled={loading}>
        {loading ? "Planning..." : "Plan My Trip"}
      </button>

      {error && <div className="error">{error}</div>}

      {itinerary && (
        <div className="itinerary">
          <h2>Your Itinerary</h2>
          <pre>{JSON.stringify(itinerary, null, 2)}</pre>
        </div>
      )}
    </div>
  );
}
```

---

## 3. Form Integration (Recommended)

### Complete Form Example

```typescript
import { useState } from "react";
import tripPlannerAPI, {
  getTravelStyleLabel,
  calculateDailyCost,
  parseTravelTips
} from "@/lib/tripPlannerAPI";

export function TripPlannerForm() {
  const [formData, setFormData] = useState({
    destination: "",
    days: 3,
    budget: 30000,
    travel_style: "family" as const
  });

  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");
  const [itinerary, setItinerary] = useState(null);

  const handleChange = (
    e: React.ChangeEvent<HTMLInputElement | HTMLSelectElement>
  ) => {
    const { name, value } = e.target;
    setFormData((prev) => ({
      ...prev,
      [name]: name === "days" || name === "budget" ? parseInt(value) : value
    }));
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    setError("");

    const result = await tripPlannerAPI.planTrip(formData);

    setLoading(false);

    if (result.success && result.data) {
      setItinerary(result.data);
    } else {
      setError(result.error || "Failed to generate itinerary");
    }
  };

  if (itinerary) {
    return (
      <div className="itinerary-result">
        <h2>Your Optimized Itinerary</h2>

        {/* Days Overview */}
        <div className="days-grid">
          {Object.entries(itinerary.plan).map(([day, activities]) => (
            <div key={day} className="day-card">
              <h3>{day}</h3>
              <p className="place-count">{activities.length} places</p>
              <p className="daily-cost">
                {calculateDailyCost(activities).estimate}
              </p>

              {/* Activities for this day */}
              <div className="activities-list">
                {activities.map((activity, idx) => (
                  <div key={idx} className="activity-item">
                    <div className="activity-header">
                      <h4 className="destination-name">{activity.destination}</h4>
                      <span className="time">{activity.timing}</span>
                    </div>
                    <p className="description">{activity.description}</p>
                    <div className="activity-meta">
                      <span className="cost">{activity.estimated_cost}</span>
                      <span className="stay">{activity.stay}</span>
                    </div>
                  </div>
                ))}
              </div>
            </div>
          ))}
        </div>

        {/* Summary Section */}
        <div className="summary-card">
          <h3>Trip Summary</h3>
          <div className="summary-grid">
            <div className="summary-item">
              <span className="label">Total Places</span>
              <span className="value">{itinerary.total_places}</span>
            </div>
            <div className="summary-item">
              <span className="label">Total Distance</span>
              <span className="value">{itinerary.total_distance_km} km</span>
            </div>
            <div className="summary-item">
              <span className="label">Successfully Geocoded</span>
              <span className="value">{itinerary.successfully_geocoded}</span>
            </div>
            <div className="summary-item">
              <span className="label">Optimization Method</span>
              <span className="value">
                {itinerary.optimization_info.method}
              </span>
            </div>
          </div>
        </div>

        {/* Travel Tips */}
        {itinerary.travel_tips && (
          <div className="tips-card">
            <h3>✈️ Travel Tips</h3>
            <p>{itinerary.travel_tips}</p>
          </div>
        )}

        {/* Failed Places (if any) */}
        {itinerary.failed_places.length > 0 && (
          <div className="warning-card">
            <h3>⚠️ Places Not Geocoded</h3>
            <p>
              Couldn't find coordinates for these places:
              {itinerary.failed_places.join(", ")}
            </p>
          </div>
        )}

        {/* Action Buttons */}
        <div className="action-buttons">
          <button
            onClick={() =>
              tripPlannerAPI.exportItineraryAsJSON(itinerary, "my-trip.json")
            }
            className="btn-export"
          >
            Download as JSON
          </button>
          <button
            onClick={() =>
              tripPlannerAPI.exportItineraryAsCSV(itinerary, "my-trip.csv")
            }
            className="btn-export"
          >
            Download as CSV
          </button>
          <button
            onClick={() => tripPlannerAPI.shareViWhatsApp(itinerary)}
            className="btn-share"
          >
            Share on WhatsApp
          </button>
          <button
            onClick={() => tripPlannerAPI.shareViaEmail(itinerary)}
            className="btn-share"
          >
            Share via Email
          </button>
          <button onClick={() => setItinerary(null)} className="btn-back">
            Plan Another Trip
          </button>
        </div>
      </div>
    );
  }

  return (
    <div className="trip-planner-form">
      <h2>Plan Your Perfect Trip</h2>

      {error && <div className="error-message">{error}</div>}

      <form onSubmit={handleSubmit}>
        {/* Destination Input */}
        <div className="form-group">
          <label htmlFor="destination">
            📍 Where do you want to go?
          </label>
          <input
            id="destination"
            name="destination"
            type="text"
            placeholder="e.g., Sikkim, Goa, Kerala"
            value={formData.destination}
            onChange={handleChange}
            required
          />
        </div>

        {/* Days Input */}
        <div className="form-group">
          <label htmlFor="days">
            📅 How many days? ({formData.days} days)
          </label>
          <input
            id="days"
            name="days"
            type="range"
            min="1"
            max="30"
            value={formData.days}
            onChange={handleChange}
          />
          <input
            name="days"
            type="number"
            min="1"
            max="30"
            value={formData.days}
            onChange={handleChange}
            className="days-input"
          />
        </div>

        {/* Budget Input */}
        <div className="form-group">
          <label htmlFor="budget">
            💰 Budget (₹{formData.budget.toLocaleString()})
          </label>
          <input
            id="budget"
            name="budget"
            type="range"
            min="1000"
            max="500000"
            step="5000"
            value={formData.budget}
            onChange={handleChange}
          />
          <input
            name="budget"
            type="number"
            min="1000"
            value={formData.budget}
            onChange={handleChange}
            className="budget-input"
          />
        </div>

        {/* Travel Style Select */}
        <div className="form-group">
          <label htmlFor="travel_style">
            🎯 Travel Style
          </label>
          <select
            id="travel_style"
            name="travel_style"
            value={formData.travel_style}
            onChange={handleChange}
          >
            <option value="budget">Budget Travel</option>
            <option value="family">Family Vacation</option>
            <option value="adventure">Adventure Seeker</option>
            <option value="honeymoon">Honeymoon Package</option>
          </select>
        </div>

        {/* Submit Button */}
        <button
          type="submit"
          disabled={loading || !formData.destination}
          className="btn-submit"
        >
          {loading ? (
            <>
              <span className="spinner"></span>
              Processing...
            </>
          ) : (
            "Generate Itinerary ✈️"
          )}
        </button>
      </form>
    </div>
  );
}
```

---

## 4. Advanced: Real-time Validation

```typescript
export function AdvancedTripPlanner() {
  const [formData, setFormData] = useState({ /* ... */ });
  const [validation, setValidation] = useState({
    destination: "",
    days: "",
    budget: "",
    travel_style: ""
  });

  const validateField = (name: string, value: string | number) => {
    let error = "";

    switch (name) {
      case "destination":
        if (!value || (value as string).trim().length < 2) {
          error = "Destination must be at least 2 characters";
        }
        break;
      case "days":
        if (value < 1 || value > 30) {
          error = "Days must be between 1 and 30";
        }
        break;
      case "budget":
        if (value < 1000) {
          error = "Minimum budget is ₹1000";
        }
        break;
    }

    setValidation((prev) => ({ ...prev, [name]: error }));
  };

  const handleChange = (e: React.ChangeEvent<HTMLInputElement | HTMLSelectElement>) => {
    const { name, value } = e.target;
    const numValue = name === "days" || name === "budget" ? parseInt(value) : value;
    
    setFormData((prev) => ({ ...prev, [name]: numValue }));
    validateField(name, numValue);
  };

  const isFormValid = !Object.values(validation).some((v) => v);

  return (
    <form onSubmit={handleSubmit}>
      {/* ... form fields with validation display ... */}
      <button type="submit" disabled={!isFormValid || loading}>
        Generate Itinerary
      </button>
    </form>
  );
}
```

---

## 5. Styling with Tailwind CSS

### TripPlanner Card Component

```jsx
export function TripPlannerCard() {
  return (
    <div className="rounded-2xl bg-gradient-to-br from-emerald-50 to-teal-50 p-8 shadow-lg">
      <div className="mb-6 flex items-center gap-3">
        <span className="text-4xl">✈️</span>
        <h2 className="text-3xl font-bold bg-gradient-to-r from-emerald-600 to-teal-600 bg-clip-text text-transparent">
          Plan Your Perfect Trip
        </h2>
      </div>

      <div className="space-y-4">
        {/* Form fields here */}
      </div>

      <button className="mt-6 w-full rounded-lg bg-gradient-to-r from-emerald-500 to-teal-500 py-3 font-bold text-white shadow-lg hover:shadow-xl transition-all duration-300">
        Generate Itinerary
      </button>
    </div>
  );
}
```

---

## 6. Error Handling Examples

### Network Error
```
API is not available. Make sure Flask server is running on localhost:5000
```

**Solution:**
```bash
cd "travel chatbot"
python app.py
```

### CORS Error
```
Access to XMLHttpRequest blocked by CORS policy
```

**Solution:** CORS should be enabled in `app.py`. If still having issues:

```python
from flask_cors import CORS

CORS(app)  # Enable CORS for all routes
```

### API Validation Error
```
{
  "error": "Days must be between 1 and 30"
}
```

**Solution:** Validate form input before sending.

---

## 7. Environment Setup

### Development
```env
REACT_APP_API_URL=http://localhost:5000
REACT_APP_ENV=development
```

### Production
```env
REACT_APP_API_URL=https://api.yourdomain.com
REACT_APP_ENV=production
```

---

## 8. Testing the Integration

### Step 1: Start Flask Backend
```bash
cd "travel chatbot"
python app.py
```

### Step 2: Start React Frontend
```bash
cd Himalayasnew
npm run dev
```

### Step 3: Open Browser
```
http://localhost:5173
```

### Step 4: Click "Plan My Trip"

You should see:
1. Form for destination, days, budget, travel_style
2. Loading spinner while processing (5-10 seconds)
3. Detailed itinerary with day-by-day activities
4. Travel tips and optimization info

---

## 9. Debugging Tips

### Check API is Running
```bash
curl http://localhost:5000/health
```

Expected response:
```json
{
    "status": "healthy",
    "timestamp": "2026-03-20T10:30:45.123456",
    "openrouter_configured": true,
    "serper_configured": true,
    "model": "google/gemini-2.0-flash-001"
}
```

### Check API Logs
Look for messages like:
```
[PLAN] Trip Planning Request:
[PLAN] Destination: Sikkim, Days: 3, Budget: 30000
[PLAN] Step 1: Getting AI recommendations...
[GEOCODING] Fetching coordinates for: Tsomgo Lake
[PLAN] ✅ Itinerary complete!
```

### Test API with cURL
```bash
curl -X POST http://localhost:5000/plan-trip \
  -H "Content-Type: application/json" \
  -d '{
    "destination": "Sikkim",
    "days": 3,
    "budget": 30000,
    "travel_style": "family"
  }'
```

### Browser Developer Console
```javascript
// Test directly in console
fetch('http://localhost:5000/plan-trip', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
        destination: 'Sikkim',
        days: 3,
        budget: 30000,
        travel_style: 'family'
    })
})
.then(r => r.json())
.then(d => console.log(d))
.catch(e => console.error(e))
```

---

## 10. Performance Optimization

### Memoize Results
```typescript
import { useMemo } from "react";

export function OptimizedTripPlanner() {
  const memoizedItinerary = useMemo(() => itinerary, [itinerary]);

  return <div>{/* render memoized itinerary */}</div>;
}
```

### Lazy Load Components
```typescript
import { lazy, Suspense } from "react";

const ItineraryView = lazy(() => import("./ItineraryView"));

export function App() {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      <ItineraryView />
    </Suspense>
  );
}
```

### Cache API Responses
```typescript
const cache = new Map();

export async function cachedPlanTrip(request: TripRequest) {
  const key = JSON.stringify(request);
  
  if (cache.has(key)) {
    return { success: true, data: cache.get(key), cached: true };
  }

  const result = await tripPlannerAPI.planTrip(request);
  
  if (result.success && result.data) {
    cache.set(key, result.data);
  }

  return result;
}
```

---

## 11. Troubleshooting Checklist

- [ ] Flask backend is running (`python app.py`)
- [ ] React frontend is running (`npm run dev`)
- [ ] API URL is correct in `.env` or defaults to `localhost:5000`
- [ ] Form validation passes
- [ ] No CORS errors in browser console
- [ ] Network tab shows successful POST request
- [ ] API returns 200 status with valid JSON
- [ ] No missing environment variables (OPENROUTER_API_KEY, SERPER_API_KEY)

---

## 12. Next Steps

1. **Integrate into TripPlanner.tsx**: Replace hardcoded data with API calls
2. **Add Map Visualization**: Display optimized route on map
3. **Implement Caching**: Store itineraries for quick retrieval
4. **Add Sharing Features**: WhatsApp, Email, Instagram sharing
5. **Mobile Optimization**: Responsive design for all devices
6. **Progressive Enhancement**: Show partial results while loading

---

## Support

For API issues, check: `API_DOCUMENTATION.md`

For optimization details, check: `GEOGRAPHIC_OPTIMIZATION_GUIDE.md`

For test examples, run: `python test_optimizer.py`

Happy traveling! 🌍✈️🚀
