# AI Basics and Prompt Writing for Beginners

Practice files for a free zUdyog video course for people who do not code. No coding and no maths. The demos use [Ollama](https://ollama.com), which runs an AI model on your own computer. The same prompting ideas can be tried in other chatbots.

After the course, you can ask a chatbot for useful work, check the answer, and know when not to trust it.

## Setup

1. Install Ollama. Only the macOS setup was used to test this course; Windows and Linux steps are from the official docs and were not tried here.

| System | How | Official page |
| --- | --- | --- |
| macOS 14 (Sonoma) or newer | Download from [ollama.com/download](https://ollama.com/download), drag Ollama into Applications, open it | [docs](https://docs.ollama.com/macos) |
| Windows 10 22H2 or newer | Download from [ollama.com/download](https://ollama.com/download) and run the installer | [docs](https://docs.ollama.com/windows) |
| Linux | `curl -fsSL https://ollama.com/install.sh \| sh` | [docs](https://docs.ollama.com/linux) |

2. Open a terminal (macOS: Terminal; Windows: PowerShell) and type:

```
ollama run qwen3 --think=false
```

The first run downloads the model (about 5.2 GB). Choose the local model, not a cloud model. `--think=false` hides the long thinking step; the demos were tested this way.

3. Type your message and press Enter.

| Type | What it does |
| --- | --- |
| `/clear` | Start a fresh chat (the model forgets the earlier messages) |
| `"""` | Start and end a message that has several lines |
| `/bye` | Exit |

How fast it answers depends on your computer. The minimum memory needed was not checked.

## Files
| File | What it is |
| --- | --- |
| [demo-prompts.md](demo-prompts.md) | Every prompt shown in the course, ready to copy |
| [exercises/](exercises/) | One task per lesson |
| [prompt-recipe.md](prompt-recipe.md) | Who, Task, Context, Format |
| [checklist.md](checklist.md) | Check before you trust |
| [safety-rules.md](safety-rules.md) | Template for your own safety rules |
| [prompt-kit.md](prompt-kit.md) | Final project template |

## Lessons
1. [What AI chatbots are](exercises/lesson-1.md)
2. [What AI is good at and bad at](exercises/lesson-2.md)
3. [Write a clear prompt](exercises/lesson-3.md)
4. [Give examples and set the format](exercises/lesson-4.md)
5. [Improve the answer step by step](exercises/lesson-5.md)
6. [Check before you trust](exercises/lesson-6.md)
7. [Use AI safely at work and school](exercises/lesson-7.md)
8. [Your AI routine and next steps](exercises/lesson-8.md)

## Please note
- AI answers change. Your answers will not match the video word for word.
- Do not type real private data into a practice prompt. Use made-up names and details.
- This setup gives the model no web search. It cannot open the links it writes.
- Features and privacy terms change. Read the official pages of the tool you use.
