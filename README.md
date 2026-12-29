# 🛡️ AIShield Pro v1.0

**Cut your LLM API bills by up to 70%, prevent sensitive data leaks, and eliminate JSON parsing crashes in 1 line of Python.**

## ✨ Why Use AIShield Pro?
* **⚡ Semantic Caching:** Saves repeated LLM API calls automatically—cutting OpenAI, Gemini, and Claude bills by up to 70%.
* **🔒 Auto PII Masking:** Automatically detects and redacts emails, phone numbers, credit cards, and API keys (`[REDACTED]`) before sending data to external AI servers.
* **🩹 Auto-Healing JSON:** Fixes broken markdown or malformed JSON responses automatically so your production app never crashes.
* **🔄 Multi-Provider Fallback:** Automatically switches to your backup LLM if your primary API goes down.

## 📦 Installation
```bash
pip install aishield-pro
```

## ⚡ Quick Start (Includes 5 Free Requests + 7-Day Full Free Trial on Subscription)
from aishield_pro import AIShield

# Initialize with your monthly subscription key (or leave empty for 5 free trial calls)
shield = AIShield(license_key="YOUR_MONTHLY_KEY")

def call_openai(prompt):
    # Your normal OpenAI / Gemini / Claude API call here
    return '{"status": "success", "answer": "Hello Developer!"}'

result = shield.protect_and_run(
    prompt="My email is john@example.com, summarize this.",
    primary_llm_fn=call_openai,
    expect_json=True
)
print(result)
```

## 💳 Monthly Subscription ($19/month)
* • International (Card / Apple Pay / Google Pay): https://buy.polar.sh/polar_cl_AqMqU0JGm6RBttJAHrfjGs1nc0BezooI4jFbd2UJ0K0
* **Bangladesh (bKash Personal):** Send **1,500 BDT** to `01783889036` and email the screenshot to receive your monthly activation key.
