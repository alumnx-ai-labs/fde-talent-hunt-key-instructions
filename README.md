# Using your FDE Talent Hunt Gemini key

You received a key by email. Use it in your agent with the **Google Gemini SDK**.

> **The one thing people miss:** you must set the **base URL** shown below. Without it, your key will not work.

| Setting | Value |
|---|---|
| API key | the key from your email |
| Base URL | `https://fde-talent-hunt-geminikeys.onrender.com` |
| Model | `gemini-3.5-flash-lite` (start with this) |

## 1. Save your key

Create a file named `.env` in your project folder:

```
GEMINI_FDE_TALENT_HUNT_KEY=paste_your_key_here
```

Then create a file named `.gitignore` with this line, so your key is never uploaded:

```
.env
```

## 2. Python

Install:

```
pip install google-genai python-dotenv
```

Create `agent.py`:

```python
import os
from dotenv import load_dotenv
from google import genai
from google.genai import types

load_dotenv()

client = genai.Client(
    api_key=os.environ["GEMINI_FDE_TALENT_HUNT_KEY"],
    http_options={"base_url": "https://fde-talent-hunt-geminikeys.onrender.com"},
)


# A tool your agent can call. Replace it with your own.
def get_weather(city: str) -> str:
    """Get the current weather for a city."""
    return f"31 C and sunny in {city}"


chat = client.chats.create(
    model="gemini-3.5-flash-lite",
    config=types.GenerateContentConfig(
        system_instruction="You are a helpful assistant.",
        tools=[get_weather],
    ),
)

print(chat.send_message("What is the weather in Pune?").text)
```

Run:

```
python agent.py
```

If you see an answer about the weather, your key works. Now change the instruction, tools and questions to build your own agent.

## 3. JavaScript (Node.js)

Install:

```
npm install @google/genai dotenv
```

Create `agent.mjs`:

```javascript
import "dotenv/config";
import { GoogleGenAI } from "@google/genai";

const ai = new GoogleGenAI({
  apiKey: process.env.GEMINI_FDE_TALENT_HUNT_KEY,
  httpOptions: { baseUrl: "https://fde-talent-hunt-geminikeys.onrender.com" },
});

const response = await ai.models.generateContent({
  model: "gemini-3.5-flash-lite",
  contents: "Hello",
});
console.log(response.text);
```

Run:

```
node agent.mjs
```

## Using an agent framework?

Give it your key **and** the base URL above. Look for a setting called `base_url` or `baseUrl`. If the framework has no such setting, it will not work with this key. We have tested only the Google Gemini SDK shown above.

## Embeddings (for RAG)

Both embedding models work with your key. Use the same `client` as in `agent.py`.

**Option 1: `gemini-embedding-001`** (simplest, start here). Send a list, get one vector for each text:

```python
result = client.models.embed_content(
    model="gemini-embedding-001",
    contents=["First chunk of text", "Second chunk of text"],
)
vectors = [e.values for e in result.embeddings]
```

**Option 2: `gemini-embedding-2`** (newer). Send **one text per call**, because a list may come back as one combined vector:

```python
chunks = ["First chunk of text", "Second chunk of text"]
vectors = [
    client.models.embed_content(model="gemini-embedding-2", contents=chunk).embeddings[0].values
    for chunk in chunks
]
```

| | `gemini-embedding-001` | `gemini-embedding-2` |
|---|---|---|
| Longest chunk | about 2,000 tokens | about 8,000 tokens |
| Texts per call | up to 100 | 1 |

- **Pick one model and stay with it.** Vectors from different models cannot be compared, so changing model means embedding everything again.
- Every call counts towards your 30 requests a minute. With many chunks, `001` is much faster.
- Embeddings use the same monthly budget, and are very cheap.

## Models

| Model | Use it for |
|---|---|
| `gemini-3.5-flash-lite` | Everyday work. Start here. |
| `gemini-3.1-flash-lite` | The lowest cost |
| `gemini-3.6-flash` | Harder tasks. Uses your budget faster. |
| `gemini-4-hydrogen` | Harder tasks. Uses your budget faster. |

## Limits

- **Budget:** ₹50 a month. It resets on the 1st.
- **Speed:** 30 requests a minute. One agent task can use several requests.
- **Reply length:** up to 4,096 tokens, including thinking.
- **Request size:** up to 200 KB. Trim long chat histories.
- **Text, function calling and text embeddings only.** No images, files, audio, Google Search or code execution.

## Check how much you have left

Mac or Linux:

```
curl https://fde-talent-hunt-geminikeys.onrender.com/v1/usage -H "Authorization: Bearer YOUR_KEY"
```

Windows (PowerShell):

```
curl.exe https://fde-talent-hunt-geminikeys.onrender.com/v1/usage -H "Authorization: Bearer YOUR_KEY"
```

The amounts are in US dollars. Your full budget is 0.55.

## Errors

| Error | What it means | What to do |
|---|---|---|
| `API key not valid` | Your request went to Google, not to us | Set the base URL |
| `401` | Wrong key | Copy it again from your email; check `.env` |
| `400 Unknown model` | Model name is wrong | Use a name from the table above |
| `429 ... requests per minute` | Too many requests | Wait a minute |
| `429 Monthly budget used up` | Your ₹50 is used | Wait until the 1st |
| `502` | Google is busy or did not reply | Retry after a minute, or use `gemini-3.5-flash-lite` |

## Please note

- **Your requests and the replies are logged and visible to the organisers.** Do not send personal or confidential information.
- **Do not share your key** or upload it to GitHub.
