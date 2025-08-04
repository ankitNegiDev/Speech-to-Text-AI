# Speech-to-Text AI

A full-stack web application that converts speech into text using AssemblyAI. Users can record or upload audio,view,edit and delete the transcriptions, and (coming soon) translate them using DeepL. Built with a modern MERN stack and cloud storage.

---

## Live Demo

🔗 [View App](https://speech-to-text-ai-frontend.vercel.app/)

---

## Repositories

- Frontend: [speech-to-text-frontend](https://github.com/ankitNegiDev/Speech-To-Text-Ai-Frontend)
- Backend: [speech-to-text-backend](https://github.com/ankitNegiDev/Speech-To-Text-Ai-Backend)

---

## Tech Stack

**Frontend:**

- React
- Tailwind CSS
- Clerk Auth (for user auth)
- Axios/Fetch

**Backend:**

- Node.js
- Express.js
- MongoDB
- Multer (for audio uploads)
- Cloudinary (for audio storage)
- AssemblyAI (for transcription)
- DeepL API (translation – upcoming)
- Express Rate Limiter
- CORS, dotenv

---

## Features

- Record or upload audio files
- Real-time transcription status & progress feedback
- View and edit generated transcripts
- Supports both guest and authenticated users
- Transcription history saved for logged-in users
- Translation support (via DeepL) — coming soon!
- Translation caching via MongoDB to avoid repeated API calls
- Express-based rate limiting for API protection
- Cloudinary for secure audio file storage
- Planned: Redis for in-memory caching and faster translation lookups

---

## How It Works

## 🔍 How It Works

1. **User uploads or records an audio file**
2. **Audio is sent to the backend** where it is stored on **Cloudinary using Multer**  
   → Cloudinary returns a secure URL which is then used by server for transcribing the audio.
3. **Backend sends the Cloudinary audio URL to AssemblyAI** for transcription
4. **AssemblyAI returns the transcribed text** which is shown to the user.
5. If the user requests a **translation** then
   - First we will check in **MongoDB for a cached translation**
   - If not found then a request will be made to the **DeepL API** or any other free Translation api *(feature coming soon)*
6. **User can view, edit, and delete transcriptions** from their history *(if logged in)*

---

## 📸 Screenshots

![Home Page](/site0.png)
![loged in page](/site01.png)
![Home Page with loged in user](/site02.png)
![Transcription Page](/site03.png)
![transcribe page generating transcription](/site04.png)
![transcribe page with transcription](/site05.png)
![transcribe page with edit transcription](/site06.png)
![transcribe page with transcribption hisotry](/site07.png)

---

---

## 📜 License

This project is open-source and available under the [MIT License](LICENSE).
