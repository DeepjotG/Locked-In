# Software Development Intern Application Responses

## Tell us about a past project you've worked on (either at work, school, or for fun!)

**Project: "Locked-In" - An AI-Powered Productivity Assistant**

I recently built a desktop application called **Locked-In**, designed to help users maintain focus during deep work sessions. While traditional distraction blockers rely on simple process blacklists (e.g., blocking `chrome.exe` entirely), I found this approach too rigid for modern workflows where browsers are essential for both work and entertainment.

**The Solution:**
I developed a Python-based application using **PyQt6** for the GUI that intelligently monitors user activity. The core innovation is a privacy-focused, local AI pipeline that runs in the background.

**Technical Implementation:**
- **Process Monitoring:** The app tracks active windows and classifies them as "Work", "Entertainment", or "Mixed" (like browsers) using `psutil` and `win32gui`.
- **Local VLM Analysis:** For "Mixed" applications, I implemented a two-stage Vision Language Model pipeline using **Ollama** and **Ministral 3B**.
  - *Stage 1:* Captures a screenshot and generates a privacy-preserving text description of the screen content.
  - *Stage 2:* A reasoning model compares this description against the user's stated "Work Topic" (e.g., "Coding a React App" vs. "Watching Gaming Streams") to determine if they are distracted.
- **Intervention:** If distraction is detected, an animated penguin character pops up to gently nudge the user back to work, adding a fun, gamified element to the productivity loop.

**Outcome:**
The project successfully demonstrated that we can build smart, context-aware productivity tools that respect user privacy by keeping all data processing local, without needing to send screenshots to the cloud.

---

## Tell us why you're interested in joining the Engineering team @ Wealthsimple!✱

I am drawn to Wealthsimple because it sits at the perfect intersection of **meaningful impact** and **engineering excellence**.

First, I deeply resonate with the mission of democratizing finance. Building software that empowers people to take control of their financial future—regardless of their starting capital—is the kind of high-impact work I want to dedicate my time to.

Second, as a user, I've always admired Wealthsimple's ability to take complex financial systems and wrap them in an incredibly intuitive, simple, and reliable user experience. This "simplicity" is the hallmark of sophisticated engineering. I am eager to learn from a team that values clean architecture, robust automated testing, and a culture of shipping high-quality code.

Finally, the opportunity to work on scalable systems that handle sensitive data presents the kind of technical challenges I thrive on. I want to grow as an engineer in an environment that pushes the boundaries of what fintech products can be, and I believe my background in building full-stack applications and my curiosity for new technologies (like the local LLMs in my recent project) would make me a strong contributor to the team.
