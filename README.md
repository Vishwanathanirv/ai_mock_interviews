# AI mock interviews

A voice mock interview app. You answer out loud, it turns speech into text, generates the questions, and scores the interview at the end. This is the first version. Rehearse is the rebuild.

Live: https://ai-mock-interviews-weld-eta.vercel.app

## Stack

Next.js, TypeScript, Firebase, Vapi for voice, Gemini for questions and feedback.

## Run

```
npm install
npm run dev
```

It needs Firebase credentials (`FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY`) and a Vapi web token (`NEXT_PUBLIC_VAPI_WEB_TOKEN`).
