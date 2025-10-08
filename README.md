🚀 AI Component Generator

A React + Vite web application built with TailwindCSS that allows you to generate mini or intermediate web apps from user prompts. Users can preview the generated app live and copy the code for use in other projects. 💻✨

✨ Features

🖊️ Generate web apps dynamically based on your prompts

👀 Preview generated code live in-browser

📋 Copy code easily for reuse

🛠 Technologies Used

React.js + Vite – frontend framework and bundler

TailwindCSS – styling

🔑 Gemini API Integration

This project uses the Gemini API to generate code based on user prompts.

You need a Gemini API key to use this feature.

To get a key, search for “Gemini API key” in your browser 🌐

Add your API key to your frontend .env file.

⚡ Installation / Setup

Clone the repository:

git clone <your-repo-url>


Install dependencies:

cd client
npm install


Create a .env file in the frontend (client) folder:

VITE_API_BASE_URL=<Gemini API endpoint or proxy>
VITE_GEMINI_API_KEY=<your-gemini-api-key>


Start the frontend server:

npm run dev

🌐 Deployment on Render

Deploy the frontend as a Static Site.

Set all environment variables in Render, including VITE_API_BASE_URL and VITE_GEMINI_API_KEY ✅

🎯 Usage

Open the frontend in your browser 🌐

Enter a description of the app you want to generate 🖊️

Preview the generated app live 👀

Copy the code to use in your own projects 📋

📚 License

This is a learning and personal project, so no license is required.
