# ✈️ AI Travel Planner
AI-powered travel planner using Google Gemini API and DuckDuckGo Search to validate destinations, calculate budgets, and generate personalized travel itineraries.

## 📌 Project Overview

The **AI Travel Planner** is an intelligent travel-planning application built using Python and Google's Gemini AI.

It helps users generate personalized travel plans based on their destination, travel duration, total budget, and personal interests.

The application uses DuckDuckGo Search to find destination information and Gemini AI to generate a customized travel itinerary.

## 🎯 Project Objectives

- Validate whether the entered travel destination can be verified.
- Search for tourist attractions and travel information.
- Calculate the daily travel budget.
- Generate a day-wise travel itinerary.
- Recommend popular tourist attractions.
- Suggest local food and transportation options.
- Generate personalized travel recommendations based on user interests.

## 🛠️ Technologies Used

| Technology                    | Purpose                    |
| ----------------------------- | -------------------------- |
| Python                        | Core programming language  |
| Google Gemini API             | AI-powered travel planning |
| Gemini 3.5 Flash              | AI text generation model   |
| DuckDuckGo Search (DDGS)      | Internet search            |
| Google GenAI SDK              | Gemini API integration     |
| Getpass                       | Secure API key input       |
| Google colab/Juypter Notebook | Development environment    |

## ⚙️ Features

### 1. Destination Validation

- Checks the entered destination using DuckDuckGo search.
- Identifies destinations that cannot be verified.
- Prevents the travel planner from proceeding when validation fails.

### 2. Internet Search

- Searches for tourist attractions.
- Retrieves relevant travel information.
- Displays website links and descriptions.

### 3. Budget Calculator

- Accepts total travel budget.
- Calculates daily spending limits.
- Validates budget and travel duration.

**Formula:**

Daily Budget = Total Budget / Number of Days

### 4. AI Itinerary Generator

- Creates a day-wise travel schedule.
- Supports travel plans from 1 to 30 days.
- Generates destination-specific recommendations.

### 5. Personalized Travel Recommendations

- Tourist attractions
- Local food recommendations
- Transportation options
- Budget-conscious suggestions
- Personalized travel experiences

## 🔄 Project Workflow

1. User enters the destination.
2. DuckDuckGo validates the destination through search results.
3. If the destination cannot be verified, an error message is displayed.
4. User enters the number of travel days.
5. User enters the total budget.
6. User enters personal interests.
7. Gemini AI processes the travel requirements.
8. Search, budget calculation, and itinerary functions provide relevant information.
9. The AI generates the final personalized travel plan.

## 📂 Project Structure

```text
AI-Travel-Planner/
│
├── AI_Travel_Planner(GenAi).ipynb
└── README.md
```

## 📦 Installation

**Step 1: Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2: Navigate to the project directory**

```bash
cd AI-Travel-Planner(GenAi)
```

**Step 3: Install required libraries**

```bash
pip install -U google-genai ddgs
```

**Step 4: Configure Gemini API**

Get your API key from:

[https://aistudio.google.com/apikey](https://aistudio.google.com/apikey)

Enter the API key securely when prompted by the application.

**Step 5: Run in Google Colab by Changing Run time as GPU&#x20;**

```bash
Google colab by Changing Run time as GPU
```

Open `AI_Travel_Planner(GenAi).ipynb` and execute the cells.

## 💻 Sample Input

```text
Enter destination: Paris
Enter number of days: 5
Enter total budget: 50000
Enter your interests: Food, sightseeing, shopping
```

## 📊 Sample Output

```text
========== YOUR TRAVEL PLAN ==========

Destination: Paris

Duration: 5 Days

Budget: 50000

Daily Budget: 10000

Day 1: Explore popular attractions.
Day 2: Visit museums and historical places.
Day 3: Explore local food and restaurants.
Day 4: Shopping and sightseeing.
Day 5: Explore remaining attractions.

Additional Recommendations:
- Popular tourist attractions
- Local food recommendations
- Transportation options
- Budget-friendly suggestions
```

*Note: Actual recommendations are generated dynamically by Gemini AI.*

## 🔐 API Key Security

- Never upload your Gemini API key to GitHub.
- Use `getpass()` to enter your API key securely.
- Do not hardcode API keys in your source code.
- Consider using environment variables for production applications.

## 🚀 Future Improvements

- Integrate Google Maps API for navigation.
- Add hotel and flight recommendations.
- Integrate real-time weather information.
- Add hotel price comparison.
- Add a Streamlit-based user interface.
- Implement database storage for previous travel plans.
- Add more reliable destination verification using a geographic database.
- Add real-time travel expense tracking.

## 📚 Learning Outcomes

Through this project, I learned:

- Python functions and modular programming.
- API integration using Google's Gemini SDK.
- Large Language Model (LLM) integration.
- Internet searching using DuckDuckGo.
- AI agent tool calling and automatic function execution.
- Input validation and exception handling.
- Budget calculations and itinerary generation.
- Building an AI-powered application.
