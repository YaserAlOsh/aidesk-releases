# aidesk-releases

![AI Desk 0.2](assets/screenshots/app-0.2.png)

*A unified workspace for AI conversations*

AIDesk is a desktop application that lets you access ChatGPT and other AI (LLM) chatbots in one place.

It is basically a dedicated AI browser, enhanced with built-in tools for managing, exporting, and combining AI conversations.

Instead of opening multiple tabs, accounts, and copied prompts, it gives you one interface for many AI providers.

Note: Under development. Some features may not work, especially across different AI providers. Not everything is tested.

**New: 0.2.0 Beta**, with a new design. You can find it in [Releases](https://github.com/YaserAlOsh/aidesk-releases/releases).

**Website:** [yaseralosh.github.io/aidesk-releases](https://yaseralosh.github.io/aidesk-releases/)

---

## Features

* **Multiple AI chatbots in one app**
  * Access different AI platforms from a single interface
* **Maintain chat sessions**
  * Create and manage **multiple chat sessions per AI**
  * Switch contexts instantly without losing history
  * Use private sessions for multiple accounts.
* **Import Projects Context**
  * Keep references to your development or research projects
  * Automatic refresh and import into chat context
  * ~~Supports text files for now.~~ PDFs, Word files, images and more now.
* **Chat exporting**
  * Export conversations for documentation, sharing, or archival
  * Markdown and PDF. Long conversations export much faster now.
* **Broadcast prompts**
  * Send the same prompt to multiple AIs at once
  * Compare responses side-by-side
* **Artifacts extraction**
  * Automatically extract code blocks, markdown, latex, and html outputs.
  * Compiles latex into pdf.
  * A side panel collects code, documents, web pages, files and links beside the chat, and previews them.
* **Citation List**
  * Extracts citations from chat
  * ~~(Under development. need to support saving and export or tool integration)~~ You can save them, export them, and add them to projects now.
* **Vault system** (now called the Library)
  * Store all your chat histories here, or import files (pdf or text files)
  * Supports local RAG.
  * Allows selection of items/collections for the RAG operation.
  * ~~Under development: Add support for artifacts.~~ Artifacts are saved with your chats now. Still to do: optimize the vectorization.
  * Search by words or by meaning.
* **Workflow**
  * Define a workflow with nodes of prompt input and output.
  * Link execution from one AI to another.
  * Visual editor now. AIs can work in turn or in parallel.
  * Example: Prompt multiple AIs, take all outputs, and supply them to another AI to summarize or critique, and do it as many times as needed.
  * Note: Experimental and may not work for all providers
* **AI-focused browser environment**
  * ~~Only loads supported AI platforms~~ There is a simple built-in browser for other pages now.
  * No distractions, no tracking clutter
* **Projects and Sources**
  * Keep chats, notes, files and code together, and attach them to your next question.
* **Toolbox and Workshop**
  * Many tools commonly useful when working with AI.
* **AI Desk Exchange**
  * Start from ready prompts.
* **More!**
  * Several windows, quick workflows, shared conversation files, and AI search with your own API key.
  * Dark and light modes, Terminal Integration, Image processing, Audio Import, and more.

---

## Why I built it

1. Separate my browsing from ChatGPT or other AI usage
2. Add all the above features to make AI more useful and easier.

As a researcher and developer, this tool helps me test different AIs for my research and for my regular use.

If you regularly work with multiple AI systems, try this tool and let me know your feedback. I am actively working on it.

#### Potential Use:

These are my ideas, you could probably come up with more interesting ways. There are some limitations discussed below.

- Developers
  - Extract and run code artifacts for quick tasks, prototyping, visualizations, etc.
  - Import your project context directly into multiple AIs.
  - Link your terminal to the chat window. (It is safe, only terminal context and history are shared, but running commands from the AI requires some attention)
- Researchers
  - Maintain contexts from your papers/research work.
  - Easily produce artifacts like latex, html, or python code and run it
  - If you research AI, maybe use the tool in your initial experiments.
- Students
  - Cross-reference AI results with each other.
  - Use artifacts and ask AI to produce visualizations or printable pdfs (with latex).
  - See which AI explains best for you.
- General users:
  - Store useful AI results (~~only text supported for now~~ files and images too)
  - Easily switch from one AI to another if your limits are reached (if you are not a paid subscriber etc.) and export/import chat contexts.

#### Note: To make use of any included context (attachment, project context, images, RAG results) you must use the app prompt toolbar and fill button (top) not the AI's default prompt field.
---

## Platform

* Desktop application (Electron)
* Windows support (macOS/Linux ~~planned~~ available in the beta, less tested)

## Status

This project is under active development.

Features, supported platforms, and AI integrations are evolving.
Please report bugs here and I will try to fix them as soon as possible!

---

## Limitations

* The app uses electron, so it may eat up your ram. Preferably, close your ChatGPT (and others) active tabs in your regular browser. You only need to login in this browser once.
* Image processing is still limited. You can broadcast images to multiple AIs, but not all AI chatbots accept it gracefully, and it is slow.
* Persistent attachments support pdf, pptx, docs, and other text files ~~but not images~~. (Projects keep images now)
* ~~No audio or video inputs yet~~. (supported now)
* The automatic workflow (Nodes) is untested on long running tasks (many nodes).
* ~~Claude artifacts are not supported. Mostly because it has its own artifacts panel. Will be fixed in upcoming update, hopefully~~. Claude Artifacts are extracted when exporting or saving to Library.
* ~~Broadcasting (injecting) long text from the prompt is slow~~. Is almost instant now.
* Importing PDFs into the Library can be slow if embedding is enabled.