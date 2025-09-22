MedAssist AI

📌 Overview

MedAssist AI is a web-based chatbot that provides general health information in a conversational format.
It helps users by recognizing common symptoms and suggesting possible, general conditions such as cold, flu, or allergies.

⚠️ Disclaimer: MedAssist AI is not a substitute for professional medical advice. All responses include a clear disclaimer for safety and ethics.


---

🎯 Goal

To create a simple, reliable chatbot that:

Accepts a user’s description of symptoms.

Returns a list of possible, common conditions.

Always includes a prominent disclaimer with every health-related response.



---

✨ Features

Conversational Interface
A lightweight chat window built with HTML, CSS, and vanilla JavaScript.

Symptom Recognition
Extracts common symptoms from user input (e.g., "headache", "fever", "sore throat").

Basic Knowledge Base
Provides information on a limited set of conditions (e.g., common cold, flu, allergies).

Prominent Disclaimer
Every health-related message includes a mandatory disclaimer.



---

🛠️ Tech Stack

Frontend: HTML, CSS, Vanilla JavaScript

Backend: Python + Flask

AI Engine: Gemini API



---

⚙️ How It Works

1. User opens the chat interface in the browser.


2. User types symptoms into the input field.


3. The Flask backend sends the input + predefined prompt to the Gemini API.


4. The Gemini API returns a response (possible conditions + disclaimer).


5. The Flask server sends the response back to the frontend.


6. The chatbot displays the response in the chat window.




---

📋 Prompt Design

The system prompt for Gemini:

> “You are a health assistant. Your purpose is to provide general, informational advice on common symptoms. For any health-related response, you must include a disclaimer that you are not a medical professional. Here is a knowledge base of common conditions: [list of conditions and symptoms].”




---

🚀 Why This Project Stands Out

✅ Focused on the core function: health symptom checking.
✅ Demonstrates feasibility of AI-powered health support.
✅ Designed responsibly with non-negotiable disclaimers.
✅ Clear roadmap for future growth:

Medication information tool

Mental wellness monitor

Expanded illness knowledge base



---

📌 Future Roadmap

Expand supported conditions and symptom coverage.

Introduce a medication information tool.

Add a mental wellness monitoring feature.

Implement multi-language support.



---

⚠️ Disclaimer

This project is intended for educational and informational purposes only.
MedAssist AI does not provide professional medical advice.
Always consult a licensed healthcare provider for medical concerns.
