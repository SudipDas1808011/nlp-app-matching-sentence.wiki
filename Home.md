# Tutorial: nlp-app-matching-sentence

This project is an **NLP web application** that allows users to *generate* multiple similar sentences from an initial input using a large language model. These generated sentences are then collected and used to *train a machine learning model*, which learns their meanings by converting them into numerical representations. Finally, the user can input a new sentence, and the application will *test* it against the trained data to find the *most semantically similar* match.


## Visual Overview

```mermaid
flowchart TD
    A0["User Interface
"]
    A1["Backend API Endpoints
"]
    A2["AI Sentence Generation
"]
    A3["Sentence Embedding Model
"]
    A4["Model Training & Data Persistence
"]
    A5["Sentence Similarity Tester
"]
    A0 -- "Sends requests to" --> A1
    A1 -- "Sends responses to" --> A0
    A1 -- "Triggers sentence generation" --> A2
    A1 -- "Initiates model training" --> A4
    A1 -- "Requests sentence testing" --> A5
    A4 -- "Uses for sentence embeddings" --> A3
    A5 -- "Uses for sentence embeddings" --> A3
    A4 -- "Provides trained data for" --> A5


# Chapter 1: User Interface

Imagine you have a super-smart robot that can understand and create sentences. How would you tell it what to do, and how would you see what it comes up with? You wouldn't directly talk to its computer brain, right? You'd need a screen, buttons, and places to type!

That's exactly what the **User Interface (UI)** is for our `nlp-app-matching-sentence` project. It's like the control panel and display screen of our app. It gives you, the user, a friendly way to interact with the powerful technology working underneath.

Our main goal with this app is to teach an AI model about certain types of sentences and then see if it can recognize similar sentences later. The UI makes this process easy and fun!

## What Our UI Helps You Do

Let's break down the main parts of our app's UI and what you can do with them:

### 1. Input for Original Sentences

This is a large text box where you type the sentence you want the AI to learn from or generate new sentences based on.

*   **Analogy:** Think of it like giving a storyteller a theme to start their tale.
*   **Your Action:** Type your starting sentence here.

Here's a simplified look at how this input box is set up in our React code (`pages/index.tsx`):

```tsx
import { useState } from 'react'; // We need useState to manage text

export default function Home() {
  const [originalInput, setOriginalInput] = useState(''); // Stores your typed text

  return (
    <textarea
      placeholder="Write your sentence here..."
      value={originalInput} // Displays the text currently in `originalInput`
      onChange={e => setOriginalInput(e.target.value)} // Updates `originalInput` as you type
    />
  );
}
```

*Explanation:* The `useState('')` part creates a "variable" (`originalInput`) that holds your text and a special function (`setOriginalInput`) to change it. Every time you type a letter, `onChange` calls `setOriginalInput`, and React automatically updates what you see in the box.

### 2. "Generate Sentences" Button

After typing your sentence, you click this button to ask the AI to create new sentences.

*   **Analogy:** Pressing "Go" to tell the storyteller to start writing!
*   **Your Action:** Click it to send your sentence to the AI for generation.

A snippet from `pages/index.tsx` showing the button:

```tsx
// ... (inside the Home component)
const handleGenerate = async () => {
  // ... (code to send sentence to the AI)
};

return (
  <button
    onClick={handleGenerate} // This function runs when you click!
    disabled={isGenerating} // Button is greyed out while generation is active
  >
    {isGenerating ? 'Generating...' : 'Generate Sentences'}
  </button>
);
```

*Explanation:* The `onClick` property tells React to run our `handleGenerate` function when the button is pressed. The `disabled` property prevents you from clicking it many times if the AI is already busy.

### 3. Collected Sentences Display

Once the AI generates sentences, they appear in a scrollable list. You can review them, make changes, or remove the ones you don't like.

*   **Analogy:** A digital notepad where you collect all the AI's ideas. You can highlight or throw away ideas you don't want.
*   **Your Action:** Review the AI's output, `Edit` a sentence, `Remove` a specific sentence, or `Remove All` for an entire entry.

Here's a simplified way we display them in `pages/index.tsx`:

```tsx
// ... (inside the Home component)
interface GeneratedSentence { id: string; text: string; }
interface SentenceEntry { original: string; generated: GeneratedSentence[]; }
const [sentences, setSentences] = useState<SentenceEntry[]>([]); // This holds ALL your collected data

return (
  <ul>
    {sentences.map((entry, index) => ( // Loop through each set of original + generated sentences
      <li key={index}>
        <p>Original: "{entry.original}"</p>
        <ul>
          {entry.generated.map((genObj) => ( // Loop through each generated sentence
            <li key={genObj.id}>
              <span>{genObj.text}</span>
              <button onClick={() => editGeneratedSentence(index, /* ... */)}>Edit</button>
              <button onClick={() => removeGeneratedSentence(index, genObj.id)}>Remove</button>
            </li>
          ))}
        </ul>
      </li>
    ))}
    {sentences.length === 0 && ( // Show this message if the list is empty
      <p>No sentences collected yet. Generate a sentence to start.</p>
    )}
  </ul>
);
```

*Explanation:* We use `sentences.map()` to go through our list of collected sentences. For each set, we then loop through the `generated` sentences, displaying them along with "Edit" and "Remove" buttons.

### 4. "Train Model" Button

After you've collected enough sentences that you're happy with, you click this button. This sends all your curated sentences to the AI so it can "learn" from them.

*   **Analogy:** Giving all your collected stories to the AI so it understands your writing style.
*   **Your Action:** Click to start the AI's learning process.

A simplified look at the "Train" button from `pages/index.tsx`:

```tsx
// ... (inside the Home component)
const handleTrain = async () => {
  // ... (code to send collected sentences for training)
};

return (
  <button
    onClick={handleTrain}
    disabled={trainButtonDisabled} // Disabled if not enough sentences or already training
  >
    {isTraining ? 'Training...' : `Train Model (${totalGeneratedCount} Sentences)`}
  </button>
);
```

*Explanation:* When clicked, `handleTrain` sends the sentences to the AI. The button text changes and it becomes `disabled` while training is in progress.

### 5. Test Trained Model Section

This section only appears *after* you've successfully trained the model. It gives you a new input box to type a sentence and a "Match" button to see how similar that new sentence is to the data the AI was just trained on.

*   **Analogy:** Giving the AI a quiz after it learned your writing style, and seeing if it recognizes the "style" in a new sentence.
*   **Your Action:** Type a new sentence, click "Match," and see the AI's prediction.

From `pages/index.tsx`, how this section is shown:

```tsx
// ... (inside the Home component)
const [isModelTrained, setIsModelTrained] = useState(false); // Controls visibility

return (
  <>
    {isModelTrained && ( // This whole section only shows if `isModelTrained` is true!
      <section>
        <h2 className="text-xl font-bold text-gray-800 mb-4">Test Trained Model</h2>
        <textarea
          placeholder="Enter a new sentence to test..."
          value={testInput} // Holds text for testing
          onChange={e => setTestInput(e.target.value)}
        />
        <button onClick={handleMatch}>Match</button>
        <div id="test-output">{testResult}</div> {/* Displays the test results */}
      </section>
    )}
  </>
);
```

*Explanation:* The `isModelTrained` variable acts like a switch. When it's `true` (which happens after successful training), this entire section becomes visible, allowing you to test the model.

### Styling with Tailwind CSS

All the attractive looks of our app – the colors, spacing, rounded corners, and button styles – come from **Tailwind CSS**. Tailwind is a "utility-first" framework. This means we add small, pre-made class names directly into our HTML/JSX code to apply styles.

*   **Example from `pages/index.tsx`:**

    ```html
    <button
      className="bg-blue-600 text-white px-6 py-3 rounded-lg font-semibold hover:bg-blue-700 transition-colors shadow-lg"
      onClick={handleGenerate}
    >
      Generate Sentences
    </button>
    ```

    *Explanation:*
    *   `bg-blue-600`: Sets the background color to a specific shade of blue.
    *   `text-white`: Makes the button's text color white.
    *   `px-6 py-3`: Adds padding (space around the content) – 6 units horizontally, 3 units vertically.
    *   `rounded-lg`: Gives the button nicely rounded corners.
    *   `hover:bg-blue-700`: Changes the background color slightly when you move your mouse over the button, making it feel interactive.

*   **How Tailwind is included:**

    ```css
    /* File: styles/globals.css */
    @import "tailwindcss"; /* This line brings in all of Tailwind's styling power! */

    /* ... other basic global styles for the page ... */
    body {
      background: var(--background);
      color: var(--foreground);
      font-family: Arial, Helvetica, sans-serif;
    }
    ```

    *Explanation:* The `@import "tailwindcss";` line in our `globals.css` file makes all the Tailwind utility classes available to our project. Our `tailwind.config.mjs` file then tells Tailwind which files to scan for these special class names so it can create the most efficient stylesheet.

## How the UI Works Behind the Scenes

The User Interface (which we built using React) is great at *displaying* things and *responding* to your clicks and typing. However, it doesn't do the heavy lifting of AI generation, training, or testing itself. Instead, it acts as a "messenger," asking the "brain" of the app (the [Backend API Endpoints](02_backend_api_endpoints_.md)) to do those complex tasks!

Here's a simple step-by-step journey of how you interact with the UI and what happens next:

```mermaid
sequenceDiagram
    participant You as User
    participant User_Interface
    participant Backend_API_Endpoints

    You->>User_Interface: Type sentence "The cat sat on the mat."
    You->>User_Interface: Click "Generate Sentences"
    User_Interface->>Backend_API_Endpoints: Send "The cat sat on the mat." for AI generation
    Note over User_Interface, Backend_API_Endpoints: The UI shows a "Generating..." message.
    Backend_API_Endpoints-->>User_Interface: Return generated sentences (e.g., "A feline rested on the rug.")
    User_Interface->>You: Display new sentences on screen
    You->>User_Interface: Click "Train Model"
    User_Interface->>Backend_API_Endpoints: Send ALL collected sentences for AI training
    Note over User_Interface, Backend_API_Endpoints: The UI shows a "Training..." message.
    Backend_API_Endpoints-->>User_Interface: Return "Training complete"
    User_Interface->>You: Show "Model trained!" and reveal test section
    You->>User_Interface: Type test sentence "A cat was on the rug."
    You->>User_Interface: Click "Match"
    User_Interface->>Backend_API_Endpoints: Send "A cat was on the rug." for similarity test
    Backend_API_Endpoints-->>User_Interface: Return similarity score (e.g., 95%) and best match
    User_Interface->>You: Display test result (e.g., "Highly similar! Best match: 'A feline rested on the rug.'")
```

## Conclusion

You've just completed your first deep dive into our NLP application! You now understand that the User Interface is your command center, built with React and styled beautifully with Tailwind CSS. It's the friendly face of our app, letting you:

*   Input your thoughts.
*   Ask the AI to generate new ideas.
*   Organize and manage the AI's creations.
*   Initiate the AI's learning process.
*   And finally, test what the AI has learned.

Crucially, you also learned that while the UI handles what you see and click, it relies on other parts of the system to do the actual "thinking." In our next chapter, we'll explore the [Backend API Endpoints](02_backend_api_endpoints_.md) – the vital communication channels that allow our User Interface to talk to the powerful AI "brain" of the application.

# Chapter 2: Backend API Endpoints

In [Chapter 1: User Interface](01_user_interface_.md), we learned that the User Interface (UI) is the friendly face of our `nlp-app-matching-sentence`. It's where you click buttons and type text. But just like ordering food from a waiter, the UI doesn't *cook* the food itself. It sends your order to the kitchen.

In our app, the "kitchen" where the smart AI work happens is called the **Backend**. And the "waiters" or "messengers" that carry your requests from the UI to the Backend are called **Backend API Endpoints**.

## What Problem Do API Endpoints Solve?

Imagine you've typed a sentence and clicked the "Generate Sentences" button in our app. How does that click actually *tell* the powerful AI model to start working? The UI, running in your web browser, can't directly access the AI model that's running on a distant server.

This is where **Backend API Endpoints** come in! They are like specific "doorways" or "mailboxes" on our server. When the UI wants something done, it sends a message (a "request") to one of these specific doorways. Each doorway is designed to handle a particular task.

For example, when you click "Generate Sentences," the UI sends a request to a special address: `/api/generate`. This tells the backend, "Hey, I need some new sentences generated based on this input!"

### Analogy: Ordering at a Restaurant

Think of it this way:

1.  **You (User):** Decide you want a pizza.
2.  **Menu (User Interface):** Shows you "Generate Sentences" or "Train Model" as options.
3.  **Waiter (User Interface Logic):** Takes your order ("I want 10 new sentences based on 'The dog ran fast.'").
4.  **Kitchen Door (Backend API Endpoint):** The waiter delivers your order to a specific door in the kitchen marked "Sentence Generation Orders." This door is `/api/generate`.
5.  **Chef (AI Model):** The chef in the kitchen receives the order from that door and starts making sentences.
6.  **Waiter (User Interface Logic):** Collects the finished sentences from the kitchen door.
7.  **You (User):** See the new sentences displayed on your screen.

## Key Concepts

Let's break down the important terms:

*   **API (Application Programming Interface):** This is just a fancy term for a set of rules and tools that lets different software programs talk to each other. It's like a common language for computers.
*   **Backend:** This is the "server side" of our application. It's where the heavy lifting happens – things like running the AI model, training it, and storing data. You don't see the backend directly, but it's crucial for the app to function.
*   **Endpoint:** A specific URL (like a web address, but for internal communication) that your UI can send requests to. Each endpoint does a specific job. For example, `/api/generate` is an endpoint.
*   **HTTP Methods:** These are the "types" of requests you can send to an endpoint. The most common ones for our app are:
    *   **POST:** Used when you want to *send* data to the server to create something new or perform an action (like sending your sentence to `generate` or collected sentences to `train`).

## Our App's API Endpoints

Our `nlp-app-matching-sentence` project uses a few key API endpoints, each with a clear purpose:

| Endpoint URL        | What it Does                                 | HTTP Method |
| :------------------ | :------------------------------------------- | :---------- |
| `/api/generate`     | Asks the AI to create new sentences.         | POST        |
| `/api/train`        | Sends collected sentences to train the model.| POST        |
| `/api/test`         | Checks a new sentence against the trained model.| POST        |

## How the "Generate Sentences" Endpoint Works

Let's focus on our main use case: generating sentences. When you click "Generate Sentences" in the UI, here’s a simplified look at the journey:

```mermaid
sequenceDiagram
    participant User_Interface
    participant Backend_API_Endpoints as Backend API Endpoints
    participant AI_Sentence_Generation as AI Sentence Generation Logic

    User_Interface->>Backend_API_Endpoints: POST request to /api/generate (with your sentence)
    Note over Backend_API_Endpoints: The /api/generate endpoint receives the request.
    Backend_API_Endpoints->>AI_Sentence_Generation: Ask to create new sentences
    AI_Sentence_Generation-->>Backend_API_Endpoints: Provide the generated sentences
    Backend_API_Endpoints-->>User_Interface: Send generated sentences back as a response
```

1.  **UI Sends Request:** Your browser (the [User Interface](01_user_interface_.md)) creates a special message, including your input sentence, and sends it to `http://localhost:3000/api/generate` (when running on your computer).
2.  **Backend Receives Request:** The server-side code (the Backend) running our app listens for requests. It sees a request coming into the `/api/generate` endpoint.
3.  **Endpoint Processes:** The code specifically written for the `/api/generate` endpoint takes your input sentence. It then talks to the AI model (which we'll explore in [Chapter 3: AI Sentence Generation](03_ai_sentence_generation_.md)) and asks it to do its job.
4.  **Backend Sends Response:** Once the AI model generates the new sentences, the `/api/generate` endpoint gathers them and sends them back to your UI as a "response."
5.  **UI Displays:** Your UI receives this response and shows you the newly generated sentences on the screen.

## Diving into the Code (`pages/api/generate.ts`)

Let's look at the actual code that handles the `/api/generate` endpoint. This file is located at `pages/api/generate.ts`.

```typescript
// File: pages/api/generate.ts (simplified)

export default async function handler(req: any, res: any) {
  // 1. Check if the request is a POST request
  if (req.method !== 'POST') {
    return res.status(405).json({ error: 'Method Not Allowed' });
  }

  // 2. Get the input sentence sent by the UI
  const { sentence: inputSentence } = req.body; 

  // --- This is where the AI does its magic! ---
  // (We will explore this part in detail in Chapter 3)
  // For now, imagine it returns some sentences.
  const generatedSentences = ["A cat sat on the mat.", "The feline rested on the rug."]; 

  // 3. Send the generated sentences back to the UI
  return res.status(200).json({ generatedSentences });
}
```

*Explanation:*

*   `export default async function handler(req: any, res: any)`: This is the main function that gets called when a request hits this endpoint. `req` holds all the details of the incoming request (like your input sentence), and `res` is what we use to send a response back.
*   `if (req.method !== 'POST')`: This line makes sure that only `POST` requests are allowed for this endpoint. If someone tries to visit this URL directly in their browser (which usually sends a `GET` request), they'll get an error message.
*   `const { sentence: inputSentence } = req.body;`: When the UI sends a `POST` request, it packages your input sentence inside something called `req.body`. This line "unpacks" that body and stores your sentence in a variable called `inputSentence`.
*   `return res.status(200).json({ generatedSentences });`: This is how the backend sends its answer back to the UI.
    *   `res.status(200)`: `200` is an HTTP status code that means "Everything is OK!"
    *   `.json(...)`: This sends the data back in a common format called JSON (JavaScript Object Notation), which is easy for the UI to understand. We send an object containing our `generatedSentences`.

### Other Endpoints

The other API endpoints (`/api/train` and `/api/test`) work very similarly. They also listen for `POST` requests and then call specific functions (like `trainModel` or `testSentence`) to do their work.

For example, the `train` endpoint from `pages/api/train.ts` looks like this (simplified):

```typescript
// File: pages/api/train.ts (simplified)
import { trainModel } from '../../lib/model'; // Imports the function that trains the AI

export default async function handler(req: any, res: any) {
  if (req.method !== 'POST') {
    return res.status(405).json({ message: 'Method not allowed.' });
  }

  const { sentences } = req.body; // Gets ALL collected sentences from the UI

  try {
    await trainModel(sentences); // Call the function to train the AI model!
    res.status(200).json({ message: 'Model trained successfully.' });
  } catch (error: any) {
    console.error('Training error:', error);
    res.status(500).json({ message: 'Training failed.' });
  }
}
```

*Explanation:*
*   Similar to `/api/generate`, it checks for `POST` and gets data from `req.body`.
*   `await trainModel(sentences);` is the key line here. It calls a function (from `../../lib/model.ts`) that performs the actual AI training with all the sentences you provided.
*   It then sends back a simple "Model trained successfully" message or an error if something went wrong.

## Conclusion

You've now uncovered the crucial role of **Backend API Endpoints**! They are the communication channels, the server-side doorways that allow our friendly [User Interface](01_user_interface_.md) to talk to the powerful AI "brain" of our application. Each endpoint is like a specialized receptionist, directing your requests (like "Generate Sentences" or "Train Model") to the correct internal function.

In the next chapter, we'll open the `/api/generate` doorway and step inside to see the fascinating process of how our AI actually *creates* those new sentences. Get ready for [Chapter 3: AI Sentence Generation](03_ai_sentence_generation_.md)!

# Chapter 3: AI Sentence Generation

In [Chapter 1: User Interface](01_user_interface_.md), you learned about the friendly buttons and text boxes you interact with. In [Chapter 2: Backend API Endpoints](02_backend_api_endpoints_.md), we saw how clicking a button like "Generate Sentences" sends a message through a special "doorway" (the `/api/generate` endpoint) to the backend.

Now, it's time to step *through* that doorway! What happens inside when the backend receives your request to generate sentences? This is where the magic of **AI Sentence Generation** comes in.

## What Problem Does AI Sentence Generation Solve?

Imagine you have a single idea for a sentence, but you need many different ways to say the same thing. Maybe you're trying to explain a concept in various styles, or you want to provide lots of examples for an AI to learn from. Doing this manually can be slow and challenging.

Our **AI Sentence Generation** component solves this problem. Its job is to take your original sentence and, like a super-creative assistant, rephrase it into a list of similar but differently worded sentences. It's like having a skilled writer who can take a basic idea and spin it into multiple unique versions instantly.

**Central Use Case:** You type "The dog barked loudly." and click "Generate Sentences". This component will then produce similar sentences like:
*   "The canine made a loud noise."
*   "With great volume, the dog vocalized."
*   "A dog let out a powerful bark."
*   ...and several more!

This component is crucial because it provides the diverse data our AI model needs to learn from later.

## Key Concepts

To understand how this "creative writer" works, let's look at its main parts:

### 1. Large Language Model (LLM)

*   **Analogy:** This is the actual "brain" of our creative writer. It's a very advanced computer program trained on massive amounts of text, so it understands language incredibly well.
*   **What it does:** It can read text, understand its meaning, and then generate new, coherent text based on instructions.

### 2. Google's Gemini 2.5 Flash-Lite

*   **Our Specific LLM:** For this project, we're using a specific, powerful LLM developed by Google called "Gemini 2.5 Flash-Lite." It's designed to be fast and efficient for tasks like ours.
*   **How we access it:** We don't run Gemini on our computer. Instead, we send requests to Google's servers where Gemini lives, and it sends back its answers.

### 3. `@google/genai` Library

*   **The Communication Tool:** This is a special tool (a "library" in programming terms) that makes it easy for our backend to "talk" to Google's Gemini LLM. It handles all the complex details of sending requests and receiving responses.
*   **Analogy:** Think of it as a special translator and messenger service that allows our app to communicate with Gemini.

### 4. System Instruction (or "Prompt Engineering")

*   **Giving Clear Orders:** LLMs are powerful, but they need clear instructions. A "system instruction" is like giving Gemini a specific job description. We tell it: "You are an NLP model designed to generate exactly 10 similar sentences, in a JSON array."
*   **Analogy:** If the LLM is a chef, the system instruction is the recipe and the exact cooking method. It ensures the output is exactly what we want.

## How We Generate Sentences

Let's trace what happens when you click "Generate Sentences" in the UI:

```mermaid
sequenceDiagram
    participant User_Interface as User Interface
    participant Backend_API as Backend API Endpoint (/api/generate)
    participant Gemini_AI_Service as Google's Gemini AI

    User_Interface->>Backend_API: POST request (Original Sentence)
    Note over Backend_API: Receives sentence, prepares request for Gemini.
    Backend_API->>Gemini_AI_Service: Send request (Original Sentence + System Instruction)
    Gemini_AI_Service-->>Backend_API: Returns 10 rephrased sentences (JSON format)
    Note over Backend_API: Parses JSON, handles any errors.
    Backend_API-->>User_Interface: Sends list of rephrased sentences
    User_Interface->>User_Interface: Displays generated sentences on screen
```

1.  **Your Sentence Arrives:** The `/api/generate` endpoint in our backend receives your original sentence from the [User Interface](01_user_interface_.md).
2.  **Instructions Prepared:** The backend combines your sentence with our special "system instruction" for Gemini. This tells Gemini not just *what* to rephrase, but *how* to do it (e.g., "produce 10 sentences, similar meaning, different phrasing, simple vocabulary, in a JSON array").
3.  **Talk to Gemini:** Using the `@google/genai` library, the backend sends this combined request to Google's powerful Gemini servers.
4.  **Gemini's Creativity:** Gemini processes the request. It uses its vast knowledge of language to understand your sentence and then creatively generates 10 new sentences that match our instructions.
5.  **Receiving the Output:** Gemini sends back its generated sentences, packaged neatly as a JSON array of strings.
6.  **Backend Processes & Returns:** Our backend receives this JSON. It checks for any errors and then sends the list of generated sentences back to your [User Interface](01_user_interface_.md).
7.  **Display on Screen:** The UI then displays these new sentences for you to review, edit, or remove.

## Diving into the Code (`pages/api/generate.ts`)

Let's look at the actual code that makes this happen. This file lives in `pages/api/generate.ts`.

### 1. Setting Up Gemini

First, we need to import the necessary tools and set up our connection to Google's Gemini.

```typescript
// File: pages/api/generate.ts (snippet 1)
import type { NextApiRequest, NextApiResponse } from 'next'; // For handling web requests
import { GoogleGenAI } from '@google/genai'; // Our tool to talk to Gemini

const apiKey = process.env.GEMINI_API_KEY; // Your secret key to access Gemini

if (!apiKey) {
  // If the key isn't set, the app can't talk to Gemini!
  throw new Error('GEMINI_API_KEY environment variable not set.');
}

const ai = new GoogleGenAI({ apiKey }); // Create a new Gemini "object"
const MODEL_NAME = 'gemini-2.5-flash-lite'; // The specific Gemini model we're using
```

*Explanation:*
*   We import `GoogleGenAI` which is the library that helps us communicate with Gemini.
*   `GEMINI_API_KEY` is like a secret password that allows our app to use Google's Gemini service. It's stored securely in an environment variable (you'll set this up outside the code).
*   `new GoogleGenAI({ apiKey })` creates an instance, `ai`, which we'll use to send requests to Gemini.
*   `MODEL_NAME` specifies which version of Gemini we want to use.

### 2. Giving Gemini Instructions

This is the "recipe" we give to Gemini so it knows exactly what kind of sentences to create and how to format them.

```typescript
// File: pages/api/generate.ts (snippet 2)
const SYSTEM_INSTRUCTION = `You are an NLP model designed to generate a list of exactly 10 sentences that are grammatically correct and contextually similar to the user with simple vocabulary's input sentence, but with different phrasing and sentence structure. 
Your entire response must be a valid JSON array of strings, where each string is one of the generated sentences. DO NOT include any explanatory text, markdown outside of the JSON block, or numbering.
Example response: ["Sentence one.", "Sentence two.", "Sentence three.", "Sentence four.", "Sentence five.",...]`
```

*Explanation:*
*   `SYSTEM_INSTRUCTION` is a long string that tells Gemini its role and rules. It's crucial for getting consistent and correctly formatted output.
*   We specifically ask for `exactly 10 sentences`, `similar context`, `different phrasing`, `simple vocabulary`.
*   Most importantly, we demand that the `entire response must be a valid JSON array of strings`. This helps our code easily understand Gemini's output.

### 3. Handling the Request and Talking to Gemini

This is the main function that handles the request from the UI and interacts with Gemini.

```typescript
// File: pages/api/generate.ts (snippet 3)
export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse
) {
  if (req.method !== 'POST') { // Only allow POST requests (sending data)
    return res.status(405).json({ error: 'Method Not Allowed' });
  }

  const { sentence: inputSentence } = req.body; // Get the sentence from the UI

  if (!inputSentence) { // Make sure a sentence was actually sent
    return res.status(400).json({ error: 'Missing sentence in request body.' });
  }

  const prompt = `Input sentence to rephrase: "${inputSentence}"`; // What we ask Gemini

  try {
    const response = await ai.models.generateContent({ // Ask Gemini to generate content
      model: MODEL_NAME, // Which Gemini model to use
      contents: [{ role: 'user', parts: [{ text: prompt }] }], // Your prompt as the user
      config: {
        systemInstruction: SYSTEM_INSTRUCTION, // Our detailed instructions from above
        responseMimeType: 'application/json', // Tell Gemini to respond in JSON
        responseSchema: { type: 'array', items: { type: 'string' } }, // Expect an array of strings
        temperature: 0.8, // How creative/diverse the sentences should be (0.0-1.0)
        maxOutputTokens: 1024, // Max length of Gemini's response
      },
    });

    const jsonText = (response.text as string).trim(); // Get the raw text from Gemini
    
    // ... (Error handling and JSON parsing in next snippet) ...

    return res.status(200).json({ generatedSentences }); // Send back the good sentences!
    
  } catch (error) { // If anything goes wrong with Gemini
    console.error('Gemini API Error:', error);
    return res.status(500).json({ error: 'Gemini API call failed.' });
  }
}
```

*Explanation:*
*   This `handler` function is the core of our API endpoint.
*   `req.method !== 'POST'` ensures that only requests that are *sending* data are processed.
*   `const { sentence: inputSentence } = req.body;` extracts your original sentence from the incoming request.
*   `ai.models.generateContent(...)` is the actual call to Google's Gemini.
    *   `contents`: This is where your `prompt` (the sentence to rephrase) goes.
    *   `config`: This holds all the specific instructions we want Gemini to follow, including our `SYSTEM_INSTRUCTION`, `responseMimeType` (telling it to give us JSON), `responseSchema` (what the JSON should look like), and `temperature` (making the output more creative).
*   `await` means our code waits here until Gemini finishes its work and sends a `response` back.
*   If everything goes well, the `generatedSentences` are sent back to the [User Interface](01_user_interface_.md) with a `200 OK` status.
*   The `try...catch` block helps us gracefully handle any problems that might occur when talking to Gemini (e.g., network issues, invalid API key).

### 4. Parsing Gemini's Response

Gemini sends back a string that *looks* like JSON. We need to convert it into an actual list (array) that our JavaScript code can use.

```typescript
// File: pages/api/generate.ts (snippet 4 - part of the try block)
    // ... (previous code) ...

    const jsonText = (response.text as string).trim(); // Get the raw text from Gemini

    let generatedSentences: string[]; // Declare a variable to hold our parsed sentences
    
    try {
      // The response text is the JSON string, parse it into a JavaScript array
      generatedSentences = JSON.parse(jsonText); 
      if (!Array.isArray(generatedSentences)) { // Double-check it's an array
        throw new Error('Model did not return a valid JSON array.');
      }
    } catch (e) {
      console.error('Failed to parse model output as JSON:', jsonText);
      return res.status(500).json({ 
        error: 'Model output was not in the expected JSON format.', 
        rawOutput: jsonText // Useful for debugging
      });
    }

    // Success: return the array of sentences
    return res.status(200).json({ generatedSentences });
    
    // ... (rest of the catch block) ...
```

*Explanation:*
*   `JSON.parse(jsonText)` takes the raw text from Gemini (which we ensured is formatted as JSON with our `SYSTEM_INSTRUCTION` and `config`) and turns it into a real JavaScript array of strings.
*   We add a check `if (!Array.isArray(generatedSentences))` to ensure that even if Gemini *tried* to send JSON, it's actually an array as expected.
*   If anything goes wrong during this parsing step, we send an error back to the UI, sometimes including the `rawOutput` for debugging.

### `@google/genai` in `package.json`

To use `GoogleGenAI`, we need to make sure it's listed as a dependency in our project. You can see it in `package.json`:

```json
// File: package.json (snippet)
{
  // ...
  "dependencies": {
    "@google/genai": "^1.20.0", // This line ensures the library is available!
    "@xenova/transformers": "^2.17.2",
    // ... other dependencies ...
  },
  // ...
}
```
*Explanation:* This entry tells our project to download and use the `@google/genai` library, so our code can access functions like `GoogleGenAI`.

## Conclusion

You've now seen how our `nlp-app-matching-sentence` uses the power of AI to generate new sentences! This component acts as a creative assistant, taking one sentence and, with the help of Google's Gemini LLM and clear instructions, spinning it into multiple, similar rephrased versions. This process is vital for creating the rich dataset our AI will learn from.
