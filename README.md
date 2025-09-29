 Customer Support Chatbot

This project implements a based customer support chatbot that:

Classifies user queries into 3 categories → Billing, Technical Support, General Inquiry.

Detects negative sentiment (e.g., “angry”, “frustrated”) and escalates to a human agent.

Provides automatic responses for common questions.

 Features

Rule-based classification using keyword matching.

Sentiment detection for frustrated customers.

Predefined responses for common queries.

Unknown category fallback to connect with support.

 Project Structure
customer-support-chatbot/
│
├── chatbot.py          # Main chatbot logic
├── chatbot_ui.py       # Simple UI (Streamlit or Gradio)
├── requirements.txt    # Python dependencies
├── README.md           # Project documentation

 Installation
1 Clone repository
git clone https://github.com/your-username/customer-support-chatbot.git
cd customer-support-chatbot

2 Install dependencies
pip install -r requirements.txt

3 Run chatbot

If using Streamlit UI:

streamlit run chatbot_ui.py


Or with Gradio UI:

python chatbot_ui.py

 Example Questions

Try asking:

Billing: "How can I update my payment method?"

Technical: "My internet is not working."

General: "What are your business hours?"

Sentiment: "I'm frustrated, nothing works!"

Unknown: "Do you have promotions?"

 Requirements

Python 3.8+

streamlit or gradio

Install via:

pip install streamlit gradio

👩‍💻 Author

Developed as part of a Capstone Project for building a Customer Support Chatbot.
