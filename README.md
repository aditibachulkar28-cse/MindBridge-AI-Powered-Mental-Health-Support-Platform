# MindBridge – AI-Powered Mental Health Support Platform

An accessible mental health support platform designed to support individuals with cognitive disabilities and their caregivers through AI-powered conversations, emotion tracking, mood analytics, calming activities, and personalized support.

## Project Overview

MindBridge is a comprehensive mental health support platform designed to make emotional wellness support more accessible, interactive, and user-friendly.

The platform provides users with tools to record their emotional states, understand their mood patterns, interact with an AI companion, and participate in calming activities.

It also focuses on caregiver support, accessibility, and crisis awareness to create a supportive digital environment.

MindBridge combines modern frontend technologies with serverless backend services to provide an interactive and flexible application experience.

## Key Features

### 1. Emotion Check-In
- Record daily emotional states using simple emoji-based mood selection.
- Select emotional intensity levels.
- Add contextual information about emotional experiences.
- View AI-generated mood insights.

### 2. AI Companion Chat
- Interactive AI-powered conversational interface.
- Supportive conversations focused on emotional wellness.
- Conversation starter suggestions.
- Context-aware interaction components.
- Crisis detection and emergency support interface.

### 3. Mood Tracking and Analytics
- Record daily mood information.
- Monitor emotional patterns over time.
- Visualize emotional progress.
- Identify changes in mood and emotional intensity.

### 4. Calming Activities Hub
- Guided breathing exercises.
- Mindfulness and relaxation activities.
- Emotion-based activity selection.
- Progress tracking.
- Video-based activities.

### 5. Caregiver Support
- Caregiver-oriented support features.
- Monitoring and alert functionality described in the project design.
- Support for understanding emotional patterns.
- User-controlled information sharing.

### 6. Demo Experience
- Interactive platform demonstration.
- AI capability showcase.
- Mood selection demonstration.
- Context and intensity selection.
- AI insight demonstration.

### 7. Accessibility and Privacy
- User-friendly navigation.
- Accessible interface design.
- Support-oriented interaction components.
- Privacy-focused data handling.
- Local fallback functionality.

## Technologies Used

| Technology | Purpose |
|---|---|
| React.js 18 | Frontend development |
| JavaScript | Application functionality |
| Vite | Development server and build tool |
| Tailwind CSS | Responsive styling |
| React Router DOM | Application navigation |
| Redux Toolkit | State management |
| Supabase | Database and authentication services |
| Google Gemini API | AI companion integration |
| Resend | Email service integration |
| Recharts | Data visualization |
| Framer Motion | UI animations |
| Lucide React | Icons |
| Axios | HTTP requests |

## System Architecture

MindBridge follows a React-based single-page application architecture with serverless backend services.

### Frontend Architecture

The frontend is developed using React and consists of reusable components, hooks, pages, and navigation modules.

Main responsibilities include:
- Rendering the user interface.
- Managing application navigation.
- Handling mood check-ins.
- Displaying mood analytics.
- Supporting AI companion interactions.
- Providing calming activities.

### Backend Architecture

The application uses Supabase for backend services.

The architecture also supports external integrations such as:
- Google Gemini API for AI-related functionality.
- Resend for email-related functionality.

### Data Management

The application supports two data-handling approaches:

- Supabase PostgreSQL for configured backend storage.
- Browser localStorage for demo and fallback functionality.

## Application Workflow

1. **User Access:** Users access the MindBridge platform.
2. **Emotion Check-In:** Users record their current emotional state.
3. **Mood Analysis:** The platform provides mood-related insights.
4. **AI Companion:** Users interact with the AI companion.
5. **Calming Activities:** Users explore suitable relaxation activities.
6. **Mood Journey:** Users visualize their emotional progress.
7. **Support:** Users can access crisis-related resources and support interfaces.

## Project Structure

```text
MindBridge/
│
├── public/
│   ├── assets/
│   │   └── images/
│   ├── favicon.ico
│   ├── manifest.json
│   └── robots.txt
│
├── src/
│   ├── components/
│   │   ├── navigation/
│   │   └── ui/
│   │
│   ├── hooks/
│   │   ├── useLocalMoodTracking.js
│   │   └── useMoodTracking.js
│   │
│   ├── lib/
│   │   └── supabase.js
│   │
│   ├── pages/
│   │   ├── ai-companion-chat/
│   │   ├── calming-activities-hub/
│   │   ├── demo-experience/
│   │   ├── emotion-check-in-portal/
│   │   ├── homepage/
│   │   ├── mood-journey-visualizer/
│   │   └── platform-explanation-center/
│   │
│   ├── Routes.jsx
│   ├── app.jsx
│   └── index.jsx
│
├── .env.example
├── .gitignore
├── index.html
├── package.json
├── package-lock.json
├── postcss.config.js
├── tailwind.config.js
├── vite.config.js
└── README.md
```

## Installation and Setup

### Prerequisites

- Node.js (v14 or above).
- npm or Yarn.
- Visual Studio Code or another code editor.
- Modern web browser.

### Step 1: Clone the Repository

```bash
git clone <your-github-repository-url>
```

### Step 2: Navigate to the Project Directory

```bash
cd MindBridge
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Configure Environment Variables

Create a `.env` file in the project root directory using `.env.example` as the reference.

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key

VITE_GEMINI_API_KEY=your_gemini_api_key
VITE_RESEND_API_KEY=your_resend_api_key
```

Configure the relevant credentials for external services you intend to use.

Keep private API credentials out of your public GitHub repository. Client-side Vite variables are exposed to the browser, so privileged API keys must be handled through a secure backend.

### Step 5: Start the Development Server

```bash
npm run dev
```

### Step 6: Open the Application

Open the URL displayed in your terminal. The default Vite development URL is:

```text
http://localhost:5173
```

## Available Commands

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm start` | Start Vite development server |
| `npm run build` | Build application for production |
| `npm run preview` | Preview production build |
| `npm run serve` | Preview production build |

## Main Application Modules

| Module | Description |
|---|---|
| Homepage | Introduction and main platform navigation |
| Emotion Check-In Portal | Record emotions and emotional intensity |
| AI Companion Chat | Interactive AI conversation interface |
| Mood Journey Visualizer | View emotional patterns and progress |
| Calming Activities Hub | Access breathing and mindfulness activities |
| Demo Experience | Explore interactive platform demonstrations |
| Platform Explanation Center | Understand platform capabilities |

## Backend and External Integrations

### Supabase
Used for configured database and authentication services.

### Google Gemini
Supports AI-related conversational functionality when configured.

### Resend
Provides email service integration when configured.

### Local Storage
Supports local mood tracking and fallback functionality.

Some external integrations have fallback behavior, allowing selected demonstration features to work without configured external service credentials.

## Advantages

- Provides a centralized mental wellness support platform.
- Combines mood tracking and AI-assisted conversations.
- Encourages emotional awareness.
- Offers guided relaxation and mindfulness activities.
- Provides an accessible and interactive user experience.
- Supports caregiver-oriented features.
- Uses reusable React components.
- Supports flexible backend and local fallback approaches.

## Current Limitations

- AI functionality depends on external service configuration.
- Supabase features require appropriate project credentials and configuration.
- Local storage is browser-specific and does not automatically synchronize across devices.
- AI-generated responses are not a replacement for professional mental healthcare.
- Crisis detection should not be treated as a guaranteed emergency monitoring service.
- Production deployment requires appropriate privacy, security, and data protection measures.

## Future Enhancements

- Improve personalized AI recommendations.
- Expand caregiver dashboard functionality.
- Introduce more advanced mood analytics.
- Add additional guided wellness activities.
- Improve real-time notifications.
- Strengthen privacy and security mechanisms.
- Add multilingual support.
- Enhance accessibility for different user needs.
- Improve mobile application compatibility.
- Introduce additional personalization features.

## Learning Outcomes

Through this project, we gained practical experience in:

- React application development.
- Component-based architecture.
- Frontend state management.
- React Router navigation.
- Tailwind CSS styling.
- API integration.
- Supabase backend integration.
- AI-powered application development.
- Data visualization.
- Responsive and accessible interface development.

## Conclusion

MindBridge aims to make mental wellness support more accessible through AI-assisted conversations, emotion tracking, mood analytics, and calming activities.

By combining React, modern frontend technologies, Supabase, and AI integrations, the project demonstrates how technology can be used to develop an interactive and supportive mental wellness platform.

---

**Project Name:** MindBridge  
**Domain:** AI and Mental Wellness  
**Frontend:** React.js, JavaScript, Tailwind CSS  
**Backend:** Supabase  
**AI Integration:** Google Gemini  
**Build Tool:** Vite  
