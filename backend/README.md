# Feedback service plan

FastAPI will send only the practice question and answer to the Google Gemini API using a server-side GEMINI_API_KEY. Request a status and supporting quote for each of problem, action and result, plus one follow-up when needed. Verify quotes against the original answer. Reject malformed responses and allow retries without losing the draft. Store attempts in PostgreSQL for comparison.
