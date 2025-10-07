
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
```

## Chapters

1. [User Interface
](01_user_interface_.md)
2. [Backend API Endpoints
](02_backend_api_endpoints_.md)
3. [AI Sentence Generation
](03_ai_sentence_generation_.md)
4. [Model Training & Data Persistence
](04_model_training___data_persistence_.md)
5. [Sentence Embedding Model
](05_sentence_embedding_model_.md)
6. [Sentence Similarity Tester
](06_sentence_similarity_tester_.md)

---