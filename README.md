# AI Travel Planning Assistant 🌍✈️

A modern, interactive travel planning assistant powered by Google's Gemini AI. This application helps users create detailed travel plans through a conversational interface, with features for saving and sharing itineraries.

![Travel Planning Assistant](https://images.unsplash.com/photo-1488646953014-85cb44e25828?auto=format&fit=crop&q=80&w=1200)

## 🌟 Features

- **Interactive Chat Interface**: Guided conversation to gather travel preferences
- **AI-Powered Planning**: Generates comprehensive travel plans using Google's Gemini AI
- **Save & Share**: Save your favorite travel plans and share them with others
- **Responsive Design**: Beautiful, modern UI that works on all devices
- **Real-time Updates**: Smooth animations and transitions for a polished user experience

## 🛠️ Technology Stack

- **Frontend Framework**: React 18 with TypeScript
- **Styling**: Tailwind CSS
- **AI Integration**: Google Generative AI (Gemini)
- **UI Components**: 
  - Framer Motion for animations
  - Lucide React for icons
  - React Markdown for content rendering

## 🚀 Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd travel-planning-assistant
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the root directory and add your Google AI API key:
```env
VITE_GOOGLE_AI_API_KEY=your_api_key_here
```

4. Start the development server:
```bash
npm run dev
```

## 💡 Usage

1. **Start a New Chat**
   - The assistant will guide you through a series of questions about your travel plans
   - Answer questions about destination, dates, budget, group size, and travel preferences

2. **Generate Travel Plan**
   - After answering all questions, the AI will generate a detailed travel plan
   - The plan includes itinerary, accommodations, transportation, attractions, and budget breakdown

3. **Save and Share**
   - Save interesting travel plans for future reference
   - Share plans with friends and family using the share button
   - Plans can be copied to clipboard or shared via native sharing options

## 🎨 UI Components

The application features a modern, dark-themed UI with:
- Gradient backgrounds
- Glassmorphism effects
- Smooth animations
- Responsive layout
- Interactive buttons and inputs

## 📱 Mobile Support

The application is fully responsive and supports:
- Touch interactions
- Native share functionality on mobile devices
- Optimized layout for different screen sizes

## 🔒 Security

- API keys are properly secured using environment variables
- No sensitive data is stored in local storage
- Share functionality uses native APIs when available

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Google Generative AI for powering the travel planning suggestions
- Unsplash for travel imagery
- The React and Vite communities for excellent tools and documentation

## 🐛 Known Issues

- Share functionality might vary across different browsers and platforms
- AI response time may vary based on server load and complexity of the travel plan

## 🔮 Future Enhancements

- [ ] Multiple language support
- [ ] Export plans to PDF
- [ ] Integration with travel booking APIs
- [ ] Collaborative planning features
- [ ] Offline support