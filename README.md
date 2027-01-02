# How Myka fits together

Myka is the private AI I built for my household. It runs on two computers at home: a gaming PC that does the thinking, and a small always-on desktop that does everything else.

This is a tour of how the pieces fit, what broke along the way and which parts you can already use yourself. It isn’t a product, and there’s no installer. All the names and examples here are made up.

**Want to try it yourself?** Start with [PorchLeaf](https://github.com/Myka-ai-dev/PorchLeaf), an open version of my dashboard with sample data.

https://github.com/user-attachments/assets/a7f39963-516c-4422-b6a9-7e08023d0ddb

*A tour of Myka in 1 minute 18 seconds. This is my own setup, filled with made-up data. It isn’t something you can download, but the parts further down are. If you don’t see a player, [get the video file](video/myka-welcome.mp4).*

*The chat in the video is [Open WebUI](https://github.com/open-webui/open-webui) with my own styling. All credit for the chat app goes to its makers.*

## What it does

Here’s an ordinary day, with two invented people called Sam and Alex:

- **Morning:** Sam asks “what’s today look like?” and gets the calendar, the open lists and the weather.
- **Noon:** Alex types “add oat milk” and it lands on the shared shopping list.
- **Afternoon:** someone walks up to the door. A silent alert arrives first. A louder one follows with a picture and one sentence about who’s there and what they’re doing.
- **Evening:** Sam wants to play a game, so the AI steps aside and frees the graphics card. The lists, reminders and cameras keep working.

<img src="images/myka-home-and-chat.png" alt="Two phone screens: the Myka home page with calendar, weather, list and reminder tiles, and a chat answering what’s next today" width="620">

*Home and chat. These pictures come from a demo of the design, filled with made-up data.*

It also reads documents, searches the web, takes voice calls and reviews music mixes. Everyone gets private memories, plus a shared family memory that asks before it saves anything.

<img src="images/myka-lists-and-security.png" alt="Two phone screens: a shared shopping list, and the security page with a drawn camera view and a timeline of the day" width="620">

*Lists and security. The camera view is a drawing.*

## Use your own AI

Myka itself isn’t a download, but its open parts are, and each can use the AI you run at home. You need a program that runs an AI model at home. [Ollama](https://ollama.com/download) and [LM Studio](https://lmstudio.ai) are two free ones. Install one and download a model in it. Any other server that speaks the OpenAI-style language works too; that one is called **Custom Server** here.

| Part | What the AI does there | How you connect it |
| --- | --- | --- |
| [PorchLeaf](https://github.com/Myka-ai-dev/PorchLeaf#use-your-own-ai) | Chats with you | **Connect your AI** in Settings |
| [TwoKnock](https://github.com/Myka-ai-dev/TwoKnock#use-your-own-ai) | Describes who is at the door | **Connect your AI** on the launcher page. The model has to be able to look at pictures |
| [LookupLantern](https://github.com/Myka-ai-dev/LookupLantern#use-your-own-ai) | Reads web pages for you | In Open WebUI, under **Connections** |

The buttons look for a program on the same computer, try the model and connect it. There is no file to edit for that. One AI can serve all three.

The buttons are new. I tested them with pretend AI programs, but not yet with a real Ollama or LM Studio.

## The two computers

The picture shows what runs where.

![Diagram: a phone reaches the always-on desktop over a private VPN. The desktop sends questions to a gateway on the gaming PC, which runs the AI model and takes turns with games.](images/what-runs-where.png)

|  | Always-on desktop | Gaming PC |
| --- | --- | --- |
| **Hardware** | A used Dell with a 10th-gen Intel i5, 16 GB of memory and no graphics card | A 12th-gen Intel i5, 32 GB of memory and an RTX 3080 with 10 GB |
| **Job** | Everything that should always work | Running the main AI model |
| **Runs** | Chat app, dashboard, lists, reminders, cameras, alerts, voice, ad blocking and backups | The model server, and a gateway that decides when the model may be used |
| **When it’s off** | Myka is down | New chat answers stop, and the rest carries on |

At first, everything ran on the gaming PC. That meant the shopping list disappeared whenever the PC was off. Splitting the work fixed that, and it’s the design choice I’d recommend most.

## What happens when you send a message

1. Your phone reaches the desktop at home over a private VPN. Nothing is open to the public internet.
2. The chat app, [Open WebUI](https://github.com/open-webui/open-webui), adds the memories that seem relevant and the tools the AI may use.
3. The desktop asks the gateway on the gaming PC for an answer. The gateway only passes the request on if the model is loaded and ready.
4. The model writes its answer. If it needs a list, the calendar or a web page, the desktop fetches that and hands it back.
5. The answer appears on your phone as it’s written.

There is one model. It answers one or several requests at a time, depending on the model and hardware. Chats, camera descriptions and background jobs all share it, and background work gives way to people.

## Sharing one graphics card with games

The model fills most of the graphics card, so Myka and a game can’t run together. Two shortcuts handle that:

- **Game Mode** stops the model and frees the card.
- **AI Mode** loads the model, checks that it answers, and only then opens the chat again.

In Game Mode, Myka says its brain is offline instead of leaving you waiting. Camera alerts still get a description from a much smaller model on the desktop. It’s slower and sees less.

<img src="images/myka-game-mode.png" alt="Two phone screens: settings with the graphics card given to games, and a chat saying Myka’s brain is offline" width="620">

*Game Mode in the demo: the graphics card is free, and chat says so.*

## The models

The everyday model is a local model, compressed to fit the graphics card. If memory runs low or it fails to start, Myka switches to a smaller one. Both run in [llama.cpp](https://github.com/ggml-org/llama.cpp).

I compare models on the same household questions, using invented data, before I switch. The newest or biggest model hasn’t always won.

## Changing it without breaking it

Myka is meant to be there every day, so this is the routine I aim for with every change:

1. Build and test it on a copy.
2. Have it reviewed, usually by a second AI.
3. Take a backup.
4. Install it only after I say yes.
5. Keep an undo ready.

Myka can also change its own look when I ask in chat. It shows me a preview, waits for my approval and undoes the change if a health check fails. It can’t change how it behaves this way.

I build Myka with Claude Code and Codex. Having one check the other’s work has caught real bugs, including in fixes that looked finished.

## What went wrong, and what I learned

**A camera event made chat slow.** Describing a picture pushed the conversation out of the model’s memory, so the next reply took 11 to 13 seconds to start. Keeping a small cache of recent chats cut that to about one second.

**The desktop went down, probably from a power cut.** It wouldn’t start because of a flat battery on its motherboard. Once it did, a backup had been cut off halfway and the camera software had started before its disk was ready. Now things start in the right order, and a planned restart worked. A real power cut is still untested. Test a restart before you need one.

**The AI kept seeing hats.** Camera descriptions invented caps because the pictures were small and cropped where the person used to be. Sharper pictures from the right spot, and a stricter question, fixed most of it without changing the model.

**It searched for the wrong thing.** Saved memories were placed in front of each question, and the page reader treated them as part of the question. My tests missed it because they ran without any memories. Test with the messy setup you really use.

**A fix broke something else.** A check meant to correct country names turned “New York” into “England”. I switched it off. Now I also test what a fix must leave alone.

**Camera video crashed about 3,100 times in one day.** The video chip’s driver was failing quietly in the background. Letting the processor decode the video stopped it.

## Parts you can use today

- **[TwoKnock](https://github.com/Myka-ai-dev/TwoKnock):** two-step phone alerts for [Frigate](https://github.com/blakeblackshear/frigate), quiet first and then loud with an AI description. It’s a cleaned-up copy of what I run, and that copy hasn’t been tested on a real setup yet.
- **[LookupLantern](https://github.com/Myka-ai-dev/LookupLantern):** a web lookup add-on for Open WebUI that reads only the parts of a page that match the question. It has had one short trial in a real Open WebUI.

More may follow. My restyled chat screen isn’t on the list, because [Open WebUI’s license](https://github.com/open-webui/open-webui/blob/main/LICENSE) limits changing its name and logo.

## If you want to build your own

I’d go in this order:

1. **Start with chat on one computer.** Open WebUI and one model that fits your graphics card are enough.
2. **Put it on a private VPN** before you use it on your phone. Don’t open it to the internet.
3. **Set up backups, then restore one.** My first practice restore looked fine, but the household checks failed.
4. **Add one useful thing,** such as a shared shopping list. You’ll soon see whether it fits your day.
5. **Move the always-on parts to a small second computer** once you rely on them.
6. **Leave cameras until last.** They need the most care and the most storage.

*Myka is a personal project. It isn’t affiliated with or endorsed by Open WebUI, Frigate or the makers of the models.*
