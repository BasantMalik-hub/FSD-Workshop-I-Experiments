# Experiment 12: Student Management System Using MERN, Docker and Render (Value Added)

## Aim
Build a Student Management System using React (Vite), Express, and MongoDB, containerize the backend with Docker, and deploy on Render.

## Steps to Run Locally
**Backend:**
```bash
cd Experiment-12-MERN-Student-System/backend
npm install
cp .env.example .env
npm start
```
**Frontend:**
```bash
cd Experiment-12-MERN-Student-System/frontend
npm install
cp .env.example .env
npm run dev
```

## Result
Verified locally end-to-end against local MongoDB (`mongodb://127.0.0.1:27017/studentDB`), Express backend (`http://localhost:5000`), and React/Vite frontend (`http://localhost:5173`):

- Backend health check `GET /health` returned `{"status":"ok"}`.
- Added student `ECE120 - Priya Nair (21) - ECE` via the React form UI.
- Reloaded `http://localhost:5173/` and confirmed all 6 students persisted from MongoDB:
  ```text
  CSE001 - Aarav Sharma (20) - CSE
  CSE102 - Diya (22) - CSE
  CSE103 - Kabir (22) - IT
  CSE104 - Meera (20) - ECE
  CSE105 - Rohan (23) - IT
  ECE120 - Priya Nair (21) - ECE
  ```
- Verified `DELETE /api/students/:id` removed the test record cleanly (`{"message":"Student deleted"}`).
- Verified backend Docker image build from `backend/`: `docker build -t sms-backend .` → `sms-backend:latest` (`228MB`, `node:20-alpine`, `npm ci --omit=dev`).
- Verified frontend production build: `npm run build` (`dist/index.html`, `dist/assets/index-CeZ8kuyt.js` built in `1.23s`).
- Genuine browser screenshot saved to `output/Experiment-12.png`.

*(Render + MongoDB Atlas cloud deployment pending manual Atlas URI and Render setup.)*
