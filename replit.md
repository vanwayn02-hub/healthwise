# HealthWise Assistant - Personal Health Companion

## Overview
HealthWise Assistant is a comprehensive web-based health management application that provides AI-powered health consultations, personalized health profile management, medication reminders, and symptom analysis. Built with modern web technologies and powered by OpenAI GPT-5, it offers users a trustworthy and supportive health companion while maintaining proper medical disclaimers.

## Purpose
- Provide accessible health information and guidance through AI-powered consultations
- Help users track and manage their personal health profiles
- Offer medication reminder functionality to improve medication adherence
- Analyze symptoms and provide general health recommendations with appropriate severity assessments

## Current State
The application is fully functional with all MVP features implemented:
- User authentication via Replit Auth (Google login and email/password)
- Complete health profile management with allergies, conditions, and medications tracking
- AI-powered health consultations using OpenAI GPT-5
- Medication reminder system with customizable schedules
- Symptom checker with severity assessment
- Clean, professional medical-themed UI following Material Design principles
- PostgreSQL database for persistent data storage

## Tech Stack

### Frontend
- React 18 with TypeScript
- Wouter for routing
- TanStack Query for data fetching and state management
- Shadcn UI components with Tailwind CSS
- Lucide React for icons
- Responsive design with mobile support

### Backend
- Node.js with Express
- TypeScript
- PostgreSQL (Neon) via Drizzle ORM
- Replit Auth (OpenID Connect) for authentication
- OpenAI GPT-5 for AI-powered features
- Session management with connect-pg-simple

### Database Schema
- `users` - User authentication and profile data
- `health_profiles` - Personal health information (age, gender, metrics, conditions)
- `consultations` - AI consultation history with message threads
- `medication_reminders` - Medication schedules and reminders
- `sessions` - Authentication session storage

## Key Features

### 1. Authentication System
- Replit Auth integration with Google and email/password support
- Secure session management
- Protected routes and API endpoints
- User profile with avatar support

### 2. Health Profile Management
- Personal information (age, gender, blood type)
- Physical metrics (height, weight)
- Medical history (allergies, chronic conditions, current medications)
- Tag-based input for easy data entry

### 3. AI Health Consultations
- GPT-5 powered conversational interface
- Personalized responses based on user health profile
- Automatic medical disclaimers on all responses
- Conversation history storage
- Context-aware recommendations

### 4. Medication Reminders
- Customizable medication schedules
- Multiple times per day support
- Frequency options (daily, twice daily, weekly, as needed)
- Active/inactive toggle
- Start and end date configuration
- Notes and dosage tracking

### 5. Symptom Checker
- AI-powered symptom analysis
- Severity assessment (low, medium, high)
- Personalized recommendations based on user profile
- Clear warning system for urgent medical attention
- Comprehensive medical disclaimers

## Project Structure
```
client/
  src/
    components/        # Reusable UI components
      ui/             # Shadcn UI components
      layout.tsx      # Main navigation layout
      medical-disclaimer.tsx
    pages/            # Route pages
      landing.tsx     # Public landing page
      dashboard.tsx   # Main dashboard
      profile.tsx     # Health profile management
      consultation.tsx # AI chat interface
      consultations.tsx # Consultation history
      reminders.tsx   # Medication reminders
      symptom-checker.tsx
    hooks/            # Custom React hooks
      useAuth.ts      # Authentication hook
    lib/              # Utilities
      queryClient.ts  # TanStack Query setup
      authUtils.ts    # Auth error handling
server/
  routes.ts           # API endpoints
  storage.ts          # Database operations
  replitAuth.ts       # Authentication middleware
  openai.ts           # OpenAI integration
  db.ts               # Database connection
shared/
  schema.ts           # Drizzle schema and types
```

## API Endpoints

### Authentication
- `GET /api/login` - Initiate login flow
- `GET /api/logout` - Log out user
- `GET /api/callback` - OAuth callback
- `GET /api/auth/user` - Get current user

### Health Profile
- `GET /api/health-profile` - Get user's health profile
- `POST /api/health-profile` - Create health profile
- `PUT /api/health-profile` - Update health profile

### Consultations
- `GET /api/consultations` - Get all consultations
- `POST /api/chat` - Send message and get AI response

### Medication Reminders
- `GET /api/medication-reminders` - Get all reminders
- `POST /api/medication-reminders` - Create reminder
- `PUT /api/medication-reminders/:id` - Update reminder
- `DELETE /api/medication-reminders/:id` - Delete reminder
- `PATCH /api/medication-reminders/:id/toggle` - Toggle active status

### Symptom Analysis
- `POST /api/analyze-symptoms` - Analyze symptoms

## Design System
Following the design_guidelines.md:
- Medical-themed teal and white color scheme (primary: HSL 197 92% 35%)
- Inter font for UI, Poppins for headings
- Consistent spacing (p-4 for standard, p-6 for cards, p-8 for sections)
- Material Design 3 principles for trustworthy aesthetic
- High contrast for accessibility
- Responsive breakpoints: mobile, tablet (md), desktop (lg)

## Medical Disclaimer Integration
All health-related AI responses automatically include medical disclaimers to ensure users understand:
- Information is educational, not diagnostic
- Always consult healthcare providers for serious concerns
- The app is a supportive tool, not a replacement for professional care

## Recent Changes
- Initial MVP implementation completed
- Full database schema deployed
- All frontend components built with design system
- Backend API endpoints implemented
- OpenAI GPT-5 integration active
- Replit Auth fully configured
- Responsive design across all pages

## Development Commands
- `npm run dev` - Start development server
- `npm run db:push` - Push schema changes to database
- `npm run build` - Build for production

## Environment Variables
- `DATABASE_URL` - PostgreSQL connection string
- `OPENAI_API_KEY` - OpenAI API key for GPT-5
- `SESSION_SECRET` - Session encryption key
- `REPL_ID` - Replit application ID
- `ISSUER_URL` - OIDC issuer URL (defaults to Replit)

## Security Considerations
- All routes requiring authentication use `isAuthenticated` middleware
- User data is isolated by userId
- Session management with secure cookies
- Password not stored (handled by Replit Auth)
- API keys stored as secrets

## User Preferences
- Clean, professional medical UI
- Teal/blue medical color scheme
- Material Design patterns
- High accessibility standards
- Mobile-first responsive design

## Future Enhancements (Next Phase)
- Email/push notifications for medication reminders
- Conversation history search and filtering
- Knowledge base with health tips and FAQs
- Export consultation history
- Advanced symptom checker with severity trends
