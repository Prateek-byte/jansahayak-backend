# JanSahayak Civic Grievance Agent

We built this agent as part of **JanSahayak** to make it easier for **native Hindi and Awadhi speakers** to register civic complaints in their own words. Residents can describe a problem in a voice note, using the language they speak at home, without having to write a formal complaint.

## One complaint in two languages

Here’s how a resident might report a water shortage.

| Language | Example voice note |
| --- | --- |
| Hindi | हमारे गाँव में तीन दिन से पानी नहीं आ रहा है। |
| Awadhi | हमरे गाँव मा तीन दिन से पानी नाहीं आवत। |
| English meaning | Our village has had no water supply for three days. |

Both versions describe the same problem. A useful transcript needs to preserve the negation (**नहीं** or **नाहीं**) and the duration (**तीन दिन**). Dropping either detail changes what the local team understands about the complaint.

## How the agent works

The agent transcribes voice notes and combines them with any text, photos and location details the resident provides. It checks for missing or conflicting information, asks for clarification when needed and routes the complaint to the appropriate department. Transcription quality depends on the configured speech recognition model and the language variety spoken.

The backend uses **LangGraph** and **FastAPI** to coordinate privacy checks, priority handling for emergencies, Pydantic validation, human review and rule-based dispatch. It uses `pgvector` and `PostGIS` to find similar reports nearby.

## Setup & Configuration

1. Fill in the required values in `.env`:
   - `CITIZEN_HMAC_SECRET`: 32+ byte random hex key for HMAC-SHA256 citizen hashing.
   - `POSTGRES_PASSWORD` & `DATABASE_URL`: PostgreSQL + `pgvector` + `PostGIS` credentials (or set `DB_BACKEND=sqlite` for local embedded SQLite).
   - **Audio (`AUDIO_PROVIDER`)**: Defaults to `whisper_hf` (`WHISPER_MODEL=openai/whisper-small`) for current testing/usage. To switch to Bhashini later for regional expansion, set `AUDIO_PROVIDER=bhashini` along with `BHASHINI_USER_ID` + `BHASHINI_ULCA_API_KEY` (or `BHASHINI_INFERENCE_API_KEY` + `BHASHINI_ASR_SERVICE_ID`).
   - **LangSmith Traceability**: Set `LANGSMITH_API_KEY` in `.env` (`LANGSMITH_TRACING=true`, `LANGSMITH_PROJECT=jansahayak-civic-agent`) to capture full LangGraph + LLM/VLM/ASR/Embedding traces.
   - `OLLAMA_LLM_MODEL` / `OLLAMA_VLM_MODEL` (or `OPENAI_*` if using an OpenAI-compatible server/API).

2. Start PostgreSQL (`pgvector` + `PostGIS`) and Ollama:
   ```bash
   docker compose up -d
   docker exec -it jansahayak-ollama ollama pull qwen2.5:7b-instruct
   docker exec -it jansahayak-ollama ollama pull qwen2.5vl:7b
   ```

3. Run the FastAPI server:
   ```bash
   python run.py
   # or: python -m uvicorn jansahayak.api.app:get_app --factory --app-dir src --reload --port 8000
   ```

4. Run tests:
   ```bash
   python -m pytest -v
   ```
