
```ChatGPT
Hey Chat, what is Ollama and why might people want to use it instead of you?
```
> Ollama is an open-source framework and application for running large language models (LLMs) locally on your own computer or server, rather than relying on a cloud service like ChatGPT. It’s designed to make it easy to download, manage, and interact with AI models directly on your hardware — kind of like “Docker for LLMs.”  ￼
> 
> ## 🧠 What Ollama Is
> * Local LLM runtime — It lets you download and run a variety of open-source language models (like Llama, Gemma, DeepSeek, etc.) on your own machine without sending data to a remote server.  ￼
> * Tool ecosystem — It includes a command-line interface, a local HTTP API, and recently even a graphical app so you can interact with models more easily.  ￼
> * Open source — The core software is MIT-licensed and community-driven.  ￼
> 
> ## 🤖 Why People Choose Ollama Instead of ChatGPT
> 
> Here are the main reasons some folks prefer Ollama:
> 
> 1. 🔒 Privacy & Data Control
> Because everything runs locally, your data never leaves your machine. This is a big deal if you’re handling sensitive or proprietary information and don’t want it processed on external servers.  ￼
> 
> 2. 🚫 No Ongoing Subscription or API Costs
> Once you install everything, you don’t pay per API call or subscription fees like you might with cloud models. The only real cost is the hardware you run it on.  ￼
> 
> 3. ⚡ Offline Use & Low Latency
> Because the model runs on your own computer, you can work without an internet connection and avoid network delays. This can be useful for travel, remote work, or secure environments.  ￼
> 
> 4. 🧰 Customizability
> You can pull different models, tweak settings, integrate Ollama into your own applications, or build custom tools around its API.  ￼
> 
> ---
> 
> ⚠️ Trade-Offs Compared to ChatGPT
> 
> While Ollama is powerful in the right contexts, it has some limitations compared to cloud-based systems like me:
> * Hardware demands: Running larger or more capable models on your own machine can require a powerful GPU and lots of RAM.
> * Generally smaller models: Local models are often smaller (e.g., 3–10B parameters), so they may be less capable on complex reasoning or domain-knowledge tasks than the largest cloud models.  ￼
> * No built-in web search or up-to-date data: Cloud services like ChatGPT can pull in recent info and web results, while local models usually only know what they were trained on.
> * Setup & maintenance: Installing and managing models can be more technical work than simply opening a web app.
> 
> ---
> 
> 🧠 So Why Use Ollama Instead of ChatGPT?
> 
> People typically choose Ollama when they want:
> 
> ✅ Maximum privacy — data never leaves their hardware.  ￼
> ✅ No running costs — no API or subscription fees.  ￼
> ✅ Offline access — AI working without internet.  ￼
> ✅ Customization & self-hosting — full control of models and fine-tuning options.  ￼
> 
> People who want top-tier language understanding, the latest updates, built-in tools (search, plugins), and a friendly web UI often stick with cloud services like ChatGPT because that experience is ready to use without needing powerful hardware or setup.

Yup, that's a pretty good summary, but I'll add a few notes about what I think you should remember

## Ollama
Ollama is a software tool that allows you to run Large Language Models (usually called LLMS, think ChatGPT, Copilot, Gemeni) on you own laptop/pc (we typically refer to this as 'running local', or 'running locally'). This comes with pros and cons as outlined above. Running it locally is more difficult, slower, and (potentially) more securely.

This means that you will probably get 'better' results using the LLMs that you are used to. But those might not be an option for your business.

## Information Security
In case you don't know yet, uploading other peoples information into ChatGPT — or its friends — can be an information security violation beaking agreements like [Copyright Law](https://www.copyright.gov/title17/), [HIPAA](https://www.cdc.gov/phlp/php/resources/health-insurance-portability-and-accountability-act-of-1996-hipaa.html), and [GDPR](https://gdpr-info.eu/). Think uploading someone else's intelectual property (IP), a companies trade secrets, or even a professor's homework questions. All of that information is inherently valuable and, when disclosed to a cloud-based LLM, shares that information unintentionally with other people.

A foreign actor outside OpenAI could hack into ChatGPT and see the content that you've uploaded and use it how they wish. Alternatively, some employees within OpenAI might have access to your prompts and responses.

## So what?

So... if you get a job after you graduate and need to use AI to get your work done, said company might have a problem with you uploading their trade secrets to (or simply using) ChatGPT. This is where something like Ollama can come in clutch.
Even if running an LLM locally is slower than running it on the cloud, the information never leaves your computer, never passes your firewall, and (generally) won't break the information security rules that you've probably agreed to.

> [!WARNING]
> This is not legal advise. You're adults. Don't do things you said you won't.

In sum, we're choosing to use a local LLM because you can use it regardless of your business context — even with your sensitive datasets. After finishing this page, you should be able to answer the following questions:
> [!IMPORTANT]
> * What is Ollama?
> * Name some advantages and disadvantages of running an LLM locally.
> * Are you stoked out of your mind to get started? (Correct answer: Yes)

[Next page](https://github.com/MitchMcCoard/Kalgotra-Agentic-AI-Assignment-Instructions/wiki/Installing-relevant-software)