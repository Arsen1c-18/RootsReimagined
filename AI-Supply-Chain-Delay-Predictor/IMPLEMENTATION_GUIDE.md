# Implementation Guide

This guide outlines the 4-day build plan, architectural structure, API endpoints, and AI logic for the AI Supply Chain Delay Predictor prototype.

## 📅 4-Day Build Plan

### Day 1: Foundation
- [ ] Setup React frontend with Tailwind CSS
- [ ] Setup FastAPI Python backend
- [ ] Build basic form UI (Origin, Destination, Vehicle, ETA)
- [ ] Create basic API health endpoints

### Day 2: Integrations
- [ ] Integrate Google Maps API for routing
- [ ] Integrate OpenWeather API for condition tracking
- [ ] Show selected routes on the map interface

### Day 3: AI & Machine Learning
- [ ] Build ML model (XGBoost) for delay prediction
- [ ] Create `/predict-delay` endpoint
- [ ] Implement Gemini API explanation prompts

### Day 4: Polish
- [ ] Final UI polish and dashboard styling
- [ ] Add charts and data visualization
- [ ] Test core flows with different scenarios
- [ ] Prepare demo script

## 🏗️ UI Structure

**Page 1: Dashboard**
- Shipment list
- Risk indicators
- Alerts

**Page 2: Prediction Form**
- Origin
- Destination
- Vehicle Type
- ETA
- Submit button

**Page 3: Result Page**
- Delay Score & Risk Level
- Reason for delay
- Suggested Route
- Interactive Map

## 🔌 API Endpoints

- `GET /health`: Check service status
- `GET /shipments`: Retrieve list of active shipments
- `POST /predict-delay`: Calculate risk score and estimated delay
- `POST /suggest-route`: Calculate alternate paths based on constraints

### Example `/predict-delay` Response:
```json
{
  "risk_score": 82,
  "risk_level": "High",
  "reason": "Heavy rain + traffic congestion",
  "eta_delay": "3 hours",
  "alternate_route": "Mumbai > Kota > Delhi"
}
```

## 🧠 ML Model Options

**Recommended MVP Model:** XGBoost

**Input Features:**
- Distance
- Current speed
- Rain %
- Traffic score
- Route history
- Day of week
- Hour
- Congestion level

**Output:**
- Delay probability
- ETA increase

## 🤖 AI Prompts (Gemini)

**Prompt 1: Delay Prediction**
> Shipment route: [Origin] to [Destination]  
> Weather: [Weather conditions]  
> Traffic: [Traffic level]  
> Vehicle: [Type]  
> ETA: [Hours]  
> Predict: 1. Delay risk %, 2. Reason, 3. ETA impact, 4. Recommended action

**Prompt 2: Route Suggestion**
> Current route has high traffic and weather disruption.  
> Suggest: 1. Better alternate route, 2. Lower-risk path, 3. Time savings estimate

**Prompt 3: Manager Summary**
> Summarize shipment risk in one short paragraph for operations manager.

## 🧪 Testing Strategy

Make sure your outputs are clear.
*Bad:* "Delay possible"
*Good:* "82% delay risk due to rain near Jaipur and congestion entering Delhi. Estimated delay: 3 hours. Suggested reroute via Kota corridor."

1. **Case 1 (Low Risk):** Clear weather + low traffic. Expected: Low risk.
2. **Case 2 (High Risk):** Storm + highway congestion. Expected: High risk.
3. **Case 3 (Validation):** Invalid city names. Expected: Input validation error.
4. **Case 4 (Accuracy):** Very long route. Expected: Accurate ETA estimate.
