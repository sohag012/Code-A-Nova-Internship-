

Source code 


import os
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent
DATA_DIR = BASE_DIR / "data"
KB_DIR = DATA_DIR / "knowledge_base"
DB_PATH = DATA_DIR / "smartassist.db"
CHROMA_DIR = DATA_DIR / "chroma"

LLM_PROVIDER = os.getenv("LLM_PROVIDER", "gemini").lower()
GEMINI_API_KEY = os.getenv("GEMINI_API_KEY", "")
OPENAI_API_KEY = os.getenv("OPENAI_API_KEY", "")

GEMINI_MODEL = os.getenv(
    "GEMINI_MODEL", "gemini-1.5-flash"
)
OPENAI_MODEL = os.getenv(
    "OPENAI_MODEL", "gpt-4o-mini"
)

TOP_K = int(os.getenv("TOP_K", "4"))
ESCALATION_THRESHOLD = float(
    os.getenv("ESCALATION_THRESHOLD", "0.25")
)
MEMORY_WINDOW = int(os.getenv("MEMORY_WINDOW", "8"))


implementation 


from fastapi import FastAPI, HTTPException
from fastapi.staticfiles import StaticFiles
from fastapi.responses import FileResponse
from pydantic import BaseModel, Field
from pathlib import Path
from uuid import uuid4

from app.database import (
    init_db, save_message, get_history,
    save_feedback, create_escalation,
    list_escalations
)

from app.nlp import classify_intent, frustration_detected
from app.rag import retrieve, index_knowledge_base
from app.llm import generate_response
from app.config import MEMORY_WINDOW

app = FastAPI(title="SmartAssist")

ROOT = Path(__file__).resolve().parent.parent


class ChatRequest(BaseModel):
    message: str = Field(min_length=1, max_length=4000)
    session_id: str | None = None


class FeedbackRequest(BaseModel):
    session_id: str
    message_id: int | None = None
    rating: str
    comment: str = ""


@app.on_event("startup")
def startup():
    init_db()


@app.get("/")
def home():
    return FileResponse(ROOT / "frontend" / "index.html")


@app.post("/chat")
def chat(payload: ChatRequest):

    session_id = payload.session_id or str(uuid4())
    message = payload.message.strip()

    if not message:
        raise HTTPException(400, "Empty message")

    intent = classify_intent(message)

    history = get_history(session_id, MEMORY_WINDOW)

    save_message(session_id, "user", message)

    if intent["intent"] == "greeting":
        answer = "Hello! I'm SmartAssist. How can I help you?"
        source = "greeting"
        hits = []

    else:
        hits = retrieve(message)

        context = "\n\n".join(
            item["text"] for item in hits
        )

        answer, source = generate_response(
            message, context, history
        )

    low_confidence = (
        not hits or
        max((h["score"] for h in hits), default=0) < 0.25
    )

    should_escalate = (
        intent["intent"] == "escalation"
        or frustration_detected(message)
        or low_confidence
    )

    escalation_id = None

    if should_escalate:
        reason = "Human support requested" if intent["intent"] == "escalation" else (
            "Customer frustration detected" if frustration_detected(message)
            else "Low knowledge-match confidence"
        )

        escalation_id = create_escalation(
            session_id, message, reason
        )

        answer += "\n\nYour issue has been flagged for human support."

    message_id = save_message(
        session_id, "assistant", answer
    )

    return {
        "session_id": session_id,
        "message_id": message_id,
        "answer": answer,
        "intent": intent,
        "sources": [
            {"title": h["title"], "score": round(h["score"], 3)}
            for h in hits
        ],
        "escalated": bool(escalation_id),
        "generation": source
    }


@app.post("/feedback")
def feedback(payload: FeedbackRequest):

    if payload.rating not in ["helpful", "not_helpful"]:
        raise HTTPException(400, "Invalid rating")

    save_feedback(
        payload.session_id,
        payload.message_id,
        payload.rating,
        payload.comment
    )

    return {"status": "Feedback saved"}


@app.post("/admin/knowledge/reindex")
def reindex():
    return {
        "indexed_articles": index_knowledge_base()
    }


@app.get("/admin/escalations")
def escalations():
    return {"escalations": list_escalations()}


app.mount(
    "/static",
    StaticFiles(directory=ROOT / "frontend"),
    name="static"
)


AI response generation 


from app.config import (
    LLM_PROVIDER,
    GEMINI_API_KEY,
    OPENAI_API_KEY
)

SYSTEM_PROMPT = """
You are SmartAssist, an AI customer support assistant.

Answer customer questions using the supplied
knowledge base.

Be polite, accurate and helpful.

Never invent company policies or account information.

If information is unavailable, recommend human support.
"""


def generate_response(question, context, history):

    if LLM_PROVIDER == "gemini" and GEMINI_API_KEY:

        try:
            import google.generativeai as genai

            genai.configure(api_key=GEMINI_API_KEY)

            model = genai.GenerativeModel(
                "gemini-2.0-flash",
                system_instruction=SYSTEM_PROMPT
            )

            prompt = f"""
            Conversation: {history}

            Knowledge Base:
            {context}

            Customer Question:
            {question}
            """

            result = model.generate_content(prompt)

            return result.text, "gemini"

        except Exception:
            pass

    if LLM_PROVIDER == "openai" and OPENAI_API_KEY:

        try:
            from openai import OpenAI

            client = OpenAI(api_key=OPENAI_API_KEY)

            result = client.chat.completions.create(
                model="gpt-4o-mini",
                messages=[
                    {"role": "system", "content": SYSTEM_PROMPT},
                    {
                        "role": "user",
                        "content": f"Context: {context}\nQuestion: {question}"
                    }
                ]
            )

            return result.choices[0].message.content, "openai"

        except Exception:
            pass

    if context:
        return context[:1500], "knowledge_base"

    return "I could not find a reliable answer. Please contact human support.", "fallback"






https://drive.google.com/file/d/18GrzPA2n_yAqOUVSPRDEsk5hzJUTqCRq/view?usp=drivesdk


https://drive.google.com/drive/folders/1dMVrFWOHWZxHw1piOBxnQ6ICEgfQTSZ-




