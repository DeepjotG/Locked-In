# Locked-In Resume Bullet Points (Nwhacks 2026)

**Locked-In** | Python, PyQt6, Ollama, PyTorch, Ministral-8b § January 2026

*   Engineered a privacy-first distraction detection pipeline using a local Ministral-3 8B VLM, achieving context-aware monitoring by processing screenshot semantics against user-defined work profiles without data leaving the device.
*   Optimized local inference performance by implementing a hybrid monitoring architecture that triggers resource-intensive VLM analysis only when ambiguous "mixed-use" processes (e.g., browsers) exceed a 30-second active threshold.
*   Developed a behavioral enforcement system using PyQt6 that interrupts detected distractions with a persistent, always-on-top overlay, requiring active user disengagement (3-click verification) to resume work.
*   Enhanced system reliability by implementing a self-correcting JSON parsing mechanism that automatically prompts the LLM to reformat malformed outputs, ensuring continuous operation despite non-deterministic model responses.
