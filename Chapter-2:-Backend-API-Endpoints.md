# Backend API Endpoints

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