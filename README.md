# Serenity

**AI-assisted mental health chat platform with clinician-facing profiles**

Postgraduate Diploma project — Information & Communication Technology (Data Science & AI), CPUT.

## Overview

Serenity is a web platform where users can talk to an AI chat assistant about what they're experiencing, and have that conversation distilled into a structured profile that a mental health professional can use to understand the person's concerns and plan how best to support them.

The goal isn't to replace a therapist or diagnose anyone — it's to lower the barrier to a first conversation, and to hand the professional a useful starting point instead of a blank intake form.

## The Problem

Getting a first appointment with a mental health professional often means describing what's wrong from scratch, sometimes to an intake worker, then again to a clinician — which can be a real barrier for people who are already struggling to put their experience into words. Serenity aims to:

- Give people a low-pressure way to start articulating what they're going through, at their own pace.
- Turn that conversation into a structured summary a professional can actually use, instead of raw chat logs.
- Reduce the time a clinician spends on intake, and increase the time they can spend on care.

## How It Works

1. **Conversational intake** — the user chats with an AI assistant about how they're feeling and what they're dealing with. The assistant asks follow-up questions to understand context, not to diagnose.
2. **Profile generation** — the conversation is summarized into a structured profile: key concerns, possible themes, and relevant context, in a a format designed for clinical review.
3. **Clinician view** — a mental health professional can review a user's profile to understand their situation before or during a first session, cutting down repetitive intake.

## Key Features

- [ ] AI-guided chat interface for users
- [ ] Automated summarization of chat history into a structured profile
- [ ] Clinician-facing dashboard to review client profiles
- [ ] User authentication and account management
- [ ] [Add/remove features to match what you actually built]

## Tech Stack

- **Frontend:** React
- **Backend:** Node.js / [Express or your framework]
- **Database:** [e.g. MongoDB / PostgreSQL — fill in]
- **AI/NLP:** [e.g. OpenAI API, a specific model, or custom NLP pipeline — fill in]
- **Other tools:** [Auth provider, hosting target, etc.]

## Status & Limitations

This was built as an academic project and has **not been deployed or clinically validated**. Before this could be used with real users, it would need (at minimum):

- Review by qualified mental health professionals on the clinical usefulness and safety of the generated profiles.
- A clear plan for crisis situations — e.g. detecting when a user may be in immediate danger and directing them to emergency services or a crisis line rather than continuing the chat flow.
- Data protection and privacy safeguards appropriate to health data (e.g. POPIA in South Africa, or HIPAA/GDPR depending on jurisdiction), including encryption, access controls, and informed consent.
- Testing for bias in how the AI interprets and summarizes different users' experiences.

## Screenshots

> Add screenshots here, e.g.:
> `![Chat interface](./screenshots/chat.png)`
> `![Clinician dashboard](./screenshots/dashboard.png)`

## Project Context

Built as part of my Postgraduate Diploma in Information & Communication Technology (Data Science & AI major) at CPUT, Dec 2025. [Add a line here on what specifically you focused on for your dissertation/capstone write-up, if relevant — e.g. the NLP summarization approach, or the UX research behind the chat flow.]

## Author

Unathi Mtwa — mtwaunathi@gmail.com · www.linkedin.com/in/unathi-mtwa · https://github.com/Unathimtwa/Capstone-Project

---

*If you or someone you know is in crisis, please contact a local emergency service or a crisis line rather than relying on this or any prototype application.*
