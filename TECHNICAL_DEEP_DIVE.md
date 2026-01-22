# AI Mock Interview Platform - Technical Deep Dive
## Comprehensive Architecture & Implementation Guide

---

## 1. Executive Technology Stack Audit

### Core Framework & Build Tools

**React 18.3.1** (`src/App.tsx`, `src/main.tsx`)
- **Where**: Entire frontend application
- **Why**: Industry-standard UI library with hooks, component composition, and strong ecosystem
- **How**: Initialized via `createRoot` in `main.tsx` with `StrictMode` for development checks

**TypeScript 5.6.2** (`tsconfig.json`, `tsconfig.app.json`)
- **Where**: All source files (`src/**/*.ts`, `src/**/*.tsx`)
- **Why**: Type safety, better IDE support, reduced runtime errors
- **How**: Configured with path aliases (`@/*` → `./src/*`) for cleaner imports

**Vite 6.0.5** (`vite.config.ts`)
- **Where**: Build tool and dev server
- **Why**: Fast HMR, optimized production builds, native ES modules
- **How**: Uses `@vitejs/plugin-react` for React Fast Refresh, path resolution configured

### Authentication & User Management

**Clerk 5.22.6** (`src/main.tsx`, `src/handlers/auth-handler.tsx`)
- **Where**: Authentication wrapper in `main.tsx`, user sync in `auth-handler.tsx`
- **Why**: Managed auth (OAuth, email/password), session management, user profiles
- **How**: 
  - `ClerkProvider` wraps app with `VITE_CLERK_PUBLISHABLE_KEY`
  - `useAuth()` hook provides `userId`, `isSignedIn`, `isLoaded`
  - `auth-handler.tsx` syncs Clerk users to Firestore on first sign-in

### AI & Machine Learning

**Google Generative AI SDK 0.21.0** (`src/scripts/index.ts`)
- **Where**: Centralized in `src/scripts/index.ts`, used in `form-mock-interview.tsx`, `record-answer.tsx`
- **Why**: Access to Gemini 2.0 Flash (fast, cost-effective for structured outputs)
- **How**: 
  ```typescript
  const genAI = new GoogleGenerativeAI(apiKey);
  const model = genAI.getGenerativeModel({ model: "gemini-2.0-flash-exp" });
  const chatSession = model.startChat({ generationConfig, safetySettings });
  ```
- **Configuration**: Temperature 1.0, topP 0.95, maxOutputTokens 8192, safety thresholds set to BLOCK_MEDIUM_AND_ABOVE

### Database & Backend Services

**Firebase 11.2.0** (`src/config/firebase.config.ts`)
- **Where**: Database operations across routes and components
- **Why**: NoSQL, real-time updates, serverless, integrated auth
- **How**: 
  - Initialized once via `initializeApp(firebaseConfig)` with env vars
  - `getFirestore(app)` exports singleton `db` instance
  - Collections: `interviews`, `userAnswers`, `users`

### Media & Browser APIs

**react-webcam 7.2.0** (`src/components/record-answer.tsx`, `src/routes/mock-load-page.tsx`)
- **Where**: Webcam capture UI components
- **Why**: Simple React wrapper for `getUserMedia` API
- **How**: 
  ```typescript
  <WebCam onUserMedia={() => setIsWebCam(true)} onUserMediaError={() => setIsWebCam(false)} />
  ```
- **Browser API**: Uses `navigator.mediaDevices.getUserMedia({ video: true })` internally

**react-hook-speech-to-text 0.8.0** (`src/components/record-answer.tsx`)
- **Where**: Speech recognition in `RecordAnswer` component
- **Why**: React hook abstraction over Web Speech API
- **How**: 
  ```typescript
  const { isRecording, results, startSpeechToText, stopSpeechToText } = useSpeechToText({
    continuous: true,
    useLegacyResults: false
  });
  ```
- **Underlying Tech**: Chrome's `SpeechRecognition` API (webkit prefix for Safari)

**Web Speech Synthesis API** (`src/components/question-section.tsx`)
- **Where**: Text-to-speech for reading questions
- **Why**: Native browser API, no external dependencies
- **How**: 
  ```typescript
  const speech = new SpeechSynthesisUtterance(qst);
  window.speechSynthesis.speak(speech);
  ```

### Form Management & Validation

**react-hook-form 7.54.2** + **Zod 3.24.1** (`src/components/form-mock-interview.tsx`)
- **Where**: Interview creation/edit form
- **Why**: Performance (uncontrolled inputs), type-safe validation
- **How**: 
  - Zod schema defines validation rules
  - `zodResolver` bridges Zod to react-hook-form
  - `FormProvider` enables nested form access

### UI Component Library

**Radix UI** (Multiple packages)
- **Where**: `src/components/ui/*` - reusable primitives
- **Why**: Accessible, unstyled, composable components
- **Components Used**: Dialog, Tabs, Accordion, Tooltip, Label, Separator, Slot

**Tailwind CSS 3.4.17** (`tailwind.config.js`, `src/index.css`)
- **Where**: All styling via utility classes
- **Why**: Rapid development, consistent design system, small bundle size
- **How**: Custom theme with CSS variables for dark mode, animations via `tailwindcss-animate`

**shadcn/ui** (`components.json`)
- **Where**: Pre-built component patterns
- **Why**: Copy-paste components, full customization, TypeScript support
- **How**: Components built on Radix + Tailwind, configured via `components.json`

### Routing

**react-router-dom 7.1.3** (`src/App.tsx`)
- **Where**: Route definitions and navigation
- **Why**: Declarative routing, nested routes, protected routes
- **How**: 
  - `BrowserRouter` wraps app
  - Layout components (`PublicLayout`, `AuthenticationLayout`, `MainLayout`) wrap route groups
  - `ProtectRoutes` HOC guards authenticated routes

### State Management & Utilities

**React Hooks** (Built-in)
- **Where**: Component-level state (`useState`, `useEffect`)
- **Why**: No global state needed (Firebase handles server state, Clerk handles auth)
- **How**: Local state for UI, Firebase `onSnapshot` for real-time data

**sonner 1.7.2** (`src/provider/toast-provider.tsx`)
- **Where**: Toast notifications throughout app
- **Why**: Lightweight, accessible toast library
- **How**: `Toaster` component in root, `toast()` function imported where needed

---

## 2. System Architecture & Data Flow

### High-Level Architecture

**Pattern**: **Client-Side Rendered (CSR) Single Page Application (SPA)**

The application follows a **component-based architecture** with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────┐
│                    Browser Client                        │
├─────────────────────────────────────────────────────────┤
│  React App (Vite Bundle)                                 │
│  ├── Authentication Layer (Clerk)                        │
│  ├── Routing Layer (React Router)                        │
│  ├── UI Components (React + Tailwind)                    │
│  └── Business Logic Components                            │
├─────────────────────────────────────────────────────────┤
│  External Services                                       │
│  ├── Clerk API (Auth)                                    │
│  ├── Firebase Firestore (Database)                        │
│  └── Google Gemini API (AI)                               │
└─────────────────────────────────────────────────────────┘
```

### Request Lifecycle: Creating a Mock Interview

**Step 1: User Interaction**
- User fills form in `FormMockInterview` component (`src/components/form-mock-interview.tsx`)
- Form fields: `position`, `description`, `experience`, `techStack`
- Validation happens on blur/submit via Zod schema

**Step 2: Form Submission**
```typescript
const onSubmit = async (data: FormData) => {
  // 1. Validate form (already done by react-hook-form + Zod)
  // 2. Call AI generation
  const aiResult = await generateAiResponse(data);
  // 3. Save to Firebase
  await addDoc(collection(db, "interviews"), {
    ...data,
    userId,
    questions: aiResult,
    createdAt: serverTimestamp()
  });
}
```

**Step 3: AI Question Generation**
```typescript
const generateAiResponse = async (data: FormData) => {
  const prompt = `
    As an experienced prompt engineer, generate a JSON array containing 5 technical 
    interview questions along with detailed answers...
    Job Information:
    - Job Position: ${data?.position}
    - Job Description: ${data?.description}
    ...
  `;
  
  const aiResult = await chatSession.sendMessage(prompt);
  const cleanedResponse = cleanAiResponse(aiResult.response.text());
  return cleanedResponse; // Array of { question, answer } objects
}
```

**Step 4: Response Cleaning**
- Gemini may return JSON wrapped in markdown code blocks
- `cleanAiResponse()` function:
  1. Trims whitespace
  2. Removes markdown syntax (`json`, ` ``` `, `` ` ``)
  3. Extracts JSON array using regex `/\[.*\]/s`
  4. Parses JSON, throws if invalid

**Step 5: Database Persistence**
- Firestore `addDoc` creates document in `interviews` collection
- Document structure:
  ```typescript
  {
    position: string,
    description: string,
    experience: number,
    techStack: string,
    userId: string,
    questions: Array<{question: string, answer: string}>,
    createdAt: Timestamp,
    updatedAt: Timestamp
  }
  ```

**Step 6: Real-Time UI Update**
- Dashboard uses `onSnapshot` listener (`src/routes/dashboard.tsx`)
- Automatically re-renders when new interview added
- No manual refresh needed

### Request Lifecycle: Answering Interview Questions

**Step 1: Load Interview**
- Route: `/generate/interview/:interviewId/start`
- Component: `MockInterviewPage` fetches interview from Firestore
- Displays questions in tabs via `QuestionSection` component

**Step 2: Start Recording**
- User clicks "Start Recording" button
- `startSpeechToText()` called (from `react-hook-speech-to-text`)
- Browser requests microphone permission
- Web Speech API starts listening

**Step 3: Speech Recognition**
- Browser captures audio via `getUserMedia({ audio: true })`
- Chrome's Speech Recognition API processes audio chunks
- `results` array updates with transcript objects:
  ```typescript
  { transcript: string, timestamp: number }
  ```
- `interimResult` shows live transcription (not yet final)

**Step 4: Stop Recording & Process**
```typescript
const recordUserAnswer = async () => {
  if (isRecording) {
    stopSpeechToText(); // Stops microphone capture
    
    // Combine all transcripts
    const userAnswer = results
      .map(result => result.transcript)
      .join(" ");
    
    // Validate minimum length
    if (userAnswer.length < 30) {
      toast.error("Answer must be more than 30 characters");
      return;
    }
    
    // Generate AI feedback
    const aiResult = await generateResult(
      question.question,
      question.answer,
      userAnswer
    );
  }
}
```

**Step 5: AI Feedback Generation**
- Prompt sent to Gemini comparing user answer vs correct answer
- Returns JSON: `{ ratings: number (1-10), feedback: string }`
- Response cleaned and parsed (same `cleanJsonResponse` function)

**Step 6: Save Answer**
- Checks if user already answered this question (Firestore query)
- If not, saves to `userAnswers` collection:
  ```typescript
  {
    mockIdRef: interviewId,
    question: string,
    correct_ans: string,
    user_ans: string,
    feedback: string,
    rating: number,
    userId: string,
    createdAt: Timestamp
  }
  ```

**Step 7: View Feedback**
- Route: `/generate/feedback/:interviewId`
- Component: `Feedback` fetches all `userAnswers` for interview
- Calculates overall rating (average of all ratings)
- Displays in accordion UI with color-coded cards

---

## 3. Deep Dive into Core Features

### 3.1 Gemini AI Integration

**Location**: `src/scripts/index.ts` (initialization), `src/components/form-mock-interview.tsx` (question generation), `src/components/record-answer.tsx` (feedback generation)

**Initialization Flow**:
```typescript
// 1. Import SDK
import { GoogleGenerativeAI, HarmCategory, HarmBlockThreshold } from "@google/generative-ai";

// 2. Get API key from environment
const apiKey = import.meta.env.VITE_GEMINI_API_KEY!;

// 3. Initialize client
const genAI = new GoogleGenerativeAI(apiKey);

// 4. Get model instance
const model = genAI.getGenerativeModel({
  model: "gemini-2.0-flash-exp" // Experimental fast model
});

// 5. Configure generation parameters
const generationConfig = {
  temperature: 1,        // High creativity
  topP: 0.95,            // Nucleus sampling
  topK: 40,              // Top-K sampling
  maxOutputTokens: 8192, // Maximum response length
  responseMimeType: "text/plain" // Expect text, not JSON
};

// 6. Set safety filters
const safetySettings = [
  { category: HarmCategory.HARM_CATEGORY_HARASSMENT, threshold: HarmBlockThreshold.BLOCK_MEDIUM_AND_ABOVE },
  { category: HarmCategory.HARM_CATEGORY_HATE_SPEECH, threshold: HarmBlockThreshold.BLOCK_MEDIUM_AND_ABOVE },
  { category: HarmCategory.HARM_CATEGORY_SEXUALLY_EXPLICIT, threshold: HarmBlockThreshold.BLOCK_MEDIUM_AND_ABOVE },
  { category: HarmCategory.HARM_CATEGORY_DANGEROUS_CONTENT, threshold: HarmBlockThreshold.BLOCK_MEDIUM_AND_ABOVE }
];

// 7. Start chat session (maintains context)
export const chatSession = model.startChat({
  generationConfig,
  safetySettings
});
```

**Question Generation Prompt Construction**:
```typescript
const prompt = `
  As an experienced prompt engineer, generate a JSON array containing 5 technical 
  interview questions along with detailed answers based on the following job information. 
  Each object in the array should have the fields "question" and "answer", formatted as follows:

  [
    { "question": "<Question text>", "answer": "<Answer text>" },
    ...
  ]

  Job Information:
  - Job Position: ${data?.position}
  - Job Description: ${data?.description}
  - Years of Experience Required: ${data?.experience}
  - Tech Stacks: ${data?.techStack}

  The questions should assess skills in ${data?.techStack} development and best practices, 
  problem-solving, and experience handling complex requirements. Please format the output 
  strictly as an array of JSON objects without any additional labels, code blocks, or 
  explanations. Return only the JSON array with questions and answers.
`;

const aiResult = await chatSession.sendMessage(prompt);
```

**Response Parsing**:
- Gemini may wrap JSON in markdown code blocks
- `cleanAiResponse()` function handles this:
  1. Trim whitespace
  2. Remove markdown markers (`json`, ` ``` `, `` ` ``)
  3. Extract JSON array using regex `/\[.*\]/s` (multiline match)
  4. Parse JSON, throw descriptive error if invalid

**Feedback Generation Prompt**:
```typescript
const prompt = `
  Question: "${qst}"
  User Answer: "${userAns}"
  Correct Answer: "${qstAns}"
  Please compare the user's answer to the correct answer, and provide a rating 
  (from 1 to 10) based on answer quality, and offer feedback for improvement.
  Return the result in JSON format with the fields "ratings" (number) and "feedback" (string).
`;
```

**Why This Approach**:
- **Chat Session**: Maintains context across multiple messages (though not heavily used here)
- **Temperature 1.0**: High creativity for diverse questions
- **Text/Plain MIME**: More reliable than JSON mode, cleaned manually
- **Safety Settings**: Prevents harmful content generation

### 3.2 Webcam/Media Handling

**Location**: `src/components/record-answer.tsx`, `src/routes/mock-load-page.tsx`

**Browser API**: `navigator.mediaDevices.getUserMedia()`

**Implementation**:
```typescript
import WebCam from "react-webcam";

// Component state
const [isWebCam, setIsWebCam] = useState(false);

// JSX
<WebCam
  onUserMedia={() => setIsWebCam(true)}      // Success callback
  onUserMediaError={() => setIsWebCam(false)} // Error callback
  className="w-full h-full object-cover rounded-md"
/>
```

**How react-webcam Works**:
1. Component mounts → calls `getUserMedia({ video: true })`
2. Browser prompts user for camera permission
3. On success: `onUserMedia(stream)` called, stream attached to `<video>` element
4. On error: `onUserMediaError(error)` called (permission denied, no camera, etc.)

**Stream Management**:
- `react-webcam` internally creates `MediaStream` object
- Stream tracks managed by browser (can be stopped via `stream.getTracks().forEach(track => track.stop())`)
- No recording happens - video is display-only (as stated in UI)

**Why Not Record Video**:
- Privacy concerns (explicitly stated in UI)
- Storage costs
- Focus is on audio transcription, not video analysis

### 3.3 Speech-to-Text (STT) Implementation

**Location**: `src/components/record-answer.tsx`

**Library**: `react-hook-speech-to-text` (wrapper around Web Speech API)

**Initialization**:
```typescript
import useSpeechToText, { ResultType } from "react-hook-speech-to-text";

const {
  interimResult,      // Live transcription (not final)
  isRecording,        // Boolean state
  results,            // Array of final transcript objects
  startSpeechToText,  // Function to start
  stopSpeechToText    // Function to stop
} = useSpeechToText({
  continuous: true,           // Keep listening after pause
  useLegacyResults: false    // Use new object format
});
```

**Underlying Technology**: **Web Speech API** (`SpeechRecognition`)

**Browser Support**:
- Chrome/Edge: Full support
- Safari: Requires `webkit` prefix
- Firefox: Not supported (library handles gracefully)

**How It Works**:
1. **Start Recording**:
   ```typescript
   startSpeechToText();
   // Internally calls: navigator.mediaDevices.getUserMedia({ audio: true })
   // Then: new SpeechRecognition() with continuous: true
   ```

2. **Audio Capture**:
   - Browser captures microphone audio stream
   - Audio processed in real-time chunks
   - Speech recognition engine (browser's built-in) processes audio

3. **Interim Results**:
   - `interimResult` updates as user speaks (not yet final)
   - Displayed in UI: `"Current Speech: {interimResult}"`
   - Helps user see what's being recognized

4. **Final Results**:
   - When user pauses, `results` array updated
   - Each result: `{ transcript: string, timestamp: number }`
   - `continuous: true` means it keeps listening after each result

5. **Stop Recording**:
   ```typescript
   stopSpeechToText();
   // Stops microphone stream
   // Finalizes any pending recognition
   ```

**Result Processing**:
```typescript
useEffect(() => {
  // Combine all transcripts into single string
  const combineTranscripts = results
    .filter((result): result is ResultType => typeof result !== "string")
    .map((result) => result.transcript)
    .join(" ");

  setUserAnswer(combineTranscripts);
}, [results]);
```

**Why This Library**:
- Handles browser compatibility
- Provides React hooks (fits React patterns)
- Manages audio stream lifecycle
- Supports both Chrome and Safari (with webkit)

**Limitations**:
- Requires internet (uses browser's cloud recognition)
- Chrome-only for best results
- No offline support
- Accuracy depends on microphone quality and environment

---

## 4. Data Management & Persistence

### Storage Mechanisms

**Primary Database**: **Firebase Firestore** (NoSQL document database)

**Collections Structure**:

#### 1. `interviews` Collection
**Schema**:
```typescript
{
  id: string,                    // Document ID (auto-generated)
  position: string,              // Job position title
  description: string,           // Job description
  experience: number,            // Years of experience required
  techStack: string,             // Technologies (comma-separated)
  userId: string,                // Clerk user ID (foreign key)
  questions: Array<{              // AI-generated questions
    question: string,
    answer: string
  }>,
  createdAt: Timestamp,          // Server timestamp
  updatedAt: Timestamp           // Server timestamp
}
```

**Operations**:
- **Create**: `addDoc(collection(db, "interviews"), data)` - `form-mock-interview.tsx:142`
- **Read**: `getDoc(doc(db, "interviews", id))` - `mock-interview-page.tsx:27`
- **Update**: `updateDoc(doc(db, "interviews", id), data)` - `form-mock-interview.tsx:130`
- **Query**: `query(collection(db, "interviews"), where("userId", "==", userId))` - `dashboard.tsx:22`
- **Real-time**: `onSnapshot(query, callback)` - `dashboard.tsx:27`

**Why This Schema**:
- **Denormalized**: Questions stored with interview (no separate collection)
- **User-scoped**: `userId` enables filtering user's interviews
- **Server Timestamps**: `serverTimestamp()` ensures consistent time across clients

#### 2. `userAnswers` Collection
**Schema**:
```typescript
{
  id: string,                    // Document ID
  mockIdRef: string,              // Reference to interview.id
  question: string,               // Question text (denormalized)
  correct_ans: string,            // Expected answer
  user_ans: string,               // User's transcribed answer
  feedback: string,               // AI-generated feedback
  rating: number,                 // 1-10 rating from AI
  userId: string,                 // Clerk user ID
  createdAt: Timestamp            // When answer was saved
}
```

**Operations**:
- **Create**: `addDoc(collection(db, "userAnswers"), data)` - `record-answer.tsx:174`
- **Query**: `query(collection(db, "userAnswers"), where("userId", "==", userId), where("mockIdRef", "==", interviewId))` - `feedback.tsx:64`
- **Duplicate Check**: `query(collection(db, "userAnswers"), where("userId", "==", userId), where("question", "==", question))` - `record-answer.tsx:156`

**Why This Schema**:
- **Separate Collection**: Allows multiple answers per interview
- **Denormalized Question**: Avoids joins, faster queries
- **Rating Stored**: Pre-calculated for quick aggregation
- **Duplicate Prevention**: Query checks before saving

#### 3. `users` Collection
**Schema**:
```typescript
{
  id: string,                    // Clerk user ID (same as document ID)
  name: string,                  // Full name from Clerk
  email: string,                 // Email from Clerk
  imageUrl: string,              // Profile picture URL
  createdAt: Timestamp,           // First sign-in
  updateAt: Timestamp            // Last update
}
```

**Operations**:
- **Create**: `setDoc(doc(db, "users", user.id), userData)` - `auth-handler.tsx:34`
- **Read**: `getDoc(doc(db, "users", user.id))` - `auth-handler.tsx:23`
- **Sync Logic**: Only creates if doesn't exist (idempotent)

**Why This Schema**:
- **Mirrors Clerk Data**: Redundant but enables Firestore queries
- **One-time Sync**: Created on first sign-in via `auth-handler.tsx`

### Data Format Rationale

**Why JSON in Firestore**:
- Native support for nested objects/arrays
- Questions array stored directly (no serialization needed)
- Type-safe with TypeScript interfaces

**Why Denormalization**:
- **Performance**: No joins needed (Firestore doesn't support joins)
- **Cost**: Fewer reads (questions fetched with interview)
- **Simplicity**: Single query gets all data

**Why Server Timestamps**:
- Consistent across all clients
- No client clock manipulation
- Automatic timezone handling

**Why No File Storage**:
- Audio/video not stored (privacy, cost)
- Only text transcripts saved
- Firestore document size limit: 1MB (sufficient for text)

---

## 5. Granular Function-by-Function Breakdown

### 5.1 `src/main.tsx` - Application Entry Point

**Function**: `createRoot().render()`
- **Input**: React element tree
- **Output**: Renders app to DOM
- **Side Effects**: 
  - Initializes React root
  - Wraps app in `ClerkProvider` (auth context)
  - Includes `ToasterProvider` (toast notifications)

**Key Logic**:
```typescript
const PUBLISHABLE_KEY = import.meta.env.VITE_CLERK_PUBLISHABLE_KEY;
if (!PUBLISHABLE_KEY) throw new Error("Missing Publishable Key");
```
- Validates Clerk key at startup (fails fast if misconfigured)

### 5.2 `src/App.tsx` - Routing Configuration

**Component**: `App`
- **Input**: None (root component)
- **Output**: JSX with route definitions
- **Side Effects**: Sets up React Router

**Route Structure**:
```typescript
<Route element={<PublicLayout />}>
  <Route index element={<HomePage />} />  // "/"
</Route>

<Route element={<AuthenticationLayout />}>
  <Route path="/signin/*" element={<SignInPage />} />
  <Route path="/signup/*" element={<SignUpPage />} />
</Route>

<Route element={<ProtectRoutes><MainLayout /></ProtectRoutes>}>
  <Route element={<Generate />} path="/generate">
    <Route index element={<Dashboard />} />  // "/generate"
    <Route path=":interviewId" element={<CreateEditPage />} />  // "/generate/:id"
    <Route path="interview/:interviewId" element={<MockLoadPage />} />
    <Route path="interview/:interviewId/start" element={<MockInterviewPage />} />
    <Route path="feedback/:interviewId" element={<Feedback />} />
  </Route>
</Route>
```

**Nested Routes**: `/generate` acts as parent, children inherit layout

### 5.3 `src/components/form-mock-interview.tsx` - Interview Creation Form

**Component**: `FormMockInterview`
- **Props**: `{ initialData: Interview | null }`
- **State**: Form state (via react-hook-form), loading state

**Key Functions**:

**`cleanAiResponse(responseText: string)`**
- **Input**: Raw AI response string (may contain markdown)
- **Output**: Parsed JSON array
- **Logic**:
  1. Trim whitespace
  2. Remove markdown markers (`json`, ` ``` `, `` ` ``)
  3. Extract JSON array with regex `/\[.*\]/s`
  4. Parse JSON, throw if invalid
- **Error Handling**: Throws descriptive error for debugging

**`generateAiResponse(data: FormData)`**
- **Input**: Form data (position, description, experience, techStack)
- **Output**: Array of `{ question: string, answer: string }`
- **Logic**:
  1. Construct prompt with job details
  2. Send to Gemini via `chatSession.sendMessage()`
  3. Clean and parse response
  4. Return array
- **Side Effects**: Makes API call (async)

**`onSubmit(data: FormData)`**
- **Input**: Validated form data
- **Output**: Promise<void>
- **Logic**:
  1. Generate AI questions
  2. If `initialData` exists → update Firestore document
  3. Else → create new Firestore document
  4. Navigate to dashboard on success
- **Error Handling**: Shows toast on error, logs to console

### 5.4 `src/components/record-answer.tsx` - Answer Recording Component

**Component**: `RecordAnswer`
- **Props**: `{ question: {question, answer}, isWebCam: boolean, setIsWebCam: function }`
- **State**: Recording state, user answer, AI result, modal state

**Key Functions**:

**`recordUserAnswer()`**
- **Input**: None (uses component state)
- **Output**: Promise<void>
- **Logic**:
  - If recording → stop, validate length, generate feedback
  - Else → start recording
- **Side Effects**: Toggles microphone, makes AI call

**`generateResult(qst, qstAns, userAns)`**
- **Input**: Question, correct answer, user answer
- **Output**: `Promise<AIResponse>` where `AIResponse = { ratings: number, feedback: string }`
- **Logic**:
  1. Construct comparison prompt
  2. Send to Gemini
  3. Clean and parse JSON response
  4. Return typed object
- **Error Handling**: Returns default `{ ratings: 0, feedback: "Unable to generate feedback" }` on error

**`saveUserAnswer()`**
- **Input**: None (uses component state)
- **Output**: Promise<void>
- **Logic**:
  1. Query Firestore for existing answer (userId + question)
  2. If exists → show toast, return early
  3. Else → save new document with all answer data
  4. Close modal, reset state
- **Side Effects**: Writes to Firestore, shows toasts

**`useEffect` for Combining Transcripts**:
- **Input**: `results` array dependency
- **Output**: None (side effect)
- **Logic**: Combines all transcript strings into `userAnswer` state
- **Runs**: Every time `results` changes

### 5.5 `src/routes/dashboard.tsx` - Interview List

**Component**: `Dashboard`
- **State**: Interviews array, loading state
- **Auth**: Uses `useAuth()` to get `userId`

**Key Logic**:

**`useEffect` for Real-Time Updates**:
```typescript
useEffect(() => {
  const interviewQuery = query(
    collection(db, "interviews"),
    where("userId", "==", userId)
  );

  const unsubscribe = onSnapshot(
    interviewQuery,
    (snapshot) => {
      const interviewList = snapshot.docs.map((doc) => ({
        id: doc.id,
        ...doc.data()
      }));
      setInterviews(interviewList);
    },
    (error) => {
      toast.error("Error fetching interviews");
    }
  );

  return () => unsubscribe(); // Cleanup on unmount
}, [userId]);
```

**How It Works**:
- `onSnapshot` sets up real-time listener
- Automatically re-runs callback when data changes
- Returns unsubscribe function for cleanup
- No manual refresh needed

### 5.6 `src/handlers/auth-handler.tsx` - User Sync

**Component**: `AuthHandler`
- **Purpose**: Sync Clerk user to Firestore on first sign-in
- **Logic**:
  1. Check if user signed in (`isSignedIn`)
  2. Get user data from Clerk (`useUser()`)
  3. Check if Firestore document exists
  4. If not exists → create document with user data
  5. Idempotent (safe to run multiple times)

**Why Separate Component**:
- Runs on every route (mounted in layout)
- Ensures user data always synced
- Non-blocking (returns `null`, doesn't render UI)

---

## 6. Connection Logic

### Frontend to Backend Communication

**No Traditional Backend**: This is a **serverless architecture**

**Communication Patterns**:

#### 1. Authentication: Frontend ↔ Clerk API
- **Protocol**: HTTPS REST API (managed by Clerk SDK)
- **Flow**:
  1. User clicks "Sign In" → Clerk modal opens
  2. User authenticates → Clerk returns JWT token
  3. Token stored in browser (httpOnly cookie)
  4. Subsequent requests include token automatically
- **SDK**: `@clerk/clerk-react` handles all API calls
- **No Manual API Calls**: SDK abstracts HTTP requests

#### 2. Database: Frontend ↔ Firebase Firestore
- **Protocol**: WebSocket (for real-time) + HTTPS (for one-time reads)
- **SDK**: `firebase/firestore`
- **Operations**:
  - **Read**: `getDoc()`, `getDocs()` → HTTPS GET
  - **Write**: `addDoc()`, `updateDoc()` → HTTPS POST/PATCH
  - **Real-time**: `onSnapshot()` → WebSocket connection
- **Authentication**: Firestore rules check Clerk token (not shown in codebase, configured in Firebase console)

**Example Real-Time Connection**:
```typescript
const unsubscribe = onSnapshot(query, (snapshot) => {
  // This callback runs automatically when data changes
  // WebSocket connection maintained by Firebase SDK
});
```

#### 3. AI: Frontend ↔ Google Gemini API
- **Protocol**: HTTPS REST API
- **SDK**: `@google/generative-ai`
- **Flow**:
  1. Client constructs prompt
  2. SDK sends POST request to `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash-exp:generateContent`
  3. Request includes API key (from env var) and prompt
  4. Response contains generated text
  5. Client parses response
- **Authentication**: API key in request header (managed by SDK)

**Example API Call** (abstracted by SDK):
```typescript
const aiResult = await chatSession.sendMessage(prompt);
// Internally: POST to Gemini API with:
// - Authorization: Bearer {API_KEY}
// - Body: { contents: [{ parts: [{ text: prompt }] }] }
```

### Module Handshaking

#### Gemini ↔ Form Component
- **Connection**: `chatSession` exported from `src/scripts/index.ts`
- **Import**: `import { chatSession } from "@/scripts"`
- **Usage**: Direct function call `chatSession.sendMessage(prompt)`
- **No State Sharing**: Each call is independent (though chat session maintains context)

#### Speech-to-Text ↔ Record Component
- **Connection**: React hook (`useSpeechToText`)
- **State**: Managed by hook internally
- **Communication**: 
  - Component calls `startSpeechToText()` → hook starts browser API
  - Browser API updates `results` → hook updates state → component re-renders
- **No External Service**: All happens in browser

#### Webcam ↔ Record Component
- **Connection**: React component (`<WebCam />`)
- **State**: Managed by `react-webcam` internally
- **Communication**: 
  - Component mounts → `react-webcam` calls `getUserMedia()`
  - Browser prompts user → stream returned → `onUserMedia()` callback
  - Component updates `isWebCam` state
- **No External Service**: All happens in browser

#### Firebase ↔ All Components
- **Connection**: Singleton `db` instance from `firebase.config.ts`
- **Import**: `import { db } from "@/config/firebase.config"`
- **Usage**: Direct Firestore operations (`collection(db, "interviews")`)
- **State**: Components manage local state, Firebase provides data source
- **Real-time Updates**: `onSnapshot` automatically updates component state

### Data Flow Summary

```
User Action → React Component → SDK/API Call → External Service
                ↓                                    ↓
            Local State ←─────────── Response ───────┘
                ↓
            UI Update
```

**Example: Saving Answer**:
```
1. User clicks "Save" → recordUserAnswer() called
2. Component queries Firestore (check duplicate)
3. Component calls Gemini API (if not duplicate)
4. Component saves to Firestore (with AI feedback)
5. Firestore triggers onSnapshot (if listener exists)
6. UI updates automatically
```

---

## Key Technical Decisions & Rationale

### Why Serverless Architecture?
- **No Backend Maintenance**: Firebase handles scaling, security, infrastructure
- **Cost Effective**: Pay per use, no idle server costs
- **Fast Development**: No backend code to write/maintain
- **Global CDN**: Firebase serves from edge locations

### Why Clerk Over Firebase Auth?
- **Better UX**: Pre-built UI components, social logins
- **More Features**: User management dashboard, webhooks
- **Separation of Concerns**: Auth separate from database
- **Easier Integration**: React hooks, TypeScript support

### Why Gemini Over OpenAI?
- **Cost**: Gemini Flash is cheaper for structured outputs
- **Speed**: Faster response times
- **Free Tier**: More generous free usage
- **Integration**: Google ecosystem (if needed later)

### Why No Video Recording?
- **Privacy**: Explicitly stated requirement
- **Storage Costs**: Video files are large
- **Not Needed**: Audio transcription sufficient for feedback
- **Legal**: Avoids consent/compliance issues

### Why Real-Time Updates?
- **Better UX**: No manual refresh needed
- **Collaboration Ready**: Multiple users could see updates (future feature)
- **Firebase Strength**: Real-time is Firebase's core feature
- **Minimal Code**: `onSnapshot` handles everything

---

## Security Considerations

### API Keys
- **Environment Variables**: All keys in `.env` (not committed)
- **Client-Side Exposure**: Keys visible in browser (acceptable for public APIs)
- **Firestore Rules**: Should restrict access (not shown in codebase)

### Authentication
- **Clerk**: Handles token validation, session management
- **Protected Routes**: `ProtectRoutes` HOC checks `isSignedIn`
- **User Scoping**: All queries filter by `userId`

### Data Validation
- **Zod Schemas**: Validate form inputs
- **TypeScript**: Compile-time type checking
- **Firestore**: Server-side validation via rules (should be configured)

---

## Performance Optimizations

### Code Splitting
- **Route-Based**: Each route is separate chunk (Vite default)
- **Lazy Loading**: Could implement `React.lazy()` for routes (not currently used)

### Firebase Queries
- **Indexed Queries**: `where()` clauses use Firestore indexes
- **Pagination**: Not implemented (could add `limit()` for large datasets)
- **Real-Time Efficiency**: `onSnapshot` only sends changed documents

### React Optimizations
- **Memoization**: Not heavily used (could add `useMemo` for expensive calculations)
- **Component Splitting**: Good separation of concerns
- **State Management**: Local state only (no unnecessary global state)

---

## Deployment Architecture

### Build Process
1. **TypeScript Compilation**: `tsc -b` (type checking)
2. **Vite Build**: Bundles React app, optimizes assets
3. **Output**: Static files in `dist/` directory

### Hosting
- **Firebase Hosting**: Configured via `firebase.json`
- **Static Files**: Served from Firebase CDN
- **Environment Variables**: Set in Firebase console

### Environment Setup
- **Development**: `.env.local` with API keys
- **Production**: Firebase Hosting environment variables
- **Required Variables**:
  - `VITE_CLERK_PUBLISHABLE_KEY`
  - `VITE_GEMINI_API_KEY`
  - `VITE_FIREBASE_*` (6 variables)

---

## Conclusion

This AI Mock Interview platform demonstrates a modern, serverless React application leveraging:
- **Client-Side Rendering** for fast initial load
- **Real-Time Database** for live updates
- **AI Integration** for intelligent content generation
- **Browser APIs** for media capture and speech recognition
- **Type Safety** throughout with TypeScript
- **Component-Based Architecture** for maintainability

The architecture is scalable, cost-effective, and developer-friendly, making it suitable for production use with proper security rules and error handling enhancements.


