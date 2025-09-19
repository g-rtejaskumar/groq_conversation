# Groq API: Conversation Management & Classification

This project is a submission for an internship assignment demonstrating conversation management and structured data extraction using the Groq API.

---

## 🚀 Features Implemented

### Task 1: Conversation Management
- **Conversation History**: Maintains a running history of user-assistant interactions.
- **Periodic Summarization**: Automatically summarizes the chat history after every `k` turns (e.g., every 3rd turn) to keep the context concise.
- **Custom Truncation**: Supports truncating the history based on the last `n` turns or by a maximum character limit.

### Task 2: Information Extraction with JSON Schema
- **JSON Schema**: A schema is defined to extract 5 key details: `name`, `email`, `phone`, `location`, and `age`.
- **Structured Output**: Uses Groq's tool-calling (function-calling) feature to parse unstructured chat messages and return structured JSON data.
- **Validation**: The output is validated to ensure it's a valid dictionary before being presented.

---

## 🔧 How to Run

1.  **Clone the Repository**:
    ```bash
    git clone [https://github.com/your-username/groq_conversation.git]
    ```
2.  **Open in Google Colab**: Upload the `.ipynb` notebook file to Google Colab.
3.  **Add API Key**: In the first code cell, replace `"YOUR_GROQ_API_KEY_HERE"` with your own Groq API key.
4.  **Run All Cells**: Click on **Runtime → Run all** to execute the notebook and see the outputs for all demonstrations.
