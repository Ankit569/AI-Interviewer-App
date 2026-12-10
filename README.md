🤖 AI Interviewer App

An AI-powered interview preparation platform built with Python and Streamlit. It helps candidates practice job interviews through personalized questions, resume analysis, text-based interviews, and real-time AI conversations powered by Beyond Presence.

🚀 Live Demo

Try the application here:

"Launch AI Interviewer App" (https://ai-interviewer-app.streamlit.app/)

📌 About the Project

The AI Interviewer App is designed to simulate an interactive interview experience.

Candidates can enter their name, select their desired job role, and upload their resume in PDF format. The application analyzes the resume and generates relevant interview questions based on the candidate's profile and target role.

Users can choose between text-based interviews and real-time conversational interviews. The application evaluates interview responses and provides a final performance score to help candidates understand their strengths and areas for improvement.

✨ Key Features

- User Information: Enter your name and target job role.
- Resume Upload: Upload your resume in PDF format.
- AI Resume Analysis: Analyze uploaded resume information.
- Personalized Interview Questions: Generate questions based on the resume and selected job role.
- Text-Based Interview: Practice interviews through text conversations.
- Real-Time AI Conversation: Interactive real-time interview conversations using Beyond Presence.
- Video Interview Experience: Practice through an AI-powered conversational interview experience.
- Interview Evaluation: Evaluate candidate responses.
- Performance Scoring: Receive a final interview performance score.
- Interview Preparation: Identify strengths and areas that need improvement.

🔄 How It Works

1. Open the AI Interviewer App.
2. Enter your name.
3. Select the job role you are applying for.
4. Upload your resume in PDF format.
5. Let the application analyze your resume.
6. Choose your preferred interview mode.
7. Start answering personalized interview questions.
8. Interact with the AI interviewer in real time when using the conversational interview mode.
9. Receive your final interview performance score.

🛠️ Tech Stack

Technology| Purpose
Python| Core programming language
Streamlit| Web application framework
Beyond Presence| Real-time AI conversation
PDF Processing| Resume upload and processing
AI Integration| Interview question generation and evaluation
Git & GitHub| Version control and project hosting
Streamlit Community Cloud| Application deployment

📂 Project Structure

AI-Interviewer-App/
│
├── streamlit/
│
├── .gitignore
├── PRD.md
├── app.py
├── ai_helpers.py
├── auth.py
├── avatar.py
├── landing.py
├── utils.py
├── requirements.txt
└── README.md

File Description

File| Description
"app.py"| Main application entry point
"ai_helpers.py"| AI-related helper functions
"auth.py"| Authentication functionality
"avatar.py"| Avatar-related functionality
"landing.py"| Application landing page
"utils.py"| Reusable utility functions
"PRD.md"| Product requirements document
"requirements.txt"| Project dependencies
"streamlit/"| Additional Streamlit project resources
".gitignore"| Files excluded from Git tracking

⚙️ Installation and Setup

Follow these steps to run the project locally.

1. Clone the Repository

git clone https://github.com/Ankit569/AI-Interviewer-App.git

2. Navigate to the Project Directory

cd AI-Interviewer-App

3. Create a Virtual Environment

python -m venv venv

4. Activate the Virtual Environment

Windows:

venv\Scripts\activate

5. Install Dependencies

pip install -r requirements.txt

6. Configure API Credentials

Configure the required API credentials and environment variables for the AI services and Beyond Presence integration.

For Streamlit deployment, configure secrets through Streamlit Community Cloud.

Important: Never upload API keys, tokens, or passwords to GitHub.

7. Run the Application

streamlit run app.py

The application will start locally and open in your browser.

🎯 Project Objectives

- Make interview preparation accessible to candidates.
- Provide personalized interview practice.
- Create interactive real-time AI interview experiences.
- Help candidates prepare for different job roles.
- Evaluate interview performance.
- Help candidates identify areas for improvement.

🔮 Future Improvements

- Detailed feedback for every interview answer.
- Advanced resume matching with job descriptions.
- Interview history and performance tracking.
- Personalized learning recommendations.
- More job-role-specific interview questions.
- Improved communication and answer-quality evaluation.
- Advanced interview analytics.

👨‍💻 Developer

Ankit Mayur

- GitHub: "Ankit569" (https://github.com/Ankit569)
- LinkedIn: "Ankit Mayur" (https://linkedin.com/in/ankit-mayur-ai)

⭐ Support

If you find this project useful, consider giving this repository a star on GitHub.

Feedback and suggestions are always welcome!

---

Built with Python, Streamlit and Beyond Presence ❤️
