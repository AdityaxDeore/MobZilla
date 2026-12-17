# Contributing to MobZilla

Thank you for your interest in contributing to **MobZilla**! Whether this is your first open-source contribution or you are participating in **Winter of Code Social (WOCS) 2026**, we are excited to have you here.

---

## 1. Code of Conduct

Please maintain a welcoming, respectful, and inclusive environment. Harassment or discriminatory behavior in any form will not be tolerated. Keep all project discussions visible and constructive in GitHub Issues/PRs or the MobZilla Discord forum.

---

## 2. Winter of Code Social (WOCS) 2026 Guidelines

If you are contributing as part of **WOCS 2026**:
- **Register:** Make sure you are registered at [woc.codesocial.tech](https://woc.codesocial.tech) so your contributions count toward the [leaderboard](https://woc.codesocial.tech/leaderboard).
- **Join Discord:** Join the [Code Social Discord](https://discord.gg/MSTNyRSPYW) and use the **MobZilla project forum** inside `#find-a-project` for questions, updates, and discussions.
- **Labels & Points:** Eligible PRs are tagged by Project Admins/Mentors with `wocs` and a difficulty label before merging:
  - `level 1` — 2 points (smaller / beginner-friendly contributions)
  - `level 2` — 5 points (moderate contributions)
  - `level 3` — 11 points (complex / substantial contributions)
  - *Note: Difficulty levels are decided at the discretion of Project Admins/Mentors and are final once a PR is merged.*

---

## 3. AI Usage Policy

**AI-assisted contributions are allowed with restrictions:**
- You may use AI tools to assist with brainstorming, debugging, or boilerplate.
- You **must** understand every line of code you submit, test it locally, and be able to explain your implementation during review.
- Blindly copy-pasting unverified, low-effort, or hallucinated AI-generated code is **not allowed** and may result in PR rejection or reporting to Team Code Social.

---

## 4. Getting Started (Local Setup)

### Prerequisites
- Node.js 20+ and npm
- Docker & Docker Compose
- FFmpeg (installed locally or via Docker)
- Git
- API Keys: **Google Gemini API key** and **TMDB API key**

### Setup Steps
1. **Fork** this repository on GitHub and **clone** your fork:
   ```bash
   git clone https://github.com/<your-username>/MobZilla.git
   cd MobZilla
   ```
2. **Start PostgreSQL and Redis** via Docker:
   ```bash
   docker compose up -d
   ```
3. **Configure environment variables** in `Backend/.env`:
   ```bash
   cd Backend
   cp .env.example .env
   ```
   Update `Backend/.env` with your `JWT_SECRET`, `GEMINI_API_KEY`, and `TMDB_API_KEY` (keep the database and Redis settings from `.env.example`).
4. **Create `Frontend/.env`** (from the repo root):
   ```env
   VITE_API=http://localhost:4000/api/v1
   ```
5. **Install all dependencies** (from the repo root):
   ```bash
   npm run install:all
   ```
6. **Apply database schema** (from the repo root):
   ```bash
   npm run db:push
   ```
7. **Start development servers** (in separate terminals from the repo root):
   ```bash
   npm run dev:backend
   npm run dev:frontend
   ```

---

## 5. How to Request or Claim Issues

1. Browse the [GitHub Issues](https://github.com/Byte-Hunter1/MobZilla/issues) tab for open, unassigned issues.
2. Comment on the issue stating you would like to work on it (feel free to briefly share your approach).
3. Wait for a Project Admin or Mentor to assign the issue to you before starting work so multiple people don't duplicate effort.
4. If you get stuck, ask in the issue thread or the MobZilla Discord forum. If you can no longer work on an assigned issue, please let us know so it can be reassigned.

---

## 6. Code Style & Project Conventions

- Follow the existing TypeScript/JavaScript, React, and Express patterns in `Frontend/` and `Backend/`.
- Keep changes focused on the issue—avoid unrelated formatting or refactoring.
- Never commit `.env` files, API keys, or secrets.
- Write clear, concise comments for non-obvious logic.

---

## 7. Steps for Creating Pull Requests

1. **Create a branch** from `main` using a descriptive name:
   - `feature/short-description`
   - `fix/bug-description`
   - `docs/improvement-description`
2. **Make your changes** and verify them locally:
   ```bash
   npm run check
   npm run build
   ```
3. **Commit** your changes using semantic commit messages (`feat:`, `fix:`, `docs:`, `refactor:`, `perf:`, `chore:`).
4. **Push** to your fork and **open a Pull Request** against the `main` branch of `Byte-Hunter1/MobZilla`.
5. In the PR description, explain what you changed, how you tested it, and link the issue (e.g., `Closes #12`).

---

## 8. Reporting Issues

Please use our GitHub issue templates when opening new issues:
- For bugs, use the **Bug Report** template.
- For enhancements, use the **Feature Request** template.
