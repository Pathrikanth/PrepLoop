# PrepLoop

PrepLoop is a proposed written interview practice app for students. It helps a student revise one answer at a time by checking three things.

| Part | Question |
| --- | --- |
| Problem | What was going wrong? |
| Action | What did you personally do? |
| Result | What changed, and how did you check? |

## Planned feedback flow

1. Pick a question and write an answer.
2. FastAPI sends the question and practice answer to the Google Gemini API. Gemini identifies evidence for each part and asks one focused follow-up if details are missing.
3. The backend checks each quoted phrase against the answer. Unsupported quotes are discarded. The app never invents results.
4. Revise the answer and compare both attempts. If the API is unavailable, keep the answer editable and offer a retry.

## Example acceptance test

**Question:** Tell me about a time you improved a web page.

**First attempt:** Our page loaded slowly. I resized the images.

**Expected feedback:** The problem and action are present. Ask how the student measured the result.

**Second attempt:** Our page loaded slowly. I resized the images. On the same device, load time fell from four seconds to two.

**Expected feedback:** Identify all three parts. Quote “load time fell from four seconds to two” as the result. Do not ask for a result again.

## Project status

Week 1 planning and documentation only. The application and API integration are not yet implemented. All examples are fictional.

- [Frontend plan](frontend/README.md) — React, TypeScript and Tailwind CSS
- [Backend plan](backend/README.md) — FastAPI, PostgreSQL and Google Gemini API

Use fictional practice data. Keep GEMINI_API_KEY on the server and out of version control.
