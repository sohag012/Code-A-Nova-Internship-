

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



https://drive.google.com/file/d/18GrzPA2n_yAqOUVSPRDEsk5hzJUTqCRq/view?usp=drivesdk


https://drive.google.com/drive/folders/1dMVrFWOHWZxHw1piOBxnQ6ICEgfQTSZ-




