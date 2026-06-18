```text
To run the checklist against your own project, copy the prompt below and paste it into a context-aware coding agent (like Codex, GitHub Copilot, or Claude Code) while your repository is loaded as context.
```

---

Act as an expert Research Software Engineer (RSE) and DevOps auditor specializing in reproducible science and long-term software sustainability. 

Analyze this repository against the principles of "bioinformatics tool longevity and future-proofing." Your goal is to identify barriers that will cause this tool to stop functioning or become un-runnable within the next 3 to 5 years (e.g., when current servers go down, APIs change, or dependencies deprecate).

Please evaluate the repository and provide a markdown report covering the following 4 areas:

1. INTERFACE DECOUPLING (Wrapper vs. Engine)
- Is the core scientific logic/computation deeply entangled with a web framework (Flask, FastAPI, Shiny, Streamlit)?
- Recommend how to cleanly expose the core logic as a standalone CLI tool or Python library so it can survive even if the web interface goes dark.

2. CONTAINERIZATION & DEPENDENCY RIGIDITY
- Look at the existing dependency files (requirements.txt, environment.yml, pyproject.toml, Dockerfile).
- Are versions pinned strictly, loosely, or not at all? Identify unpinned dependencies that risk breaking due to future upstream changes.
- If a Dockerfile or Conda environment is missing, generate a minimal, functional draft baseline using pinning strategies optimized for long-term stability.

3. ARCHIVAL & REPRODUCIBILITY READINESS
- Check for hardcoded paths, local environment variables, or specific server configurations that prevent the code from running elsewhere.
- Verify if the repository includes essential metadata (a clear LICENSE, a README with a "How to Run" section, and explicit citation files like CITATION.cff).

4. ACTIONABLE MAINTENANCE CHECKLIST
- Provide a prioritized, checklist-style summary of the top 3 high-impact changes needed right now to guarantee this tool runs 5 years from today.
- Draft a 5-minute automation strategy (e.g., a basic GitHub Action) to regularly test that the installation doesn't break over time.

Be pragmatic, objective, and focus on minimal DevOps overhead over flawless engineering.