# ai-travel-itinerary-generator
AI Travel Agent
# AI Travel Itinerary Generator  
A full-stack **Next.js + OpenAI** application that generates personalized, day-by-day travel itineraries based on user preferences such as destination, dates, trip type, budget, interests, and dietary needs.

---

## ✈️ Features
- **AI-generated travel plans** with morning/afternoon/evening breakdown  
- **Customizable inputs**: destination, dates, trip type, budget, pace  
- **Interest-based suggestions** (food, nightlife, outdoors, shopping, museums, etc.)  
- **Dietary filtering** (vegan-friendly, vegetarian, halal, etc.)  
- Clean, responsive **UI built with Tailwind CSS**  
- Serverless **API route using OpenAI Chat Completions**

---

## 🖥️ Demo Screenshot 

---

## 🛠️ Tech Stack
- **Next.js 14** (App Router)  
- **React**  
- **Tailwind CSS**  
- **OpenAI API**  
- **JavaScript (ES2023)**  

---

## 📂 Project Structure

├── app
│ ├── api
│ │ └── itinerary
│ │ └── route.js # API endpoint for AI itinerary generation
│ └── page.jsx # Main page UI
│
├── components
│ ├── ItineraryForm.jsx # User input form
│ └── ItineraryResult.jsx # Output display
│
├── lib
│ └── buildPrompt.js # AI prompt builder
│
├── public # Static assets
└── README.md


---

## Getting Started

### **1️⃣ Clone the repository**
```bash
git clone https://github.com/your-username/ai-travel-itinerary-generator.git
cd ai-travel-itinerary-generator

2️⃣ Install dependencies
npm install

3️⃣ Add environment variables
Create a file named .env.local in the project root:
OPENAI_API_KEY=your_api_key_here

4️⃣ Run the development server
npm run dev

```
---

API Details
Endpoint

POST /api/itinerary

Payload Example

{
  "destination": "Atlanta, GA",
  "startDate": "2025-02-20",
  "endDate": "2025-02-23",
  "tripType": "couple",
  "budgetLevel": "medium",
  "pace": "balanced",
  "interests": ["Food", "Nightlife"],
  "dietaryPreference": "vegan-friendly"
}

Response
{
  "itinerary": "Day 1: Morning at ... etc..."
}

---

📘 How It Works

User submits trip details via the form

The data is sent to the /api/itinerary route

The server generates a detailed prompt using buildPrompt.js

OpenAI returns a structured itinerary

The frontend displays the result with preserved formatting

---




