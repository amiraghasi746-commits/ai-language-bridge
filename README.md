# 🌐 AI Language Bridge

Automatically detect any language → translate to English → send to Claude AI → translate response back to user's language.

Built on top of `deep-translator`, `langdetect`, and the Anthropic Claude API.

---

## ✨ Features

- **Auto language detection** — no need to specify the source language
- **20+ languages supported** — Persian, Arabic, Chinese, Spanish, French, German, Japanese, Korean, Russian, Hindi, and more
- **Single-turn and multi-turn** conversation modes
- **Clean pipeline**: user language → English → AI → user language
- **Verbose mode** for debugging each translation step

---

## 📁 Project Structure

```
ai-language-bridge/
├── README.md
├── requirements.txt
├── .env.example
├── .gitignore
├── translator/
│   ├── __init__.py
│   └── bridge.py          # Core pipeline
├── examples/
│   ├── basic_usage.py
│   └── google_translate.ipynb
└── tests/
    └── test_bridge.py
```

---

## 🚀 Quick Start

### 1. Clone & install

```bash
git clone https://github.com/YOUR_USERNAME/ai-language-bridge.git
cd ai-language-bridge
pip install -r requirements.txt
```

### 2. Set your API key

```bash
cp .env.example .env
# Edit .env and add your Anthropic API key
export ANTHROPIC_API_KEY=sk-ant-...
```

### 3. Run

```python
from translator import AILanguageBridge

bridge = AILanguageBridge()
result = bridge.chat("سلام، هوش مصنوعی چیست؟")
print(result["response"])
# → پاسخ به فارسی
```

---

## 📖 Usage

### Single-turn

```python
from translator import AILanguageBridge

bridge = AILanguageBridge()

# Persian
result = bridge.chat("سلام، چطور پایتون یاد بگیرم؟", verbose=True)
print(result["response"])

# Spanish
result = bridge.chat("Hola, ¿qué es el machine learning?")
print(result["response"])
```

### Multi-turn conversation

```python
from translator import AILanguageBridgeConversation

conv = AILanguageBridgeConversation()

r1 = conv.send("سلام! می‌خوام پایتون یاد بگیرم.")
print(r1["response"])

r2 = conv.send("بعدش چی یاد بگیرم؟")
print(r2["response"])   # remembers context from r1
```

### Result dictionary keys

| Key | Description |
|---|---|
| `detected_lang` | ISO 639-1 language code (e.g. `"fa"`) |
| `lang_name` | Human-readable name (e.g. `"Persian (Farsi)"`) |
| `original_message` | User's original input |
| `english_message` | Input after translation to English |
| `english_response` | Raw AI response in English |
| `response` | Final response translated back to user's language |

---

## 🧪 Tests

```bash
pip install pytest
python -m pytest tests/ -v
```

---

## 🛠 Supported Languages

Persian · Arabic · Chinese (Simplified & Traditional) · French · German · Spanish · Portuguese · Russian · Japanese · Korean · Turkish · Hindi · Italian · Dutch · Polish · Swedish · English

---

## 📄 License

MIT
