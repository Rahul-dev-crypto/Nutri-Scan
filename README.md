# 🍎 NutriScan - AI Calorie Tracker

An intelligent web application that analyzes food images and provides detailed nutritional information using AI-powered image recognition.

## ✨ Features

- **AI-Powered Food Recognition**: Upload or drag-and-drop food images for instant analysis
- **Detailed Nutrition Breakdown**: Get comprehensive calorie, protein, carbs, and fat information for each detected food item
- **AI Health Coach**: Receive personalized nutrition advice and healthy eating recommendations
- **Meal History**: Track your analyzed meals with local storage (up to 10 recent meals)
- **Beautiful UI**: Modern, responsive design with animated 3D particle background
- **Real-time Analysis**: Fast processing using Groq's Llama vision model

## 🚀 Live Demo

[View Live Demo](https://calorie-efb43.web.app) *(if deployed)*

## 🛠️ Technologies Used

- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **3D Graphics**: Three.js for animated particle background
- **AI/ML**: Groq API with Llama 4 Scout vision model
- **Image Hosting**: ImgBB API
- **Hosting**: Firebase Hosting
- **Storage**: LocalStorage for meal history

## 📋 Prerequisites

To run this project, you'll need:

- A modern web browser
- API Keys:
  - [Groq API Key](https://console.groq.com/) - for AI food analysis
  - [ImgBB API Key](https://api.imgbb.com/) - for image hosting

## 🔧 Setup & Installation

1. Clone the repository:
```bash
git clone https://github.com/Rahul-dev-crypto/Nutri-Scan.git
cd Nutri-Scan
```

2. Configure your API keys:
   - Open `index.html` in a text editor
   - Find the API key section (around line 900)
   - Replace the placeholder values with your actual API keys:
     - Get your [Groq API Key](https://console.groq.com/)
     - Get your [ImgBB API Key](https://api.imgbb.com/)
   - Also update the Firebase configuration with your Firebase project credentials

⚠️ **IMPORTANT**: Never commit your actual API keys to GitHub. Keep them secure!

3. Open `index.html` in your browser or use a local server:
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve
```

4. Navigate to `http://localhost:8000` in your browser

## 🎯 Usage

1. **Upload Image**: Click the upload area or drag-and-drop a food image
2. **Analyze**: Click "Analyze Image" to process the food
3. **View Results**: See detailed nutrition breakdown and AI health advice
4. **Track History**: View your meal history in the bottom section
5. **Take Another**: Click "Take Another Image" to analyze more food

## 📱 Features in Detail

### Meal Summary
- Total calories, carbs, protein, and fat for the entire meal
- Color-coded macronutrient display

### Detailed Breakdown
- Individual nutrition information for each detected food item
- Per-item calorie and macronutrient breakdown

### AI Health Coach
- Personalized nutrition advice based on detected foods
- Healthy eating tips and portion control recommendations
- Balanced diet suggestions

### Meal History
- Stores up to 10 recent meal analyses
- Click any history item to view past analysis
- Delete individual entries or clear all history
- Persistent storage using browser LocalStorage

## 🎨 Design Features

- Glassmorphism UI design
- Animated 3D particle background using Three.js
- Smooth animations and transitions
- Fully responsive layout for mobile and desktop
- Custom scrollbar styling
- Drag-and-drop file upload

## 🔒 Privacy

- All meal data is stored locally in your browser
- No data is sent to external servers except for image analysis
- Images are temporarily hosted on ImgBB for AI processing

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 👨‍💻 Author

Rahul
- GitHub: [@Rahul-dev-crypto](https://github.com/Rahul-dev-crypto)

## 🙏 Acknowledgments

- Groq for providing the AI vision API
- ImgBB for image hosting services
- Three.js for 3D graphics capabilities
- Firebase for hosting infrastructure

---

Made with ❤️ and AI
