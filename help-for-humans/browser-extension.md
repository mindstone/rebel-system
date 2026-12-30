---
description: "What Your Browser is, how to install it, what it can see, and what to try when the pairing flow gets temperamental."
last_updated: "2026-12-30"
---

# Your Browser

Your Browser uses the Rebel extension that lets Rebel see the page you're looking at, so you can ask it to summarise, save, or act on that page without playing courier between tabs. This is the browser you already use, distinct from **Rebel's Browser**, the separate browser Rebel runs.

## What it can do

Rebel works in tabs it opens inside your browser, grouped under **Rebel** at the top, in the background. It doesn't switch you to them or bring your browser forward. It works only in those tabs, or in your own tab when you started the conversation from it. The **Rebel** group stays open while it works. You can watch at any time by clicking one of its tabs.

- Open pages, and list, use and close the tabs it opens in your browser.
- Read the page you're looking at, or one of the tabs it opened, and quote what you've selected.
- Type, press keys, hover, click and fill in forms, including drop-downs, date fields and sliders.
- Drag things, such as a card on a board.
- Wait for a page to load, and tell you what changed after each step.
- Take a screenshot of one of its tabs. If you're using that browser window at the time, Rebel reads the page's text instead, so it never switches tabs under you. It can take the picture once you've moved to another window.

When it needs you, for example to sign in, it asks in the conversation and waits until you choose **Done** there. If a menu only opens under your mouse, or a drop-down stays open over another field, Rebel finishes what else it can and tells you which control needs your help. Follow the requested steps, then choose **Done** so Rebel can read the page and carry on. If you click or type in one of its tabs while it works, it waits until you stop and reads the page again before carrying on.

Loading the extension gives Rebel access to all websites, so it doesn't ask site by site. Your [Safety Rules](rebel://settings/safety#safetyRules) still decide what it may do on each one. If you limit Rebel's site access in your browser's extension settings, your browser asks you when Rebel needs a site, and you can allow it there.

### What it can't do

- A few sites only respond to typing and clicks made by a person. On those, Rebel tells you which step to do yourself, or you can use **Rebel's Browser**.
- Some controls still beat it: drawing areas, some boards while their tab is in the background, and drags where the card and its new spot don't fit on screen together.
- It can't read records of the page's behind-the-scenes activity or errors, save pages as PDFs, or upload files from your computer. **Rebel's Browser** can save PDFs and upload files.

Rebel only acts in your browser when a task needs it.

## Ask Rebel about a page or selection

With the extension installed in Chrome ([how to install it](#how-to-install-it)), right-click a page or some selected text and choose **Ask Rebel**. A box in Chrome's side panel shows exactly what will be sent: your selection, or the whole page's text if nothing is selected, with the page's title and address. You can switch between **Selection** and **Whole page**. Add an optional note, then press **Send to Rebel**. Every send starts a new conversation in Rebel and opens the Rebel app on it. What you send is handled like a message you type to Rebel: it goes into that conversation and to the AI model Rebel uses.

The first time, Chrome asks **Open Mindstone Rebel?**: that is Chrome checking before an extension opens an app on your computer. Tick **Always allow** in that prompt: from then on Chrome opens Rebel without asking. It only skips Chrome's question; the box still shows you what will be sent, every time, before you press **Send to Rebel**. Until you do, Chrome asks on each send.

Chrome's own pages, the Chrome Web Store and PDFs in Chrome's viewer send only their title and address. The box says **Chrome won’t let Rebel read this page. Only the title and URL below will be sent.** Very long pages or selections send only the first 200,000 characters, and the rest isn't sent; the box says so before you send. To ask about a later part, select that part and send it.

### From your phone

On Android, share a page to Rebel, or select text and choose **Ask Rebel**. On iPhone, share to Rebel from Safari; select some text first to send just that. The same box opens in the Rebel app: check what's being sent, add an optional note and press **Send to Rebel** to start a new conversation. Android page sharing sends only the title and link; the box says **Only the title and link are sent.**

## How to install it

Open **Settings → Connectors**, choose **Your Browser**, then **Set up with Rebel**.

Rebel will walk you through the rest in chat. You pick the browser, it prepares the files, and opens the right windows. Follow its instructions.

In practice, that usually means:

1. Tell Rebel which browser to use, if it asks.
2. Rebel prepares the extension folder and opens your browser's extensions page when possible.
3. Follow the instructions in chat to enable **Developer Mode** and load the revealed **Rebel** extension folder.
4. Tell Rebel when the extension is loaded or the Rebel icon appears. Rebel checks that it's connected.

Should take about a minute. Even software occasionally behaves.

## Supported browsers

- Chrome
- Edge
- Brave
- Arc
- Vivaldi
- Opera

Any Chromium-based browser, basically.

## Troubleshooting

### Rebel says it can't find your browser

Close the browser, relaunch Rebel, and try again.

If that still fails, install Chrome first. It is the least surprising option.

### The extensions page won't open

Open `chrome://extensions` manually in your browser and load the revealed **Rebel** extension folder.

### The install window closed

Set up **Your Browser** again from Settings and follow the new instructions.

### It says Developer Mode is required

Correct. Flip the **Developer Mode** toggle at the top-right of the extensions page.

It's reversible. The extension is local and does nothing in the background unless you ask Rebel to use it.

### A step stops because a Rebel tab is paused

If you fold the **Rebel** group shut, some browsers, Edge among them, pause its tabs to save memory, and a paused tab stays paused until someone clicks it. Rebel asks you in the conversation to click that tab once (it's in the **Rebel** group in your tab bar). Do that, and Rebel can try the step again.

### It's still not working

Quit and reopen Rebel, then try again. The bridge sometimes benefits from a fresh start. Dramatic, but effective.

## What to expect once it's installed

Rebel can use the extension to:

- read page context
- quote selected text
- fill fields and click on the page
- help you summarise, save, or act on the current page

Nothing is sent anywhere just because the extension exists. Rebel only uses it when you ask.

## Conversation scoping per tab

Each browser tab that has Rebel running has its own independent conversation context. Switching tabs does not carry the conversation over — what you were working on in one tab stays in that tab, and starting a new conversation in a different tab begins fresh.

This means you can have Rebel open in multiple tabs at once — different tasks, different conversations — without them interfering with each other. Your context in one tab is never visible to another.

The extension runs locally.

Rebel only sees what you point it at, and nothing leaves your machine unless you ask Rebel to do something with it.
