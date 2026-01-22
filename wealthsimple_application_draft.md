# Wealthsimple Software Development Intern Application - Draft Responses

## Question 1: Tell us about a past project you've worked on (either at work, school, or for fun!)

### Draft Response:

**Project: Locked-In - AI-Powered Productivity Companion**

I built Locked-In, a desktop productivity application that helps users stay focused by detecting distractions in real-time using AI. The app monitors your screen activity and gently (or increasingly assertively!) nudges you back to work when it detects you're off-task.

**The Problem I Solved:**
We've all been there - you open your laptop to work, and an hour later you're deep in YouTube rabbit holes or scrolling social media. I wanted to create something that keeps you accountable without being intrusive or relying on simple blocklists that are easy to circumvent.

**Technical Implementation:**

- **Desktop Application (PyQt6):** Built a clean, responsive GUI with a custom toggle switch, animated penguin popup, and session tracking dashboard. The UI includes profile management, session history, and real-time monitoring controls.

- **AI-Powered Distraction Detection:** Integrated Ollama to run a two-stage Vision Language Model (VLM) pipeline locally:
  - Stage 1: Screenshot analysis to describe what's visible on screen
  - Stage 2: Contextual reasoning about whether the content aligns with the user's work goals
  
- **Smart Process Classification:** Created a classification system that categorizes applications as Work/Mixed/Entertainment based on the user's profile. Mixed processes (like browsers) trigger the VLM analysis, while entertainment apps are flagged immediately.

- **Profile-Based Personalization:** Users create profiles that define their work context (e.g., "CS Student" vs "Writer"), and the system adapts what counts as "productive" accordingly.

- **Privacy-First Architecture:** All processing happens locally - screenshots are analyzed on-device using Ollama, and data never leaves the user's machine.

**Key Technical Challenges:**

1. **Performance Optimization:** Implemented intelligent caching to avoid redundant LLM calls when users stay on the same window/tab.

2. **Responsive UI:** Used QThread workers for async LLM inference to keep the UI responsive during analysis.

3. **Context-Aware Detection:** Built logic to detect when users tab away from suspicious content, canceling ongoing analysis to avoid false positives.

**Tech Stack:** Python, PyQt6, Ollama (ministral-3:8b model), mss (screenshots), psutil/pywin32 (process monitoring), JSON (persistence)

This project taught me a lot about building production-quality desktop applications, integrating ML models into user-facing products, and designing systems that respect user privacy while delivering intelligent features.

---

## Question 2: Tell us why you're interested in joining the Engineering team @ Wealthsimple!

### Draft Response:

I'm excited about Wealthsimple for three main reasons:

**1. Mission That Resonates:**
Wealthsimple's mission of making financial services accessible to everyone aligns with something I care deeply about. Growing up, I saw how confusing and intimidating traditional financial products can be for people who don't have financial advisors or didn't study finance. Building technology that democratizes access to wealth-building tools is meaningful work.

**2. Engineering Culture & Scale:**
From what I've read about Wealthsimple's engineering blog and tech talks, your team tackles genuinely interesting problems - from building real-time trading infrastructure to designing intuitive mobile experiences. I'm drawn to teams that balance shipping quickly with building systems that scale, and Wealthsimple seems to embody that balance.

The chance to work on systems that handle real money and real user trust is both challenging and exciting. The stakes are high, which means the engineering standards are too - that's exactly the environment where I want to learn and grow.

**3. Product-Focused Engineering:**
I love building products that users actually interact with. My productivity app project showed me how rewarding it is to solve real problems for real people. At Wealthsimple, I'd get to work on features that directly impact how people manage and grow their money - whether that's improving the onboarding experience, building new investment products, or optimizing the trading experience.

I'm particularly interested in how Wealthsimple thinks about making complex financial concepts approachable through design and technology. The intersection of fintech, UX, and engineering is where I want to develop my career.

**What I'd Bring:**
My experience building Locked-In demonstrates that I can:
- Design and implement full-stack applications end-to-end
- Integrate ML/AI systems into user-facing products thoughtfully
- Write production-quality code with attention to UX and performance
- Learn new technologies quickly (I picked up PyQt6 and Ollama specifically for this project)

I'm eager to apply these skills to problems with real financial impact and learn from Wealthsimple's experienced engineering team.

---

## Tips for Customization:

1. **Personalize the "why Wealthsimple" section** - Add any specific features you've used, blog posts you've read, or talks you've watched from Wealthsimple engineers.

2. **Add specific metrics if available** - e.g., "achieved sub-200ms response times for VLM analysis" or "tested with 50+ applications"

3. **Connect to your coursework/background** - Mention relevant courses, other projects, or experiences that complement this story.

4. **Keep it conversational** - These drafts are detailed; you may want to trim them depending on character limits.

5. **Show enthusiasm authentically** - Use your own voice and specific reasons why Wealthsimple appeals to YOU.
