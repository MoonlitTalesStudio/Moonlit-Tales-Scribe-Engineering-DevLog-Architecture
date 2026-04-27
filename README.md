# Moonlit Tales Scribe
> **The silent guardian of narrative consistency.**

Developed by **Moonlit Tales Studio**, Moonlit Tales Scribe is a professional, local-first writing environment tailored for authors of complex sagas and long-form novels. It goes beyond simple text editing, acting as a secure ecosystem that ensures data integrity, total privacy, and world-building coherence.

---

## Project Vision
Scribe was born to solve the "chaos of writing." Traditional editors often struggle with 100k+ word manuscripts or complex world-building data. 
- **Privacy-First:** All processing is strictly local; no data ever leaves the author's machine.
- **Narrative Consistency:** Designed to integrate a local AI (Llama) that serves as the "historical memory" of the story world.
- **Deep Focus:** A minimal, distraction-free interface engineered to protect the author's *flow*.

---

## Technical Architecture
The project follows a decoupled, stateless approach to maximize stability and performance on desktop environments:

- **Frontend:** Angular & Electron (Fluid, reactive desktop experience).
- **Backend:** Python & FastAPI (High-performance business logic and I/O management).
- **Filesystem as SSoT:** The local disk is the Single Source of Truth. No fragile database mappings—just structured, portable, and human-readable JSON files.
- **Zero-Trust Security:** Absolute path management via Base64 URL-safe encoding, ensuring secure and predictable resource identification.

---

## Development Log & Engineering Journey
This repository serves as a technical portfolio, documenting the software engineering process—from the initial prototype to the total architectural refactoring (**v0.5.2**).

### [Read the full Development Log (English)](./README_EN.md)
*Deep dive into the refactoring process, DOCX import strategies, and code quality analysis.*

### [Leggi il Diario di Sviluppo (Italiano)](./README_ITA.md)
*Dettagli sul percorso tecnico, gestione dei bug e analisi delle scelte progettuali.*

---

## Current Status & Quality
- **Version:** 0.5.2 (Feature-complete MVP).
- **Code Quality:** **9.10/10** Pylint Score.
- **Testing:** Unit and integration tests for core managers and API layers.
- **Next Steps:** Integration of the local LLM module and UX/UI refinement.

---
© 2026 **Moonlit Tales Studio**
