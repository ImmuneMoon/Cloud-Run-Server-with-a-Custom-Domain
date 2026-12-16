# ☁️ Run a Small Server on Google Cloud Run with a Custom Domain

![Google Cloud Run](https://img.shields.io/badge/Google%20Cloud-Run-4285F4?logo=googlecloud&logoColor=white)
![Node.js 24](https://img.shields.io/badge/Node.js-24-339933?logo=nodedotjs&logoColor=white)
![DNS: Cloudflare](https://img.shields.io/badge/DNS-Cloudflare-F38020?logo=cloudflare&logoColor=white)
![Windows PowerShell](https://img.shields.io/badge/Shell-PowerShell-5391FE?logo=powershell&logoColor=white)
[![Last updated](https://img.shields.io/github/last-commit/ImmuneMoon/Cloud-Run-Server-with-a-Custom-Domain?label=updated)](https://github.com/ImmuneMoon/Cloud-Run-Server-with-a-Custom-Domain/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](LICENSE)

**📄 [Download the PDF](Cloud-Run-Server-with-a-Custom-Domain.pdf)**

## 📖 Overview
**Run a Small Server on Google Cloud Run with a Custom Domain** walks through putting a small server of your own online, at an address such as `live.example.com`, in the same Google project as a Firebase website. The example is a Node.js **WebSocket** server, the kind that keeps a connection open so apps can talk to each other in real time, which Firebase's own hosting can't do.

It covers the Google Cloud command line, storing a secret safely, building and deploying the server, giving it your own address through Cloudflare, and setting a budget alert. It also covers the places people get stuck: two Google accounts, a domain that's "verified" for one account and not the other, and a certificate that takes an hour to arrive.

## ⚠️ Important Notes
* **It costs money while it runs.** Cloud Run bills for the time the server is busy, after a free monthly allowance. An open WebSocket keeps it busy, so a small server costs about **$0.07 an hour** while anyone is connected, or about **$12 a month** at 8 hours a day. It costs nothing while no one is connected. Set a budget alert (**Section 9**).
* **Never print a secret to the screen.** Anything on screen ends up in screenshots, shared terminal output, and chat messages. **Section 6** makes and stores a key without showing it.
* **Cloud Run's own domain mapping is in Preview,** and only in some regions. Pick one of those regions from the start (**Section 2**).
* **WebSocket connections end at the service's request timeout,** at most 60 minutes. Apps need to reconnect when that happens (**Section 7**).

## 🚀 How to Use
Download the PDF above, or read on below. Work through the sections in order. **Section 11** lists the error messages you're most likely to see.

This guide works alongside these:
* [Connecting a Custom Domain to Firebase App Hosting](https://github.com/ImmuneMoon/Connecting-a-Custom-Domain-to-Firebase-App-Hosting) - Moving your domain's DNS to Cloudflare, and putting a Firebase website on it.
* [Private Cloud Storage for Firebase App Hosting](https://github.com/ImmuneMoon/Private-Cloud-Storage-for-Firebase-App-Hosting) - Another Google Cloud service in the same project, with service accounts and permissions.
* [Building Firebase Apps in Google Antigravity IDE](https://github.com/ImmuneMoon/Building-Firebase-Apps-in-Google-Antigravity-IDE) - Installing Node.js and the Firebase CLI.
* [A Paid TURN Relay with Cloudflare Realtime](https://github.com/ImmuneMoon/TURN-Relay-with-Cloudflare-Realtime) - A relay for when networks block direct WebRTC connections, with a signalling server like the one here.
* [CLI Cheat Sheet](https://github.com/ImmuneMoon/CLI-Cheat-Sheet) - Everyday terminal commands.

---

<!-- guide:start -->

Throughout, replace:

| Placeholder | With |
|---|---|
| `<project-id>` | your Google Cloud project's ID, such as `my-site-12345`. A Firebase project's ID works: it's the same thing. |
| `<region>` | a region from the list in **Section 2**, such as `us-central1` |
| `example.com` and `live.example.com` | your domain, and the address you want for the server |

**In PowerShell, type the real value, not the angle brackets.** `<project-id>` typed as it is gives the error **The '<' operator is reserved for future use**.

## Contents

1. [Why Cloud Run](#1-why-cloud-run)
2. [Before You Start](#2-before-you-start)
3. [Install the Google Cloud CLI](#3-install-the-google-cloud-cli)
4. [Turn On the Services](#4-turn-on-the-services)
5. [The Example Server](#5-the-example-server)
6. [Store the Access Key](#6-store-the-access-key)
7. [Build and Deploy](#7-build-and-deploy)
8. [Give It Your Own Address](#8-give-it-your-own-address)
9. [Set a Budget Alert](#9-set-a-budget-alert)
10. [Two Google Accounts](#10-two-google-accounts)
11. [Troubleshooting](#11-troubleshooting)
12. [Sources](#12-sources)

---

## 1. Why Cloud Run

| Firebase part | What it's for | Can it run this server? |
|---|---|---|
| **Hosting** and **App Hosting** | Serving web pages and a website's own server code | No. They answer requests; they don't run a server of yours that holds connections open. |
| **Cloud Functions** | Short pieces of code that run when called | No. A function can't hold a connection open. |
| **Cloud Run** | Running your own server in a container | **Yes.** It supports WebSockets, and it scales down to nothing when no one is connected. |

**A Firebase project is a Google Cloud project,** so the server can live in the same project as your website, under the same billing account. You manage it from the Google Cloud console and the `gcloud` command line, rather than the Firebase console.

How it fits together:

```
App ──wss://live.example.com──▶ Cloudflare DNS (CNAME, DNS only)
    ──▶ ghs.googlehosted.com ──▶ Cloud Run service ──reads──▶ Secret Manager
```

---

## 2. Before You Start

You'll need:
- **A Google Cloud project with billing turned on.** A Firebase project on the **Blaze** plan already is one. [Connecting a Custom Domain to Firebase App Hosting](https://github.com/ImmuneMoon/Connecting-a-Custom-Domain-to-Firebase-App-Hosting#42-upgrade-to-the-blaze-plan-and-set-a-budget) shows the upgrade.
- **Your domain's DNS on Cloudflare.** The same guide shows the move, in [Section 2](https://github.com/ImmuneMoon/Connecting-a-Custom-Domain-to-Firebase-App-Hosting#2-move-your-dns-from-squarespace-to-cloudflare).
- **Node.js,** to try the server on your own PC first.
- **Owner access to the project** with the Google account you'll use. In the Google Cloud console's IAM list (at console.cloud.google.com), the basic Owner role now shows as **Owner (legacy)**. It's still the full-access Owner role (`roles/owner`).

**Pick your region now.** Cloud Run's built-in domain mapping only works in these regions: `asia-east1`, `asia-northeast1`, `asia-southeast1`, `europe-north1`, `europe-west1`, `europe-west4`, `us-central1`, `us-east1`, `us-east4`, and `us-west1`. Use the same region for every step. Google also offers two other ways to put a custom domain on Cloud Run, a load balancer and Firebase Hosting, which this guide doesn't cover.

---

## 3. Install the Google Cloud CLI

1. Download and run the **Google Cloud CLI** installer for Windows from [Google's install page](https://cloud.google.com/sdk/docs/install). Open the link in your web browser, download the Windows installer, then open the downloaded file (it's in your **Downloads** folder). Keep the installer's default choices on each page **(unsure of each page's wording)**.
2. Open a new PowerShell window, sign in (`gcloud auth login` opens a Google sign-in page in your browser), and choose your project. To open PowerShell: press the **Windows key**, type `powershell`, and press **Enter**. It has to be a window opened after the install, or it won't know the `gcloud` command.
   ```powershell
   gcloud auth login
   gcloud config set project <project-id>
   gcloud config list
   ```
   Type each line, then press **Enter**, one at a time:
   - `gcloud auth login` signs this PC in to your Google account. Your browser opens a Google page: choose the account that owns the project, then allow access **(unsure of the button's label)**. Back in PowerShell, a line starting `You are now logged in as` names the account.
   - `gcloud config set project <project-id>` makes this project the one every later `gcloud` command works on. It prints `Updated property [core/project].` A warning that you don't appear to have access to the project means the ID is wrong, or you signed in with the other account (**Section 10**).
   - `gcloud config list` shows the settings `gcloud` is using.
   - **'gcloud' is not recognized:** the window was opened before the install finished. Close it and open a new one.
   - **The window** can be closed afterwards. The sign-in and the project stay set for every new window.
3. Back in PowerShell, check that `gcloud config list` shows the **account** and **project** you expect. If you have more than one Google account, see **Section 10** first.

---

## 4. Turn On the Services
Cloud Run needs four Google services: Cloud Run itself, Cloud Build to build the server, Artifact Registry to store what it builds, and Secret Manager for the key.

In PowerShell on your PC (press the **Windows key**, type `powershell`, and press **Enter**):

```powershell
gcloud services enable run.googleapis.com cloudbuild.googleapis.com `
  artifactregistry.googleapis.com secretmanager.googleapis.com
gcloud services list --enabled
```

The first command turns on the four services, named by their Google addresses. The backtick (`` ` ``) at the end of its first line means "the command carries on, on the next line", so those two lines are one command. It can take a minute.

The second command lists what's turned on. Check all four are there.
- **Went well:** the first command ends with a line saying the operation `finished successfully`, and the list includes `run.googleapis.com`, `cloudbuild.googleapis.com`, `artifactregistry.googleapis.com` and `secretmanager.googleapis.com`.
- **An error that mentions billing:** the project has no billing turned on yet (**Section 2**).
- **The window** can be closed once it's back at the prompt.

---

## 5. The Example Server
This small server answers plain web requests with `ok`, which makes it easy to check it's up. Over WebSockets, each app sends an **access key** as its first message. A connection with the right key is passed every other connected app's messages. A wrong key gets the connection closed.

1. Make a folder for it, such as `C:\Projects\live-server`, and **avoid spaces anywhere in the path**. `gcloud` on Windows can break on a folder name with a space in it (**Section 11**). In File Explorer (press the **Windows key** and **E** together), open the drive or folder where it should go, right-click an empty space, choose **New** > **Folder**, and type its name.
2. In your code editor, make a new file, paste this into it, and save it as `package.json` in that folder. It names the server and the one package it needs, `ws`, for WebSockets:
   ```json
   {
     "name": "small-websocket-server",
     "version": "1.0.0",
     "private": true,
     "main": "server.js",
     "scripts": { "start": "node server.js" },
     "dependencies": { "ws": "^8.23.1" }
   }
   ```
3. Save this as `server.js`:
   ```js
   // A small WebSocket server for Cloud Run. Clients send the access key as their
   // first message; after that, each message is passed on to every other client.
   const http = require("http");
   const { WebSocketServer } = require("ws");

   const PORT = process.env.PORT || 8080;
   const KEY = process.env.ACCESS_KEY || "";

   // Plain HTTP requests get a short answer, which is handy for checking it's up.
   const server = http.createServer((req, res) => {
     res.writeHead(200, { "Content-Type": "text/plain" });
     res.end("ok\n");
   });

   const wss = new WebSocketServer({ server });

   wss.on("connection", (socket) => {
     let allowed = false;
     socket.on("message", (data) => {
       if (!allowed) {
         if (KEY && data.toString() === KEY) {
           allowed = true;
           socket.send("welcome");
         } else {
           // Wait a second before closing a refused connection. Closing it at
           // once can reach the client as a 502 error from Google's front end.
           setTimeout(() => socket.close(4001, "not allowed"), 1000);
         }
         return;
       }
       for (const client of wss.clients) {
         if (client !== socket && client.readyState === client.OPEN) {
           client.send(data.toString());
         }
       }
     });
   });

   server.listen(PORT, () => console.log(`Listening on port ${PORT}`));
   ```
4. Save this as `Dockerfile`, with no file extension. It tells Cloud Build how to package the server:
   ```dockerfile
   FROM node:24-slim
   WORKDIR /app
   COPY package*.json ./
   RUN npm ci --omit=dev
   COPY . .
   CMD ["node", "server.js"]
   ```
5. Save this as `.dockerignore`, so your local packages aren't uploaded:
   ```
   node_modules
   npm-debug.log
   ```
6. Save this test client as `client.js`. It connects, sends the key, and prints what comes back:
   ```js
   // client.js: connect, send the access key, and print the server's answer.
   const WebSocket = require("ws");
   const socket = new WebSocket(process.argv[2]);
   socket.on("open", () => socket.send(process.env.ACCESS_KEY || ""));
   socket.on("message", (m) => {
     console.log("Server said:", m.toString());
     socket.close(1000);
   });
   socket.on("close", (code) => console.log("Closed with code", code));
   socket.on("error", (e) => console.log("Error:", e.message));
   ```
7. Back in PowerShell, install the one package and try it on your PC. If no PowerShell window is open, press the **Windows key**, type `powershell`, and press **Enter**.
   ```powershell
   cd C:\Projects\live-server
   npm install
   $env:ACCESS_KEY = 'local-test'
   node server.js
   ```
   - `cd C:\Projects\live-server` moves this window into the server's folder (use your own folder's path).
   - `npm install` downloads the `ws` package named in `package.json` into a new `node_modules` folder. **Went well:** a line starting `added`. **`'npm' is not recognized`:** Node.js isn't installed yet (**Section 2**).
   - `$env:ACCESS_KEY = 'local-test'` sets a setting for this window only, forgotten when it closes. Here it's a made-up test key.
   - `node server.js` starts the server. **Went well:** `Listening on port 8080`, and no prompt comes back. **Keep this window open:** the server runs only while it's open.

   In a second PowerShell window, in the same folder. To open one there: in File Explorer, open the server's folder, click in the address bar at the top, type `powershell`, and press **Enter**.
   ```powershell
   $env:ACCESS_KEY = 'local-test'
   node client.js ws://localhost:8080
   ```
   The first line gives this window the same test key. The second runs the test client against the server on this PC (`localhost`), on port 8080.

   It should print **Server said: welcome**, then **Closed with code 1000**. With a wrong key, it prints **Closed with code 4001** a second later. To see that, set `$env:ACCESS_KEY` to anything else and run the second line again. Press `Ctrl` + `C` in the first window to stop the server. Both windows can then be closed.

What Cloud Run expects from any server:
- **Listen on the `PORT` environment variable.** Cloud Run sets it, to 8080 by default.
- **Avoid web paths that end in `z`,** such as `/healthz`. Cloud Run reserves some of them, and paths starting with `/_ah/`, so those requests never reach your server. For a health check, use `/` or another path.

---

## 6. Store the Access Key
The access key goes in **Secret Manager**, and the server reads it when it starts. The server gets its own **service account**, a Google identity for programs, so it can read only what you allow.

1. **Make the server's service account**, in PowerShell (press the **Windows key**, type `powershell`, and press **Enter**). Do steps 1 to 4 in this one window:
   ```powershell
   gcloud iam service-accounts create live-server --display-name "Live server"
   ```
   This makes an account named `live-server`, with "Live server" as the name the console shows. Its full name is `live-server@<project-id>.iam.gserviceaccount.com`.
   - **Went well:** `Created service account [live-server].`
   - **An error saying it already exists:** it was made on an earlier try. Carry on.
2. **Make a random key straight into a file,** so it never appears on screen:
   ```powershell
   $keyFile = "$env:TEMP\access-key.txt"
   $bytes = New-Object byte[] 32
   [System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
   [Convert]::ToBase64String($bytes) | Set-Content -NoNewline $keyFile
   ```
   - Line 1 remembers a file path in your Windows Temp folder, as `$keyFile`.
   - Line 2 makes room for 32 bytes.
   - Line 3 fills them with random numbers from Windows' secure random generator.
   - Line 4 turns them into plain text and writes it to the file, with no line break at the end.
   - **Went well:** nothing is printed, and the prompt comes back.
   - **Keep this window open** until step 3 is done. `$keyFile` exists only in this window.
3. **Store it, then delete the file:**
   ```powershell
   gcloud secrets create ACCESS_KEY --replication-policy=automatic --data-file=$keyFile
   Remove-Item $keyFile
   ```
   The first line makes a secret named `ACCESS_KEY` from the file. `--replication-policy=automatic` lets Google choose where to keep copies of it. `Remove-Item` deletes the file for good: a file deleted in PowerShell doesn't go to the Recycle Bin.
   - **Went well:** `Created version [1] of the secret [ACCESS_KEY].`, then the prompt, with nothing from `Remove-Item`.
   - **An error saying the secret already exists:** it was made on an earlier try. Still run `Remove-Item $keyFile`.
4. **Let the server read it:**
   ```powershell
   gcloud secrets add-iam-policy-binding ACCESS_KEY `
     --member="serviceAccount:live-server@<project-id>.iam.gserviceaccount.com" `
     --role=roles/secretmanager.secretAccessor
   gcloud secrets get-iam-policy ACCESS_KEY
   ```
   The first command (three lines, joined by the backticks at their ends) gives the server's account the **Secret Accessor** role on this one secret, which lets it read the value and nothing more.
   The second command shows who can read the secret.
   - **Went well:** `Updated IAM policy for secret [ACCESS_KEY].`, and the second command's list shows `serviceAccount:live-server@<project-id>.iam.gserviceaccount.com` under `roles/secretmanager.secretAccessor`.
   - **The window** can be closed afterwards.

**Does your website need the same key?** If it's on Firebase App Hosting, give its backend access with the Firebase CLI, in PowerShell, in your website's project folder. To open PowerShell there: in File Explorer, open your website's project folder, click in the address bar at the top, type `powershell`, and press **Enter**.
```powershell
firebase apphosting:secrets:grantaccess ACCESS_KEY --backend <backend-id>
```
This lets your website's backend (`<backend-id>` is its name in the Firebase console's **App Hosting** list) read the `ACCESS_KEY` secret.

If you use `firebase apphosting:secrets:set` instead, it asks for the value, then, when it creates the secret, three questions, in this order (Firebase CLI 15.29):

1. **"Is this secret for production or only local testing?"**
   - **Production** (the default): for your live site. It goes on to the next two questions.
   - **Local testing only:** for running the site on your own PC with the emulators. It asks instead for the email addresses of the people who may read the secret, and offers to add it to `apphosting.emulator.yaml`. Your live site can't read it. Chose it by mistake? Run `firebase apphosting:secrets:grantaccess ACCESS_KEY --backend <backend-id>`.
2. **"To use this secret, your backend's service account must be granted access. Would you like to grant access now?"**
   - **Yes:** your site can read the secret. With one backend, it doesn't ask which: it grants that one.
   - **No:** your site can't read it until you run `grantaccess` as above. A build that uses it fails until then.
   - **With several backends,** it asks instead whether to grant access to all of them, or which of their service accounts to choose (**Space** to tick, **Enter** to confirm).
3. **"Would you like to add this secret to apphosting.yaml?"**
   - **Yes:** your site uses the secret from its next deploy. It edits the `apphosting.yaml` of the project in the folder you're in. If there's none, it asks where to keep one, then which environment variable name to use.
   - **No:** your repository already names the secret, or a later commit will add it on purpose. Until then the secret is saved, but unused.
   - **It skips this question** if that `apphosting.yaml` already names the secret.

Then it prints how to give more people or backends access later, with `firebase apphosting:secrets:grantaccess ACCESS_KEY`. Its hint says `--email`, but the command's own option is `--emails` **(unsure whether both work)**; `--backend <backend-id>` is the same in both.

To check a value was saved without showing it, run `firebase apphosting:secrets:describe ACCESS_KEY --project <project-id>`. It lists the secret's versions; the newest should be **ENABLED**.

**In Windows PowerShell, paste the value with a right-click.** The value prompt hides what you type, and **Ctrl+V** often pastes nothing there. The command then fails with HTTP 400, "Secret Payload cannot be empty". Right-click once to paste, then press **Enter**. The empty try still creates the secret, so run the command again and accept adding a new version.

**Check the backend can read the secret, after every `secrets:set`.** After a failed first try, the empty try stops before granting access, and the second run only adds a version. **The command asks its questions only when it creates the secret.** If the secret already exists, from an earlier try or made some other way, it only adds the new value, and grants nothing. That's the likely reason one `secrets:set` once skipped every question with no failure at all **(unsure)**, so check after every `secrets:set`. The next build then fails with code 9, "Error resolving secret version". Check with `gcloud secrets get-iam-policy ACCESS_KEY --project <project-id>`: the list should include the App Hosting service accounts (their addresses include `firebase-app-hosting` or `firebaseapphosting`). If they're missing, run `firebase apphosting:secrets:grantaccess ACCESS_KEY --backend <backend-id>`, then roll out again.

**If the key ever shows up somewhere public,** make a new one and stop the old one working:
1. Make a new key file as in step 2, add it as a new version, and delete the file. Run these in the same PowerShell window as step 2's four lines, because `$keyFile` exists only there:
   ```powershell
   gcloud secrets versions add ACCESS_KEY --data-file=$keyFile
   Remove-Item $keyFile
   ```
   The first line stores the new key as the secret's newest version; the old one still works until step 3. **Went well:** a line saying it created a new version, such as `Created version [2] of the secret [ACCESS_KEY].`
2. Deploy the server again (**Section 7**), so it picks up the new version.
3. Destroy the old version, replacing `1` with its number:
   ```powershell
   gcloud secrets versions destroy 1 --secret=ACCESS_KEY
   ```
   This deletes that version's value for good, so a leaked copy stops working. It can't be undone. It asks you to confirm **(unsure of the exact wording)**: type `y` and press **Enter**. The window can be closed afterwards.

---

## 7. Build and Deploy

1. **Make a place to store the built server** (a Docker image repository), once, in PowerShell. Press the **Windows key**, type `powershell`, and press **Enter**; use this window for steps 1 to 4.
   ```powershell
   gcloud artifacts repositories create servers --repository-format=docker `
     --location=<region>
   ```
   This makes a repository named `servers`, for Docker images, in your region.
   - **Went well:** a line saying it created the repository `servers`.
   - **An error saying it already exists:** it was made on an earlier try. Carry on.
2. **Build it.** From the server's folder, Cloud Build uploads the folder, builds it with the `Dockerfile`, and stores the result:
   ```powershell
   cd C:\Projects\live-server
   gcloud builds submit . `
     --tag=<region>-docker.pkg.dev/<project-id>/servers/live-server:v1
   ```
   `cd` moves into the server's folder. In `gcloud builds submit .`, the `.` means "this folder". `--tag` is where the result is stored: your region's image store, your project, the `servers` repository, the name `live-server`, and after the colon, a version label (`v1`).
   Use a new tag, such as `v2`, each time you build a change.
   - **Went well:** the build log ends with `DONE`, and a table row whose STATUS is `SUCCESS`.
   - **A `DEPRECATED: The legacy builder is deprecated` warning** comes from Cloud Build's Docker builder, and is safe to ignore.
   - **Later builds are faster,** because unchanged parts are reused: you'll see `Layer already exists`. One rebuild took 13 seconds.
   - **The window:** keep it open until it's back at the prompt. A build takes a minute or more, and closing the window stops it. If you open a new window, `cd` into the server's folder again first.
3. **Deploy it:**
   ```powershell
   gcloud run deploy live-server `
     --image=<region>-docker.pkg.dev/<project-id>/servers/live-server:v1 `
     --region=<region> `
     --service-account=live-server@<project-id>.iam.gserviceaccount.com `
     --set-secrets=ACCESS_KEY=ACCESS_KEY:latest `
     --timeout=3600 `
     --session-affinity `
     --allow-unauthenticated
   ```

   `gcloud run deploy live-server` makes (or updates) a Cloud Run service named `live-server`. Each line after it adds one option; the backtick at the end of a line carries the command on to the next.

   | Option | What it does |
   |---|---|
   | `--image` | Which built server to run: the one from step 2. Change `v1` to match the tag you built. |
   | `--region` | Where it runs. Use the same region as everywhere else. |
   | `--service-account` | Runs the server as its own account, which can read the key and nothing else you haven't allowed. |
   | `--set-secrets=ACCESS_KEY=ACCESS_KEY:latest` | Puts the latest version of the `ACCESS_KEY` secret into the server's `ACCESS_KEY` environment variable. |
   | `--timeout=3600` | Lets a connection stay open for up to 60 minutes, the most Cloud Run allows. Without it, connections end after the default timeout of 5 minutes. |
   | `--session-affinity` | Tries to send a reconnecting app back to the same server instance. |
   | `--allow-unauthenticated` | Lets anyone connect. Your access key decides who gets further. |

   - **Went well:** it prints `OK Deploying...`, `OK Creating Revision...` and `OK Routing traffic...`, each ending in `Done`, then the service's address, ending in `.run.app`.
   - **`PERMISSION_DENIED`:** you're signed in as an account that can't deploy. Sign in as the project's Owner (`gcloud auth login`).
   - **The window:** keep it open until it's back at the prompt; closing it can stop the deploy.
4. **Test it,** in the same window, which is still in the server's folder where `client.js` is. Replace `<service-address>.run.app` with the address the deploy printed:
   ```powershell
   curl.exe https://<service-address>.run.app/
   $env:ACCESS_KEY = gcloud secrets versions access latest --secret=ACCESS_KEY
   node client.js wss://<service-address>.run.app
   Remove-Item Env:ACCESS_KEY
   ```
   The first line fetches the server's address, like a browser would. The `.exe` makes PowerShell use the real `curl` program.
   The second line copies the key into this window without showing it.
   The third line runs the test client against the live server. `wss://` is a secure WebSocket address.
   The last line removes the key from this window.
   - **Went well:** the first line prints `ok`, and the client prints **Server said: welcome**.
   - **`Reauthentication failed. cannot prompt during non-interactive execution`:** run `gcloud auth login` in a normal window, then try again.
   - **The window:** after the last line, it's safe to close. But if the test stopped before `Remove-Item` ran, the key is still in this window, so **close it** straight away.

**Apps must reconnect.** Every connection ends at the 60-minute timeout, and also when Cloud Run replaces an instance, such as after a new deploy. Have your app open a new connection when the old one closes.

> **A shortcut:** `gcloud run deploy live-server --source .` builds and deploys in one step, and makes an image repository for you. The steps above keep building and deploying separate, so you can see each one.

---

## 8. Give It Your Own Address

### 8.1 Prove you own the domain
Google needs to know your Google account owns the domain. **This is per Google account:** if your website already runs on the domain but was set up from another account, you still need to verify it for this one.

1. In PowerShell (press the **Windows key**, type `powershell`, and press **Enter**), check whether it's already verified for you:
   ```powershell
   gcloud domains list-user-verified
   ```
   This lists the domains verified for the Google account `gcloud` is signed in as. If your domain is listed, skip to **8.2**. `Listed 0 items.` means none are.
2. If your domain isn't listed, start the check. It opens Google Search Console in your browser:
   ```powershell
   gcloud domains verify example.com
   ```
   Use your own domain. In the browser, check the picture at the top right is the same Google account as `gcloud` uses (**Section 10**). Leave the Search Console tab open.
3. Search Console gives you a **TXT** record. **Switch to Cloudflare** (a separate website, at dash.cloudflare.com), and go to **DNS** > **Records** > **Add record**, choose type **TXT**, name `@` (the domain itself), and paste the value. Save it. To get there: press **Ctrl+T** for a new browser tab, click in the address bar at the top, type `dash.cloudflare.com`, and press **Enter**. Sign in, then click your domain's name in the list before **DNS**.
4. Back in Search Console, click **Verify**. Leave the TXT record in place afterward, because Google checks it again from time to time. If it can't find the record yet, wait a few minutes and click **Verify** again **(unsure of the message it shows)**.

### 8.2 Map the address to the service
Back in PowerShell:

```powershell
gcloud beta run domain-mappings create --service=live-server `
  --domain=live.example.com --region=<region>
```

This tells Cloud Run to answer at `live.example.com` (use your own address) with the `live-server` service. `beta` is there because the feature is in Preview. The first time you use a `beta` command, `gcloud` may ask to install its beta commands **(unsure of the exact wording)**: type `y` and press **Enter**.

It prints the DNS record to add, which for a subdomain is a **CNAME** pointing to `ghs.googlehosted.com`.
- **An error saying the domain isn't verified:** **8.1** was done with a different Google account from the one `gcloud` uses. Check with `gcloud config list` (**Section 10**).
- **The window:** keep it open for **8.4**, or close it once you've noted the record and open a new one then.

### 8.3 Add the record in Cloudflare
**Switch back to Cloudflare** (at dash.cloudflare.com), and go to **DNS** > **Records** > **Add record**. If you closed its tab, press **Ctrl+T**, type `dash.cloudflare.com` in the address bar, press **Enter**, and click your domain's name.

| Field | Value |
|---|---|
| **Type** | CNAME |
| **Name** | `live` (the part before your domain) |
| **Target** | `ghs.googlehosted.com` |
| **Proxy status** | **DNS only** (grey cloud) |

Save it, as in **8.1**.

**Keep it on DNS only.** With the orange cloud on, traffic goes to Cloudflare instead of Google, and Google can't issue the certificate. If your domain has **CAA** records, which limit who can issue certificates for it, they must allow both `pki.goog` and `letsencrypt.org`.

### 8.4 Wait for the certificate
Google issues the HTTPS certificate by itself. Google says it usually takes about 15 minutes but can take up to 24 hours. An hour isn't unusual.

Until it's ready, every HTTPS test fails with an error like **Client network socket disconnected before secure TLS connection was established**. That's normal.

To know when it's ready, try the address every 2 minutes until it answers, back in PowerShell:
```powershell
do {
  Start-Sleep -Seconds 120
  $answer = curl.exe -s https://live.example.com/
} until ($answer -eq "ok")
"The certificate is ready"
```

- `do { ... } until (...)` repeats the lines inside the braces until the test after `until` is true.
- `Start-Sleep -Seconds 120` waits 2 minutes.
- `curl.exe -s https://live.example.com/` fetches your address quietly (`-s` hides progress and errors), and `$answer` keeps what came back.
- `until ($answer -eq "ok")` stops once the server answers `ok`.
- The last line prints **The certificate is ready**.
- **The window:** nothing is printed while it waits, which can be an hour. Keep the window open; closing it, or pressing **Ctrl+C**, just stops the checking, and the certificate still arrives.

You can also check the mapping's status, looking for **Ready** and **CertificateProvisioned** to say **True**:
```powershell
gcloud beta run domain-mappings describe --domain=live.example.com --region=<region>
```
This prints the mapping's details, with its conditions near the end. Run it in another PowerShell window while the loop waits.

Then, in PowerShell in the server's folder, test the WebSocket on your own address. To open PowerShell there: in File Explorer, open the server's folder, click in the address bar at the top, type `powershell`, and press **Enter**.
```powershell
$env:ACCESS_KEY = gcloud secrets versions access latest --secret=ACCESS_KEY
node client.js wss://live.example.com
Remove-Item Env:ACCESS_KEY
```
These are the same lines as the test in **Section 7**, step 4, with your own address.
- **Went well:** **Server said: welcome**, then **Closed with code 1000**.
- **The window:** after the last line, it's safe to close. If the test stopped before `Remove-Item` ran, the key is still in this window, so **close it** straight away.

---

## 9. Set a Budget Alert

1. **Switch to the Google Cloud console** (a website, at console.cloud.google.com), and open **Billing**, then **Budgets & caps**. The menu says "caps", not "alerts". To get there: open your web browser, click in the address bar at the top, type `console.cloud.google.com`, and press **Enter**. Sign in, and check the picture at the top right is the account that owns the project (**Section 10**). Then find **Billing** in the menu at the top left **(unsure where it sits in the menu)**.
2. Open your project's budget, or create one. In the list, look for the budget with your project's name in its name or scope.
3. Set its **scope** to **All services**, so Cloud Run is included.
4. Under the thresholds, add small amounts, such as **$1** and **$5**, beside the usual 50%, 90% and 100%. A small server should cost little, so an alert at $1 tells you early if something keeps running.
5. Save it. Alerts email the billing account's administrators.

The Firebase console can also make budgets named **Generated spend cap**. They appear in the **Budgets & caps** list, but not inside an individual budget's page.

A budget alert only tells you; it doesn't stop the spending. To limit how many copies of the server can run at once, add `--max-instances=2`, or another small number, when you deploy.

---

## 10. Two Google Accounts
If you have a personal and a business Google account, a project made under one can seem to vanish under the other, even after you've given the second account Owner access.

- **Open the project by its address:** `https://console.cloud.google.com/home/dashboard?project=<project-id>`. Click in your browser's address bar, type it with your project's ID, and press **Enter**.
- **In the Google Cloud console's project picker,** switch to the **All** tab, or search for the project's ID.
- **Check the picture at the top right.** The console often stays on whichever account you signed in with last.
- **Check from the command line** (PowerShell), which shows whether the account really has access:
  ```powershell
  gcloud auth list
  gcloud config set account <the account you want>
  gcloud projects describe <project-id>
  ```
  To open PowerShell, press the **Windows key**, type `powershell`, and press **Enter**.
  - `gcloud auth list` lists the Google accounts signed in on this PC. A `*` marks the one in use.
  - `gcloud config set account <the account you want>` switches to another of them: type its email address. To add one that isn't listed, run `gcloud auth login` and choose it in the browser.
  - `gcloud projects describe <project-id>` shows the project's details if this account can see it. An error saying permission is denied, or that the project isn't found, means it can't.
  - **The window** can be closed afterwards. The account choice stays set.
- **Domain verification doesn't carry over** between accounts (**Section 8.1**).

---

## 11. Troubleshooting

| What you see | Why | What to do |
|---|---|---|
| **The '<' operator is reserved for future use** | A placeholder like `<project-id>` was typed as it is | Type the real value, without the angle brackets |
| `gcloud` says **unrecognized arguments**, from a script or a folder with a space in its name | `gcloud` on Windows can split a path at a space | Work from a folder with no spaces in its path (**Section 5**) |
| The project **isn't in the console's project list** | The console is signed in to your other Google account | See **Section 10** |
| A role called **Owner (legacy)** | That's the current name for the basic Owner role | It's still full access (`roles/owner`) |
| `gcloud domains list-user-verified` doesn't list a domain your website already uses | Verification is per Google account | Verify it again for this account (**Section 8.1**) |
| **Client network socket disconnected before secure TLS connection was established** | The certificate isn't issued yet | Wait. It usually takes 15 minutes to an hour (**Section 8.4**) |
| The certificate is **still pending after a few hours** | The CNAME is proxied (orange cloud), or a CAA record blocks Google | Set the record to **DNS only**, and allow `pki.goog` and `letsencrypt.org` in CAA records (**Section 8.3**) |
| `/healthz` returns Google's own **404** page | Cloud Run reserves some paths ending in `z` | Use `/` or another path (**Section 5**) |
| A refused WebSocket gets a **502** error | The server closed it straight after it opened | Wait about a second before closing (**Section 5**) |
| Connections **drop after 5 minutes** | The request timeout is still the default | Deploy with `--timeout=3600`, and make apps reconnect (**Section 7**) |
| The server can't read the secret, **Permission denied** on `ACCESS_KEY` | Its service account doesn't have **Secret Manager Secret Accessor** | Grant it (**Section 6**, step 4), then deploy again |
| `apphosting.yaml` appeared on your **Desktop** or another odd folder | `firebase apphosting:secrets:set` wrote it into the current folder | Delete it, and answer **No** to that question next time (**Section 6**) |
| A key **appeared in a screenshot or chat** | It was printed to the screen | Make a new version, deploy, and destroy the old one (**Section 6**) |
| **No budget emails** came, or the budget doesn't cover Cloud Run | The budget's scope is limited | Set the scope to **All services** (**Section 9**) |

---

## 12. Sources

**Cloud Run**
- [Using WebSockets](https://cloud.google.com/run/docs/triggering/websockets)
- [Request timeout](https://cloud.google.com/run/docs/configuring/request-timeout)
- [Map custom domains (regions, certificates, CAA records)](https://cloud.google.com/run/docs/mapping-custom-domains)
- [Known issues (reserved paths)](https://cloud.google.com/run/docs/known-issues)
- [Container runtime contract (the PORT variable)](https://cloud.google.com/run/docs/container-contract)
- [Allowing public access](https://cloud.google.com/run/docs/authenticating/public)
- [Configure secrets for services](https://cloud.google.com/run/docs/configuring/services/secrets)
- [Cloud Run pricing](https://cloud.google.com/run/pricing)

**Building, secrets and billing**
- [Install the Google Cloud CLI](https://cloud.google.com/sdk/docs/install)
- [Build container images with Cloud Build](https://cloud.google.com/build/docs/building/build-containers)
- [Create a secret (Secret Manager quickstart)](https://cloud.google.com/secret-manager/docs/create-secret-quickstart)
- [Create, edit, or delete budgets and budget alerts](https://cloud.google.com/billing/docs/how-to/budgets)
- [Configure App Hosting (secrets)](https://firebase.google.com/docs/app-hosting/configure)

**The example server**
- [ws, a Node.js WebSocket library](https://github.com/websockets/ws)

<!-- guide:end -->

## ☕ Support the Project

If you find this project helpful and want to support further development by Fulllion Creative Works, consider leaving a tip!

* [Donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=LCDZX75HR4CLC)
* [Support on Ko-fi](https://ko-fi.com/fulllion)

---
© 2026 Fulllion Creative Works. All rights reserved.
