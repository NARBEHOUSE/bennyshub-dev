# Build a Benny’s Hub game with local AI

[Choose another starting point](README.md#choose-your-starting-point) · [Play the demo](README.md#play-the-demo) · [Test your game](CODEX-QUICKSTART.md#4-test-for-independent-play)

**Local AI** means your own computer runs the model that generates the answers. In this example, **Ollama** runs a downloaded model. **Codex** gives it tools to read the starter kit, propose edits and run your game. You can also use Ollama by itself for brainstorming.

The model helps you build the game. Players won’t need Ollama to play it.

## Before the workshop

Try the setup on the computer you’ll bring. Model downloads can be several gigabytes. If your computer struggles, you can still [design a game in local chat](#just-want-to-brainstorm) or follow the [Claude or Codex route](README.md#choose-your-starting-point).

**What still goes online?** You’ll need internet access to download the software and model. The game loads live scanning, voice and other shared files from Benny’s Hub. Your coding app may also use online services for sign-in, web searches or connected tools. A local model doesn’t guarantee an offline or private session. Use fictional player details and keep student and patient information out of the project.

## 1. Get the kit and model

1. Open [bennyshub-dev](https://github.com/NARBEHOUSE/bennyshub-dev), choose **Code → Download ZIP** and extract it. Rename the folder containing `AGENTS.md`, `GAME.md` and `demo/` after your game. Keep the ZIP as a backup.
2. [Install Ollama](https://ollama.com/download) and open it. Use version **0.34.0 or newer** for the ChatGPT desktop connection below.
3. Download a **local** model that supports tools, which are how a coding assistant reads and changes files. [Qwen3.5 9B](https://ollama.com/library/qwen3.5:9b) is one example to try if it fits. Skip models labeled **Cloud**. To download this example from PowerShell on Windows or Terminal on macOS or Linux, run this command.

```sh
ollama pull qwen3.5:9b
```

4. In **Ollama Settings**, look for **Context length**. This is how much text the model can use at once, including instructions, code and chat. Ollama recommends **at least 64K tokens** for Codex. Larger settings use more memory. A model can fit on disk and still be too large to run comfortably with that much context.

## 2. Connect a coding assistant

### Desktop setup

1. Install and sign in to the [ChatGPT desktop app](https://learn.chatgpt.com/docs/quickstart) with Codex access.
2. In Ollama, open **Apps** and turn on **ChatGPT (Desktop)**. Follow the prompts. Under **Settings → Apps → ChatGPT**, choose a compatible downloaded model. Save and restart ChatGPT when prompted.
3. In ChatGPT, select **Codex**. Open your extracted game folder as a local project and start a new coding chat. Pick the **Ollama model you downloaded** in the model selector. Check the selection again when starting a new session.

Only requests using the selected Ollama model go to Ollama. Regular Chat, voice and other models keep their own connections. To undo the integration, switch ChatGPT off in Ollama’s **Apps** and restart ChatGPT if prompted.

### Terminal option

If the desktop connection is unavailable or you prefer a terminal, install the [Codex CLI](https://learn.chatgpt.com/docs/codex/cli). Keep Ollama running. Open a terminal in the folder containing `AGENTS.md` and run the following command. Substitute your downloaded model’s exact name if you chose another.

```sh
codex --oss --local-provider ollama -m qwen3.5:9b
```

## 3. Check the connection before editing

Paste this into the coding chat.

```text
Use only the files in this project. Don't search the web, edit files,
install software or publish. Read AGENTS.md, GAME.md and demo/index.html.
What is the demo called? Which two keys control it? How can someone
pause without holding a switch? Show me the files you checked.
```

Look for **NARBE Magic Button** and **Scan to Pause**. The default keys are **Space** to move and **Enter** to choose. With Auto Scan on, Select alone should be enough. Repeat with remapped buttons and both timing options when testing alongside the Hub. If the answer is wrong, check the folder and model selection before allowing edits.

While the answer is generating, open a second terminal on the same computer and run this check.

```sh
ollama ps
```

Look for the chosen model and its memory use under **PROCESSOR** (CPU, GPU or a mix). Check **CONTEXT** for the active context length. If the list is empty, try again during a longer response. Confirm the model is installed with `ollama ls` and check that the app selected it. This check shows what’s loaded locally. It can’t establish where every app request goes.

## 4. Make one playable decision

```text
Start a local web server in the game folder on 127.0.0.1, using
port 8000 if free. Give me the /demo/ and / links. Ask before any
install. Leave the files unchanged and don't publish.
```

[Try Magic Button](README.md#play-the-demo) first. If the model can’t start a server, use the [manual server commands](CODEX-QUICKSTART.md#if-something-stalls).

Then use the [three game prompts](README.md#build-your-game). Start with one choice and two outcomes. For example, a player can choose to fish by the rocks or in open water. The game casts the line. Ask for one change at a time and try it yourself.

If the model gets stuck, paste this with your own observation.

```text
I reached Pause using Enter alone, but after I chose Settings the
highlight stopped moving. Check whether it says Parked, then compare
this screen with demo/js/input.js and the relevant rule in
hub-reference/ACCESSIBILITY.md. Explain the smallest fix. Wait for
my approval. Keep the shared Hub files and demo unchanged.
```

A **Parked** indicator can be expected. Tap Select once to resume scanning. If you can only continue by clicking, record the problem and retest after a fix.

## Why results vary

Two computers can give different results with the same prompt. Even on the same computer, a second attempt can produce different code.

| Factor | What you may notice | What to try |
| --- | --- | --- |
| Model family, size and coding ability | A model can explain code well but struggle to use tools or follow the switch rules. | Check one small edit before asking for a whole game. |
| Compression (quantization) | A more compressed model uses less memory and can lose accuracy. | Compare versions on the same small task and switch test. |
| RAM, graphics memory and other open apps | The model may fail to load or slow down when memory runs short. | Close unused apps or choose a smaller model. |
| CPU, GPU and hardware support | Generating an answer can be slow, especially when work moves to the CPU. | Check `ollama ps`. Faster hardware alone won’t make a mistaken design correct. |
| Context length and chat history | Long chats can crowd out early instructions. | Save decisions in `GAME.md`. Start a fresh chat and ask it to reread the relevant rules. |
| Prompt detail, project size and tool permissions | A vague request or missing file access can lead to guesses. | Name the screen, expected behavior and files. Review requested permissions. |
| Generation settings and randomness | Repeating a request can change the answer. | Keep a working copy and compare one change at a time. |

## Just want to brainstorm?

In the Ollama desktop chat, select a downloaded model and attach `AGENTS.md` and `GAME.md`, or paste their text. Ask it to interview you one question at a time and return a draft of `GAME.md`. Review the draft and save it in your game folder yourself. Sharing text in a chat doesn’t automatically give it permission to edit the folder or run the game.

## Before sharing

Use the [two-switch and one-switch tests](CODEX-QUICKSTART.md#4-test-for-independent-play) and [CHECKLIST.md](CHECKLIST.md). Include a player who uses the intended switches. When ready, [publish a clean copy](CODEX-QUICKSTART.md#5-publish-when-ready) and repeat the tests on the live link. Keep model files, chat logs and local settings out of the upload.

**Official setup references** · [Ollama with ChatGPT Desktop](https://docs.ollama.com/integrations/chatgpt) · [Ollama with Codex CLI](https://docs.ollama.com/integrations/codex) · [Context and memory](https://docs.ollama.com/context-length) · [Local and cloud settings](https://docs.ollama.com/faq) · [Ollama commands](https://docs.ollama.com/cli)
