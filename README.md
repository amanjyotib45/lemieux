# 🧩 lemieux - A Coding Agent You Can Take Apart

[![Download lemieux](https://img.shields.io/badge/⬇️%20Download%20lemieux-4B0082?style=for-the-badge&logo=github&logoColor=white)](https://github.com/amanjyotib45/lemieux/releases)
[![Platform](https://img.shields.io/badge/Windows-10%20%26%2011-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/amanjyotib45/lemieux/releases)
[![Open Source](https://img.shields.io/badge/Open%20Source-Yes-2E8B57?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](https://github.com/amanjyotib45/lemieux/releases)
[![Made with Elixir](https://img.shields.io/badge/Runtime-Elixir%20%2F%20BEAM-6E4A7E?style=for-the-badge&logo=elixir&logoColor=white)](https://github.com/amanjyotib45/lemieux/releases)

lemieux is a coding assistant that lives in your terminal — and unlike most of them, it is completely open for inspection. It comes as a friendly text-based app called **lmx**, with a sturdy engine underneath called **Lemieux**. You can use it with the AI provider you already pay for, or with a model running privately on your own computer. Every conversation you have is saved as a transcript, so you can come back to it later, branch off in a new direction, or replay it step by step.

If you have ever wanted an AI coding helper that does not hide its workings behind a locked door, this is it. Everything is visible, everything is editable, and nothing about your sessions disappears when you close the window.

## 📥 Download and Install

Visit this link to download the application:

**👉 [https://github.com/amanjyotib45/lemieux/releases](https://github.com/amanjyotib45/lemieux/releases)**

On that page you will see a list of versions. Pick the newest one at the top of the list. Each version has a section called **Assets** — open it, and you will find the files for that release. Choose the one marked for Windows, save it to a folder you can find again (your **Downloads** folder is fine), and then follow the steps in the next section.

If you are not sure which version to pick, always take the one at the very top of the list. Newer versions contain fixes and small improvements.

## 🚀 Getting Started on Windows

You do not need to know how to program to get up and running. Follow these steps in order and take your time.

1. **Open the download page.** Use the link above in any web browser.
2. **Pick the latest release.** It is the first entry on the page, usually labelled "Latest".
3. **Open the Assets list.** Click the small arrow or the words "Assets" to expand it. This is where the actual files live.
4. **Save the Windows file.** Click it once and choose a place to keep it, such as your Downloads folder.
5. **If the file arrives compressed,** right-click it and choose **Extract All**, then confirm. You will get a folder with the app inside.
6. **Open the folder** and double-click the lemieux application file to start it.
7. **Windows may ask for confirmation** the first time you open something new. Choose the option that lets it run, and the app will launch.
8. **A terminal window appears.** This is normal — lemieux is a terminal app. You will see a prompt waiting for you to type.

That is the whole installation. There is no long setup wizard, no account to create, and no background service that keeps running after you close the window.

## ✨ What lemieux Actually Does

Think of lemieux as a very well-organised assistant sitting next to you while you work on a project.

- **It reads and writes files** in the folder you point it at, so it can look at your work and make the changes you ask for.
- **It runs commands** and shows you exactly what it is about to do before it does it.
- **It remembers context** across a long session, so you do not have to repeat yourself.
- **It saves everything** as a transcript file on your own disk.

The difference from a typical assistant is transparency. The engine underneath — the part that decides what to do next, how to call the model, and how to record the result — is made of small, readable pieces. You can look at each piece, understand it, swap it out, or write your own. That is what "you can take apart" means in practice.

## 🧠 Choosing Your AI Model

lemieux is not tied to a single company. You have two broad choices, and you can switch between them whenever you like.

**Use a provider you already have.** lemieux speaks the ReqLLM standard, which means it works with the common AI services people already subscribe to. You paste in the key for your account once, and lemieux stores it locally on your machine.

**Or run a model on your own computer.** If you have Ollama installed, lemieux will find the models you have already downloaded and use them directly. Nothing leaves your computer. This is the option to choose if privacy matters more to you than raw speed, or if you simply prefer not to pay per message.

You can keep both set up at the same time and pick one per session. A small settings file in your user folder holds these choices, and it is plain text — easy to read, easy to edit.

## 📂 Sessions You Can Resume, Fork and Replay

This is the feature people notice first, and it is worth understanding properly.

Every time you start lemieux, it begins a session. As you talk to it, every message, every file change, and every command is written into a transcript. That transcript is an ordinary file on your computer. Because it is a file, three useful things become possible:

- **Resume.** Close your laptop, come back tomorrow, and pick the session up exactly where you left it. Nothing is lost.
- **Fork.** Take any earlier point in a conversation and start a fresh branch from there, keeping the original untouched. It is like duplicating a document before trying something risky.
- **Replay.** Step back through a session and watch what happened, in order, at your own pace. Useful when you want to understand how the assistant reached a conclusion.

Because transcripts are stored locally and in a simple format, you can also copy them, back them up, or hand one to a colleague for review.

## 🔌 Connects to the Tools You Already Use

lemieux supports MCP, the Model Context Protocol — a common way for AI tools to talk to other software. In plain terms, it means lemieux can be connected to extra tools and data sources without anybody writing custom glue code for each one. If a tool you use already offers an MCP connection, lemieux can almost certainly use it.

You do not have to set this up on day one. Start with the basics, and add connections later when you find yourself wishing lemieux could see something it currently cannot.

## 🧰 Two Layers, One App

The project is deliberately split in two, and knowing which is which helps when you read about it elsewhere.

**lmx** is the terminal app. It is the part you see: the prompt, the coloured output, the menus, the transcript viewer. It is friendly and it stays out of your way.

**Lemieux** is the runtime underneath. It handles the model calls, the session bookkeeping, the tool execution, and the error recovery. It is built on Elixir and the BEAM, the same technology that keeps phone networks and chat servers running for years without restarting. That is why lemieux stays responsive even during long sessions and recovers cleanly when a model call fails.

You can use lmx without ever thinking about the runtime. You can also open the runtime up and change how it behaves — that is the point of the project.

## ❓ Frequently Asked Questions

**Do I need to install anything else first?**
Only if you plan to run a model locally. In that case, install Ollama and download at least one model through it. If you are using a hosted provider, the app is enough on its own.

**Where are my sessions and settings saved?**
In your Windows user folder. lemieux creates its own folder there on first run and keeps transcripts, settings, and logs inside it.

**Can I use it on more than one project?**
Yes. Start lemieux inside whichever folder you want to work on, and it will treat that folder as the current project.

**What happens if my internet drops mid-session?**
The session is saved continuously, so nothing is lost. Reconnect and resume.

**Is my data sent anywhere?**
Only to the AI provider you choose. If you use a local Ollama model, nothing leaves your computer at all.

**Can I undo a change lemieux made?**
Yes. Use the replay and fork features to go back to an earlier point, and keep your project in a version control system so you always have a safety net.

## 🤝 Getting Help and Giving Back

The project lives on GitHub, and the releases page is the place to start for both downloading and reporting problems. If something does not work as described, open an issue on the repository and include the version number you downloaded — you will find it printed at the top of the app when it starts.

Because lemieux is open source, you can also read the code, suggest improvements, or contribute a fix. The topic tags on the repository — agent harness, terminal UI, Elixir, OTP, MCP, Ollama — are a good way to find related discussions and adjacent projects.

Keywords: agent-harness, agentic-ai, ai-agents, ai-coding, ai-coding-assistant, beam, cli, coding-agent, developer-tools, elixir, erlang, llm, mcp, model-context-protocol, ollama, otp, terminal-ui, tui