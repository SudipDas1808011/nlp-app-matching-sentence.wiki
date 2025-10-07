# AI Sentence Generation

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

In the next chapter, we'll take these generated sentences and learn how we "teach" our AI model using them. Get ready for [Chapter 4: Model Training & Data Persistence](04_model_training___data_persistence_.md)!
