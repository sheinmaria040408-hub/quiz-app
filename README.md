# QuizPulse — Interactive Web Quiz Application

**QuizPulse** is a full-stack web application for conducting interactive timed quizzes with result tracking, category selection, and local persistence. Developed as a comprehensive course project (Labs 1–15) in Software Engineering at Igor Sikorsky Kyiv Polytechnic Institute (KPI).

**Author:** Mariia Shein 
---
## Key Features
**Timed Quiz Mode:** 15-second countdown timer per question with instant visual feedback and score calculation.
**Category Selection:** Choose between different question sets served dynamically from the backend API.
**Persistent Score History:** Automatically saves completed quiz attempts, scores, and timestamps locally in the browser using **IndexedDB**.
**Clean SPA Experience:** Fast client-side navigation (`Home`, `Quiz`, `History`) without full-page reloads.
**XSS-Safe Data Handling:** Incoming API payloads are sanitized before rendering to prevent DOM-based XSS vulnerabilities.
