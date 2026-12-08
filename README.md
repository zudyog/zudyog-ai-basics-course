# AI Basics and Prompt Writing for Beginners

Practice files for a free zUdyog video course for people who do not code. No coding and no maths. The demos use [Ollama](https://ollama.com), which runs an AI model on your own computer. The same prompting ideas can be tried in other chatbots.

After the course, you can ask a chatbot for useful work, check the answer, and know when not to trust it.

## Setup

The course uses the chat window of the Ollama app. It was recorded on macOS (Ollama 0.40.21). Windows and Linux were not tried; their rows come from the official docs. App screens can change with updates.

1. Install Ollama.

| System | How | Official page |
| --- | --- | --- |
| macOS 14 (Sonoma) or newer | Download from [ollama.com/download](https://ollama.com/download), drag Ollama into Applications, open it | [docs](https://docs.ollama.com/macos) |
| Windows 10 22H2 or newer | Download from [ollama.com/download](https://ollama.com/download) and run the installer | [docs](https://docs.ollama.com/windows) |
| Linux | `curl -fsSL https://ollama.com/install.sh \| sh`, then type `ollama run qwen3` in a terminal | [docs](https://docs.ollama.com/linux) |

2. If the app asks you to create an account, you can choose to use Ollama locally. The demos need no account.
3. Open a **New Chat** (File menu).
4. Click the model name under the message box and choose **qwen3**. The first time, it downloads (about 5.2 GB).
   - Check the name. A model ending in `:cloud` does not run on your computer. On the Mac used for this course, a cloud model was selected at first.
5. Keep web search (the globe button) off, as in the demos.
6. Type your message and press Enter. For a new line inside a message, press Shift + Enter.

Before an answer, the app shows **Thinking**. This can take from seconds to several minutes: on the Mac used here, one large multiplication took about 8 minutes. How fast it is depends on your computer. The minimum memory needed was not checked.

## Files
| File | What it is |
| --- | --- |
| [demo-prompts.md](demo-prompts.md) | The practice prompts for the course, ready to copy |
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
