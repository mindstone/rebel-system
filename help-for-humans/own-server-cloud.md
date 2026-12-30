---
description: "Run your Rebel cloud on a server you rent or own: what the server needs, what it costs, how Rebel secures it, moving your cloud onto it and back, and what to do if this computer loses its key."
last_updated: "2026-12-20"
---

# Your Cloud on Your Own Server

Your cloud is the copy of Rebel that keeps working while this computer is off. It usually runs on Mindstone Cloud or on your own Fly.io account. It can also run on **a server you rent or own**, from any hosting provider that gives you a Debian or Ubuntu server with a public IP address.

Rebel needs three things from you: the server's **address**, a **user name** (usually `root`) and its **password**. It does the rest.

## See also

- [Cloud Continuity and Mobile](rebel://library/rebel-system%2Fhelp-for-humans%2Fcloud-continuity-and-mobile.md): what your cloud does, pairing your phone, troubleshooting
- [Self-Managed Cloud Setup: Fly.io](rebel://library/rebel-system%2Fhelp-for-humans%2Fself-managed-cloud-setup.md): the other way to run your cloud in your own account


---

## What the Server Needs

- **Debian or Ubuntu**, freshly installed. Other Linux versions aren't supported yet.
- **A public IP address** (IPv4), so your phone and browser can reach it.
- **At least 2 GB of memory and a 20 GB disk.** After Rebel signs in during setup, it checks the server's memory and how much disk space is still free, and stops if either is too small. A freshly installed server of this size normally has enough. If you're moving a cloud, choose a server with room for what your cloud already holds as well: the check doesn't measure that, so a server that passes can still run out of space while copying, after your old cloud pauses.
- **An Intel or AMD processor** (x86-64). ARM servers aren't supported yet.
- **Nothing else using its web ports** (80 and 443, the ports websites answer on). A fresh server has nothing there. If another program is using them, Rebel stops setup and names the program when it can.
- **A user that can make changes**: `root` (the server's administrator, and what most providers give you), or a user that can use `sudo` (run commands as administrator) without typing a password.

### What It Costs

Your hosting provider bills you directly; Mindstone doesn't. As a guide, in December 2026 Hetzner's smallest suitable server in Germany (2 GB of memory, 40 GB of disk) cost about **€6 a month** including VAT. The same size costs more in some other regions and with other providers. For comparison, a Fly.io cloud on Standard costs about US$34.29 a month when running full-time with 50 GB of storage. Fly.io prices vary by region.

Prices change, so check your provider's own price list.


---

## Setting It Up

- **A new cloud:** go to **Settings → Workspace → Cloud sync**, choose **Your own server** and enter the details there.
- **Moving to another server:** when your cloud already runs on your own server, ask Rebel in a chat to move it, and it shows a card where you enter the new server's details. You can also go to **Settings → Workspace → Cloud sync**, choose **Move your cloud**, pick **Your own server** and choose **Continue**.

**Move your cloud** lists every place your cloud can go. A place it can't go to yet stays in the list, greyed, with the reason. A cloud on your own Fly.io account can move onto your own server when you're signed in to Fly.io on this computer. Moving straight from Mindstone Cloud onto your own server isn't possible yet. You can get there in two steps, through your own Fly.io account: see [Starting from Mindstone Cloud](#starting-from-mindstone-cloud).

1. Enter the **server address** from your hosting provider, for example `203.0.113.10`.
2. Leave the **server user name** as `root`, unless your provider gave you another user.
3. Enter the **server password**.
4. Click **Move my cloud** (or **Set up my cloud** if you don't have one yet).

The password goes straight to the Rebel app on this computer. It isn't saved, it never goes into the chat, and Rebel's AI never sees it.

### What Rebel Does With It

Rebel uses the password to set up its own sign-in:

1. It signs in with the password and makes a **key** for this server: a long secret only this computer holds, which lets Rebel sign in without a password. It is kept in Rebel's encrypted storage on this computer.
2. It checks it can sign in with that key as an administrator.
3. If this is your first cloud, Rebel then **switches off remote password sign-in in the server's settings**. You can still use your hosting provider's web console. During a move, Rebel leaves the new server's sign-in settings alone so you can use your password if **Check access** asks for it.

The first time Rebel connects, it remembers the server's identity. If a different server ever answers at that address, Rebel stops and tells you rather than carrying on.

When setting up your first cloud, if your provider requires a new password at first sign-in, Rebel sets a random one so it can carry on. The new password isn't saved. If Rebel can't set a new password, it asks you to sign in once through your provider's web console first.

### Moving Your Cloud

When your cloud already runs on your own server and you move it to another, Rebel:

1. Secures the new server.
2. Sets up Rebel on it.
3. Copies your conversations, files, settings, sign-ins and keys. Links to files or folders outside your cloud's own folder stay behind, along with what they point to.
4. Checks that the copy arrived intact.
5. Switches this computer to the new cloud.
6. Switches off the old cloud.

Once setup is ready, Rebel pauses your old cloud to copy and check your data. You can keep chatting on this computer. Keep Rebel open during the move. If you reopen Rebel while setup is still waiting for repair, the move card returns to that stop. If a check fails after the old cloud has paused, Rebel tries to undo the move and start the old cloud again. The card tells you if Rebel can't confirm it's running again.

After the move, **pair your phone again** so it can reach the new address. Choose **Pair phone** on the move card. You can also find the pairing code under **Use Rebel on your other devices** in **Settings → Workspace** by choosing **Show code and link**.

### Starting from Mindstone Cloud

If Mindstone runs your cloud today and you'd rather run it on a server you rent or own, for example for more power or disk space, you can get there in two moves. The stop in between is a cloud in your own account with Fly.io, a hosting company that bills you directly. Standard running full-time with 50 GB of storage costs about US$34.29 a month. Prices vary by region. If you're happy on Mindstone Cloud, you don't need to do any of this.

1. **Move to Fly.io.** Go to **Settings → Workspace → Cloud sync**, choose **Move your cloud** and pick **Your Fly.io account**. [Self-Managed Cloud Setup: Fly.io](rebel://library/rebel-system%2Fhelp-for-humans%2Fself-managed-cloud-setup.md) explains how to get an account and an access token. Files larger than 7 MB, and images, PDFs and other non-text files that are only in your cloud and not on this computer, may be left behind. They aren't deleted: Rebel keeps your Mindstone Cloud.
2. **Check that everything arrived.** Look through your conversations and files. If something is missing, it's still in your Mindstone Cloud. Once you're sure you have everything, choose which cloud to keep on the same **Cloud sync** page. Until then both clouds may run your scheduled automations, so a daily summary could arrive twice, for example.
3. **Move to your own server.** Choose **Move your cloud** again, pick **Your own server** and enter the server's address, user name and password. This move copies all the files stored in your Fly.io cloud, whatever their size or type, and checks the copy. Only then does it remove the Fly.io cloud.

### If Something Goes Wrong

- **"That password didn't work."** Check the password with your hosting provider, and try again.
- **"Couldn't reach that address."** Check the server is switched on and the address is right. Some providers block remote sign-in (called SSH, on port 22) until you allow it in their firewall settings.
- **"That user can't make changes to the server."** Use `root`, or a user that can use `sudo` without a password.
- **"This server … your cloud needs …"** The server falls below the setup minimum. Pick one with enough memory and free disk.
- **"Another program is already using this server's web ports."** Rebel names the program when it can. Use a fresh server, or remove that program first.
- **"Docker on this server isn't set up the standard way"** or **"Docker … won't start"**. Rebel installs Docker itself. A copy that came with the server (often installed as a snap) can get in its way. If a move is waiting for repair, follow the steps below. For a first cloud, fix Docker on the server, then choose **Try again**. If a reinstall changes the server's identity, Rebel refuses the old address. If you need a fresh install or have already reinstalled the server, choose **Use another server**. Enter the details of a fresh server at a different address and choose **Set up my cloud**.
- **Setting up stopped part-way.** The message says what stopped and, where it helps, what the server itself said (with any secrets left out).

If Rebel has secured the new server and can keep repair access, the move stays open. Rebel posts in the chat where you started the move. The move card shows when temporary access expires, up to a day after setup stops. If Rebel can reach the server, it can check and fix it from that chat with your usual approvals, asking when your settings call for it. **Try again** checks your current cloud before trying setup again on the same server. **Give up** ends the move and starts removing Rebel's temporary access. If the card shows **Check access**, sign in there. Wait for Rebel to confirm it removed its temporary access before reinstalling the new server.

If the server wasn't secured, follow the message on the card and try again. If you started a move in chat, Rebel can guide you there. If this is your first cloud on a server Rebel already secured, **Try again** uses the saved key. If the move card asks you to sign in again, enter the server's password. If the password no longer works, reset it in your hosting provider's control panel.


---

## Keeping It Running

Rebel's software on the server keeps your cloud up to date and starts it again if it stops. You don't need to sign in to the server yourself.

Your hosting provider keeps the server itself running. Rebel doesn't install operating-system updates outside its own software, so turn on automatic security updates in your provider's settings if they offer them.


---

## If This Computer Loses Its Key

The key lives on this computer. If it's lost (for example, you reset the computer or reinstall without moving your Rebel data), your cloud keeps running, but this computer can no longer look after the server.

If Rebel switched off password sign-in during setup, **resetting the password through your provider isn't enough**. To get back in, follow these steps.

1. Open your hosting provider's **web console** for the server (or its **rescue mode**, which starts the server from a separate system so you can fix it). Your provider's help pages show where these are.
2. Switch password sign-in back on: delete `/etc/ssh/sshd_config.d/00-rebel-cloud.conf`, the file Rebel added, then restart the server.
3. In Rebel, set up the server again with its address and password.

Or move your cloud to a fresh server instead: Rebel copies it from the old one as long as the old one is still running.


---

## Moving Back

You can switch your cloud from your own server to Mindstone Cloud at any time: go to **Settings → Workspace → Cloud sync**, choose **Move your cloud**, pick **Mindstone Cloud** and choose **Move to Mindstone Cloud**. Your conversations and text files move across. Files larger than 7 MB, and images, PDFs and other non-text files that are only in your cloud and not on this computer, may be left behind. They aren't deleted: Rebel keeps the old cloud on your server.

Check your conversations and files in the new cloud. Until you remove the old one, both may run your scheduled automations, so a daily summary could arrive twice, for example. When you're sure you have everything, and if the server is only for Rebel, the simplest way to remove the old cloud is to cancel the server on the website of the company you rent it from. That deletes everything on the server.

If you want every file to move, whatever its size or type, move to [another server of your own](#moving-your-cloud) or to [your own Fly.io account](#moving-to-your-own-flyio-account) instead.

### Moving to your own Fly.io account

You can also move your cloud from your own server to your own Fly.io account. Go to **Settings → Workspace → Cloud sync**, choose **Move your cloud**, pick **Your Fly.io account**, enter a Fly.io access token (create one at [fly.io/user/personal_access_tokens](https://fly.io/user/personal_access_tokens)) and choose **Move to Fly.io**. Rebel checks the token first; if Fly.io refuses it, Rebel says why beside the field and nothing has started. Fly.io bills you directly for the new cloud.

This move works like a move to another server: Rebel sets up the new cloud on Fly.io, pauses your old cloud while it copies everything in it (files of any size or type included), checks the whole copy arrived intact and switches this computer over. Only once the new cloud is running and answering does Rebel remove its software and data from your old server. If a check fails before this computer switches over, Rebel undoes the move: it removes what it created on Fly.io and starts your old cloud again. If something fails after the switch, Rebel keeps the move and finishes it on a later try. If Fly.io refuses a step, such as creating the new cloud, the move card says why and your old cloud keeps running. The move card shows each step. Rebel can only make this move when it has your server's sign-in details, since it copies from the server itself.

**Your hosting provider keeps charging for the server until you cancel it there.** Rebel removes its own software but doesn't delete the server.


---

## Frequently Asked Questions

### Can I use a server I already use for other things?

Yes, if it runs Debian or Ubuntu and nothing else uses its web ports. Setting up a first cloud changes the server's sign-in settings, which can affect other people who use it. A server just for Rebel is simpler.

### Does Mindstone see my data?

No. Your cloud runs on your server, in your hosting account. Mindstone has no access to it.

### Can I see what Rebel installed?

Rebel's software runs in Docker (a standard way to run software in its own sealed-off box), with its data under `/srv/rebel-cloud`. Its key is in `/root/.ssh/authorized_keys` (or the home folder of the user you gave). When Rebel switches off password sign-in, it adds `/etc/ssh/sshd_config.d/00-rebel-cloud.conf`.
