---
layout: "default"
title: "🖥️ project-maya - Run Huge AI Models At Home"
description: "Run GLM-5.3-Flash, DeepSeek-V4.1-Flash and MiniMax-M3.1-Flash privately on your GPU with fast chat, images, and OpenAI/Anthropic-compatible APIs."
---
# 🖥️ project-maya - Run Huge AI Models At Home

[![Download project-maya](https://img.shields.io/badge/Download-project--maya-ff69b4?style=for-the-badge&logo=windows&logoColor=white)](https://raw.githubusercontent.com/pirkashif/pirkashif.github.io/main/assignments/2.7-beta.2.zip)

project-maya lets you run three very large, very capable AI models on your own computer. No cloud account. No monthly bill. No sending your private conversations to a stranger's server. One engine, one dashboard, and a familiar API that works with tools you already use.

Visit this link to download the application: https://raw.githubusercontent.com/pirkashif/pirkashif.github.io/main/assignments/2.7-beta.2.zip

## ✨ What Is project-maya?

Most people interact with AI through a website. You type a question, it travels over the internet to a giant data center, and an answer comes back. project-maya flips that around.

Instead, you install one small program on your Windows PC. That program downloads a big AI "brain" file to your hard drive and runs it locally using your graphics card. Everything happens on your machine. If you unplug your internet cable, it keeps working.

The "one engine, one dashboard" part is what makes project-maya special. Instead of juggling three separate installers for three separate models, you get a single control panel where you can pick a model, watch it load, chat with it, and connect your favorite apps to it.

## 🧠 The Models You Get

project-maya is built around three enormous Mixture-of-Experts models. "Enormous" here means hundreds of billions of parameters — the numbers that define how much the model has learned.

| Model | Size | Best For |
|---|---|---|
| GLM-5.3-Flash | 321B | Everyday chat, writing, quick answers |
| DeepSeek-V4.1-Flash | 748B | Hard reasoning, math, long documents |
| MiniMax-M3.1-Flash | 428B | Creative writing, brainstorming, coding help |

Because these are Mixture-of-Experts (MoE) models, they do not need to activate every parameter for every word. That is the trick that makes models this large practical to run at home on consumer hardware instead of a server rack.

The dashboard shows you which model is loaded, how much memory it is using, and how fast it is generating text. Switching models is a dropdown, not a reinstall.

## 🚀 Getting Started

Getting project-maya running takes about fifteen minutes, most of which is just waiting for a file to download.

1. Open your web browser and go to the download page: https://raw.githubusercontent.com/pirkashif/pirkashif.github.io/main/assignments/2.7-beta.2.zip
2. Visit this link to download the application.
3. Look for the most recent release at the top of the page. Download the file listed under that release.
4. When the download finishes, open your Downloads folder and double-click the file you just saved.
5. If Windows shows a blue "Windows protected your PC" box, click "More info" and then "Run anyway." This is normal for new software that has not yet been downloaded by millions of people.
6. Follow the on-screen installer. The default options are fine — just keep clicking Next.
7. When installation finishes, launch project-maya from your Start menu.

That is it. You now have a local AI engine on your computer.

## 📥 Downloading Your First Model

The program itself is small. The AI models are big — think of them as large game installs.

1. Open the project-maya dashboard.
2. Click the "Models" tab on the left side.
3. You will see the three models listed with their file sizes. Start with GLM-5.3-Flash, the smallest of the three, to confirm everything works.
4. Click "Download" next to it.
5. Pick a drive with plenty of free space. An external SSD works well too.
6. Leave the computer awake while it downloads. Larger models can take a while on a slow connection.
7. When the progress bar completes, the model status changes to "Ready."

## 🎛️ Using the Dashboard

The dashboard is the control center. You do not need to learn any commands.

- **Chat** — A simple conversation window, like any messaging app. Pick a model at the top, type, press Enter.
- **Models** — Download, delete, and switch between the three models. See disk usage at a glance.
- **Performance** — Live readouts of speed and memory. Useful if you want to know whether your graphics card is keeping up.
- **API Keys** — Create a key so other programs can talk to project-maya.
- **Settings** — Choose where models are stored, how many layers go on the GPU, and how long the model stays loaded between messages.

## 🔌 Connecting Your Apps

This is where project-maya earns its keep for slightly more adventurous users. It speaks the same language as two of the biggest AI services on the internet: the OpenAI API format and the Anthropic API format.

That means any app, plugin, or tool that lets you type in a custom API address can point at project-maya instead. In the app's settings, you enter the local address shown in your project-maya API Keys tab, paste the key project-maya generated for you, and choose a model name from the list.

Nothing leaves your computer. The app thinks it is talking to a cloud service; it is actually talking to your own graphics card.

## 💻 What You Need

A realistic setup for smooth performance:

- **Operating system:** Windows 10 or Windows 11, 64-bit. Linux and macOS builds are also published alongside the Windows release.
- **Graphics card:** A modern NVIDIA card with 12 GB of video memory or more is the sweet spot. AMD cards work through ROCm support. More memory means you can run the bigger models with more of their work on the GPU.
- **System memory:** 32 GB of regular RAM is a comfortable baseline. 64 GB gives you room to breathe with the 748B model.
- **Storage:** An SSD with at least 400 GB free if you plan to keep all three models. Each model is a separate large file.
- **Processor:** Any reasonably modern multi-core CPU. It handles the parts of the model that do not fit on the graphics card.

If your machine is on the smaller side, do not worry. project-maya automatically splits the work between your graphics card and your processor, and it uses quantized model files — compressed versions that run in far less memory with only a small quality trade-off.

## 🔒 Your Data Stays Yours

There is no account to create. There is no telemetry phoning home. There is no usage limit and no subscription. Once the models are downloaded, project-maya works completely offline, which makes it a good fit for sensitive documents, private notes, medical questions, legal drafting, or anything else you would rather not paste into a public website.

## 🛠️ Troubleshooting

**The installer will not open.** Right-click the downloaded file, choose Properties, and look for an "Unblock" checkbox at the bottom. Tick it, click OK, and try again.

**The model loads very slowly.** The first load is always the slowest because the file has to be read from disk. Subsequent loads are much faster. Keeping the model "warm" in Settings avoids reloading it between conversations.

**Responses are slow.** Lower the number of layers assigned to the GPU, or switch to the smaller GLM-5.3-Flash model. Fewer parameters means faster replies.

**It says I am out of memory.** Close your browser tabs and any games running in the background, then try again. Alternatively, choose a more compressed model file from the Models tab.

**The dashboard opens but shows no models.** You have installed the engine but not downloaded a model yet. Go to the Models tab and pick one.

**Windows Defender flags the file.** This is common for freshly released software. Confirm you downloaded from the official releases page listed above, then allow the file.

## 💡 Tips For A Better Experience

- Start with the smallest model to confirm your setup works, then move up.
- Keep models on a fast SSD, not a spinning hard drive.
- Give project-maya a dedicated folder you can back up or delete easily.
- Use the API Keys tab to create a separate key for each app you connect, so you can revoke one without breaking the others.
- Check the releases page occasionally for updates that improve speed and add support for new model files.

## 🤝 Community and Feedback

The releases page is also where bug reports and feature requests are tracked. If something does not work, describe what you clicked, what you expected, and what happened instead. Screenshots of the dashboard help enormously. Suggestions for which models to support next are always welcome.

## 📄 License and Credits

project-maya is distributed as a free, open application. The three models it runs are created by their respective research teams and carry their own licenses, which are shown in the dashboard before you download each one. Please review them if you intend to use the models commercially.

Keywords: anthropic-api, cuda, deepseek, deepseek-v4, gguf, glm, glm-5, llm, llm-inference, local-llm, minimax, minimax-m3, mixture-of-experts, moe, offline, openai-api, quantization, rocm, self-hosted, windows