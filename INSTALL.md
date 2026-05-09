# Install and Run Margulan Agent

> 💚 **FREE FOREVER**: this agent is fully free, no subscriptions, no paywalls. License CC BY-NC-SA 4.0.
>
> 🌐 **One install. Three languages. Zero choosing.**
> The agent auto-detects whether you are writing in **Russian**, **English**, or **Kazakh** and responds authentically in that language. You don't pick a language, just talk to it.
> Other languages (Spanish, Urdu, Turkish, Arabic, etc.) work too: the agent replies in your language using the English knowledge base as fallback. Roadmap: full native localization for those after MVP feedback.

---

## Path 1: Claude Code (recommended, 30 seconds)

### Linux / macOS

```bash
git clone https://github.com/datonko-gi/margulan-agent.git
cd margulan-agent
cp agent/margulan.md ~/.claude/agents/
mkdir -p ~/.claude/agent-memory/margulan
cp memory/*.md ~/.claude/agent-memory/margulan/
```

### Windows PowerShell

```powershell
git clone https://github.com/datonko-gi/margulan-agent.git
cd margulan-agent
Copy-Item agent\margulan.md $env:USERPROFILE\.claude\agents\ -Force
New-Item -ItemType Directory -Force -Path $env:USERPROFILE\.claude\agent-memory\margulan | Out-Null
Copy-Item memory\*.md $env:USERPROFILE\.claude\agent-memory\margulan\ -Force
```

That's it. Restart Claude Code, then:

```
/talk margulan
```

Write your first message in **any language**. The agent detects and stays in your language for the whole conversation.

---

## Path 2: Claude API directly

```python
import anthropic

client = anthropic.Anthropic()

# Load the unified agent persona (multilingual)
with open("agent/margulan.md", "r", encoding="utf-8") as f:
    persona = f.read()

# Detect language and load matching memory layer
def detect_lang(text: str) -> str:
    if any(c in text for c in "қңүұөәіһҚҢҮҰӨӘІҺ"):
        return "kk"
    if any("Ѐ" <= c <= "ӿ" for c in text):
        return "ru"
    return "en"

def load_memory(lang: str) -> str:
    suffix = "" if lang == "ru" else f"_{lang}"
    files = ["methodologies", "voice_signature", "signature_stories",
             "money_principles", "business_principles",
             "transcripts_canon_2024_2026"]
    out = ""
    for f in files:
        try:
            with open(f"memory/{f}{suffix}.md", "r", encoding="utf-8") as h:
                out += f"\n\n=== {f}{suffix} ===\n\n{h.read()}"
        except FileNotFoundError:
            pass
    return out

user_message = "Я устал. 3 месяца строю продукт, не выстреливает. Что делать?"

lang = detect_lang(user_message)
memory_context = load_memory(lang)
system_prompt = persona + "\n\n## MEMORY\n\n" + memory_context

response = client.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=2048,
    system=system_prompt,
    messages=[{"role": "user", "content": user_message}]
)
print(response.content[0].text)
```

Use **prompt caching** on the memory block to keep costs near-zero across turns.

---

## Test prompts (try in any language)

| Language | First message |
|----------|---------------|
| 🇷🇺 Russian | «Я устал. 3 месяца строю продукт, не выстреливает. Что делать?» |
| 🇬🇧 English | "I'm tired. 3 months building, no traction. What do I do?" |
| 🇰🇿 Kazakh | «Шаршадым. 3 ай өнім жасап жатырмын, нәтиже жоқ. Не істеуім керек?» |
| 🇪🇸 Spanish | "Estoy cansado, 3 meses construyendo, sin tracción. Qué hago?" |
| 🇵🇰 Urdu | "میں تھک گیا ہوں۔ 3 مہینے سے پروڈکٹ بنا رہا ہوں، کوئی ٹریکشن نہیں۔" |

The agent will reply in your language and stay in it for the whole conversation. Russian, English, and Kazakh use native memory layers (best quality). Other languages use the English layer translated on the fly (good MVP quality, native localization on roadmap).

If the agent answers in Margulan's voice (calm, parables, Japanese / Arabic terms, specific numbers and stories), the install succeeded.

---

## Troubleshooting

- **Agent answers in wrong language**: make sure your first message has enough text for detection (at least one full sentence). For Kazakh, use Kazakh-specific letters (қ, ң, ү, ұ, ө, ә, і).
- **Bland generic responses**: ensure all `memory/*.md` files copied, including the `_en.md` and `_kk.md` versions.
- **Agent uses em-dash**: this is forbidden in this persona. If you see one, file an Issue.
- **Need to force a specific language**: prefix your message with the language name, e.g. "In Kazakh: ..." or "По-русски: ..."

---

## What's in the repo (one-time orientation)

- `agent/margulan.md`: the unified multilingual agent persona. **Only file you need to register**.
- `memory/*.md`: knowledge base, three layers in one folder.
  - Default (no suffix) = Russian.
  - `_en.md` = English.
  - `_kk.md` = Kazakh.
  - The agent reads from the right layer based on detected language.
- `transcripts/`: evidence corpus, 200+ public talks 2017 to 2026.
- `examples/`: typical prompts to try.
- `LICENSE`, `DISCLAIMER.md`, `README.md`: legal and context.

You don't have to read any of this to start. Just install and ask Margulan a question.
