# padi

Hold **F8**, circle anything on your screen, ask out loud, and padi answers out loud.

**[Download the latest version](https://github.com/BlackBeeDev/padi-releases/releases/latest)**: get `padi_x.y.z_x64-setup.exe` under *Assets*.

Installed copies update themselves: padi checks for a new version each time it starts (or right-click the tray icon, then **Check for updates**).

Padi is a voice companion for Windows. Hold **F8**, circle anything on your
screen, ask a question out loud, and Padi answers out loud.

## What you need

- Windows 10 or 11 on an Intel or AMD PC (ARM laptops work too, a bit slower)
- 8 GB of RAM or more
- About 1 GB of free disk space
- A microphone and speakers or headphones
- An **OpenAI** or **Claude** API key (Padi can also run fully offline with
  Ollama; ask whoever shared padi with you)

## Install

1. Download the installer from the [latest release](https://github.com/BlackBeeDev/padi-releases/releases/latest).
2. Run it. Windows may say **"Windows protected your PC"** because the beta
   is not signed yet: click **More info**, then **Run anyway**.
3. The installer needs no admin rights and installs only for you.
4. When it finishes, Padi starts and its icon appears in the tray (bottom
   right, by the clock; it may be under the **^** arrow).

## Add your API key

The first time, Padi opens its settings on the **AI key** tab.

1. Paste your key: OpenAI keys start with `sk-`, Claude keys with `sk-ant-`.
2. Click **Test & save**. Padi checks the key and stores it in Windows
   Credential Manager on your PC.

You can reopen settings any time: right-click the Padi tray icon, then
**Settings…**

## Use it

1. Hold **F8** (or the middle mouse button) and circle something.
2. Let go and ask, for example "Why is this an error?" or "Explain this
   diagram to me."
3. Padi answers out loud. Ask a follow-up within a few seconds, or say
   "thanks".
4. Press **Escape** to stop Padi at any time.

Try "write a reply to this" over an email: Padi shows the draft in a small
card with a copy button.

## Settings

- **Style:** pen color, answer length (Short, Balanced, Detailed),
  conversation mode, start with Windows.
- **AI key:** add, replace or remove your key.

## Privacy

Padi only looks at your screen when you hold F8 and circle something. With
an API key, the part you circled and your question are sent to OpenAI or
Anthropic to answer. Your voice is turned into text on your PC, and Padi's
voice is generated on your PC. Nothing is saved to disk.

## Uninstall

Windows Settings > Apps > Installed apps > padi > Uninstall.

## Feedback

Tell whoever shared padi with you what it got right, what it got wrong, and anything that felt
slow or confusing.
