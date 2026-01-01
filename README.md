# LexiBuddy  
## The AI Companion for Neurodivergent Learning  
**Turning learning anxiety into a learning adventure.**

LexiBuddy is an adaptive, AI-powered educational platform designed specifically for students with Dyslexia and Dyscalculia.  
Unlike static textbooks, LexiBuddy uses Generative AI to tailor content, difficulty, and visual aids in real time, creating a personalized learning environment that grows with the student.

---

## Key Features

### Adaptive AI Engine
- **Personalized Content**  
  Uses Google Gemini 1.5 Flash to generate unique stories and math puzzles based on the user’s reading level and interests.
- **Dynamic Difficulty**  
  The Learning Loop analyzes quiz performance history to automatically adjust the complexity of future lessons.

---

### Visual Learning Support
- **AI Visualizer**  
  Integrated with Google Imagen 3, allowing students to instantly generate 3D-style illustrations for abstract concepts or difficult text passages.
- **Visual Math**  
  Converts numerical problems into emoji-based visual puzzles to aid dyscalculic learners.

---

### The Writing Lab
- **Magic Polish**  
  A safe, judgment-free writing space where spelling and grammar errors are corrected with gentle, educational feedback rather than silent fixes  
  (e.g., “Remember, ‘ph’ makes the ‘f’ sound!”).
- **Spark Idea**  
  Generates fun, level-appropriate writing prompts to help overcome writer’s block.

---

### Accessibility First
- **Dyslexia-Friendly Mode**  
  One-click toggle for the OpenDyslexic font family.
- **Visual Stress Relief**  
  Customizable warm color overlays to reduce glare and visual distortion.
- **Text-to-Speech**  
  Native browser integration to read any lesson or quiz question aloud.

---

### Gamified Progress
- **Coach’s Corner**  
  An AI agent that analyzes user streaks and XP to provide personalized motivational coaching.
- **Leaderboards and Badges**  
  Tracks progress with XP, streaks, and unlockable achievements.

---

## Tech Stack

**Frontend**
- React.js (Vite)

**Styling**
- Tailwind CSS

**Icons**
- Lucide React

**AI Integration**
- LLM: Google Gemini 1.5 Flash (REST API)
- Image Generation: Google Imagen 3 (REST API)

**State Management**
- React Hooks (useState, useEffect)

**Persistence**
- Local Storage (no backend required for demo)

---

## Getting Started

Follow these steps to run LexiBuddy locally.

### Prerequisites
- Node.js (v16+)
- npm or Yarn
- Google AI Studio API Key

---

## Installation

### Clone the repository
```bash
git clone https://github.com/yourusername/lexibuddy.git
cd lexibuddy
````

### Install dependencies

```bash
npm install
```

### Configure API Key

Open `src/App.jsx` and locate the API key constant:

```js
const apiKey = "YOUR_GOOGLE_GEMINI_API_KEY_HERE";
```

**Note:** For production use, environment variables (`.env`) should be used instead.

---

### Run the application

```bash
npm run dev
```

Open your browser and navigate to:

```
http://localhost:5173
```

---

## Screenshots

* Dashboard
* Lessons View
* Quiz Mode

---

## Contributing

Contributions are welcome.

1. Fork the project
2. Create your feature branch

   ```bash
   git checkout -b feature/AmazingFeature
   ```
3. Commit your changes

   ```bash
   git commit -m "Add some AmazingFeature"
   ```
4. Push to the branch

   ```bash
   git push origin feature/AmazingFeature
   ```
5. Open a Pull Request

---

## License

Distributed under the MIT License. See the LICENSE file for more information.
