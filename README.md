# 🌍 AI Travel Matrix

**Smart AI-Powered Travel Planner for India** with Machine Learning predictions, K-Means clustering, and intelligent budget optimization.

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0-green.svg)](https://flask.palletsprojects.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## ✨ Features

### 🤖 **ML Transport Predictions**
- Random Forest model predicts optimal transport mode (Flight/Train/Bus)
- Based on distance, budget, travelers, and destination

### 🗺️ **K-Means Clustering**
- Intelligently groups places by geographic proximity
- Optimized day-wise itinerary planning

### 💰 **Budget Optimizer**
- AI-powered cost allocation (transport, hotel, food)
- Real-time budget vs actual comparison
- Smart recommendations within budget

### 🌤️ **Live Weather Intelligence**
- Real-time weather forecasts
- AI-generated packing lists based on conditions

### 🍽️ **Food Engine**
- Budget-aware restaurant recommendations
- Google Places API integration
- Photos and ratings

### 💬 **AI Chat Assistant**
- Groq Llama 3 powered travel advisor
- Contextual trip recommendations
- Local tips and insights

### 📊 **Data Visualization**
- Interactive Plotly charts for budget breakdown
- Leaflet maps with OpenStreetMap tiles
- Color-coded day-wise itinerary

## 🚀 Live Demo

🔗 **[Visit AI Travel Matrix](https://ai-travel-matrix.onrender.com)**

## 📸 Screenshots

### Home Page
![Home](docs/home.png)

### Itinerary
![Itinerary](docs/itinerary.png)

## 🛠️ Tech Stack

- **Backend:** Python, Flask
- **ML Models:** scikit-learn (Random Forest, K-Means)
- **APIs:** Google Maps API (Geocoding, Distance Matrix, Places), Groq AI, Open-Meteo
- **Frontend:** JavaScript, Leaflet.js, Plotly.js
- **Styling:** Custom CSS with glassmorphism effects

## 🎯 Installation

### Prerequisites
- Python 3.11+
- Google Maps API Key
- Groq API Key

### Steps

1. **Clone the repository**
```bash
git clone https://github.com/mridul12122/ai-travel-matrix.git
cd ai-travel-matrix
```

2. **Create virtual environment**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Set up environment variables**
Create `.env` file:
```env
GOOGLE_API_KEY=your_google_api_key_here
GROQ_API_KEY=your_groq_api_key_here
```

5. **Run the application**
```bash
python app.py
```

6. **Open browser**
Navigate to `http://localhost:5002`

## 🌐 Deployment

### Deploy on Render

1. Fork this repository
2. Create account on [Render.com](https://render.com)
3. Create new Web Service
4. Connect your GitHub repository
5. Add environment variables (GOOGLE_API_KEY, GROQ_API_KEY)
6. Deploy!

### Environment Variables
```
GOOGLE_API_KEY - Google Maps API key
GROQ_API_KEY - Groq AI API key
PORT - Auto-set by Render
```

## 📊 ML Models

### Transport Prediction Model
- **Algorithm:** Random Forest Classifier
- **Features:** Distance, Budget, Travelers, Destination Type
- **Accuracy:** ~85%
- **Output:** Flight/Train/Bus with cost estimation

### K-Means Clustering
- **Purpose:** Group nearby places for efficient daily itineraries
- **Features:** Latitude, Longitude
- **Clusters:** Dynamic based on trip duration
- **Result:** Optimized day-wise location grouping

## 🎨 Features in Detail

### Smart Itinerary
- Automatic location clustering by day
- Time-slot allocation (start/end times)
- Photo gallery for each place
- Ratings and reviews

### Budget Analysis
- Pie chart visualization
- Category-wise breakdown
- Real-time cost updates
- Over-budget alerts

### Live Map Tracker
- Interactive Leaflet map
- Day-wise color-coded markers
- Place details on click
- OpenStreetMap tiles (free, no watermarks)

### Weather & Packing
- 7-day forecast
- Temperature and rain probability
- AI-generated packing suggestions
- Location-specific recommendations

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Mridul Kumar Chaturvedi**
- GitHub: [@mridul12122](https://github.com/mridul12122)
- LinkedIn: [Mridul Kumar Chaturvedi](https://www.linkedin.com/in/mridul12122)
- Email: mridul12122@gmail.com

## 🙏 Acknowledgments

- Google Maps Platform for location APIs
- Groq for AI chat capabilities
- Open-Meteo for weather data
- OpenStreetMap for free map tiles
- scikit-learn for ML algorithms

## 📧 Contact

For questions or feedback, reach out at: **mridul12122@gmail.com**

---

**Made with ❤️ and AI by Mridul Kumar Chaturvedi**
