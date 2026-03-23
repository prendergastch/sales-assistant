# LinkedIn MCP Setup Guide for Claude Desktop
## Mac Version | For Sales Teams

---

## What this gives you

Once set up, Claude Desktop can search LinkedIn profiles and company data directly from a chat window. Ask it to find contacts by title and company, pull profile details, or research accounts — all without opening LinkedIn manually.

---

## What you need before starting

- A Claude account (claude.ai)
- Claude Desktop app installed on your Mac
- A LinkedIn account (Sales Navigator recommended for lead search)

That is it. No technical experience required.

---

## Step 1 — Download and install Claude Desktop

Go to **claude.ai/download** and download the Mac version. Open the downloaded file and drag Claude into your Applications folder.

This is the desktop app — it is different from the Claude website you may already use. MCP tools only work in the desktop app.

---

## Step 2 — Install Node.js

Go to **nodejs.org** and click the green **LTS** download button. Open the downloaded file and click through the installer — just click Continue and Agree on every screen. No choices needed.

Once installed you will not need to open or interact with Node.js again. It just needs to be on your machine.

---

## Step 3 — Open Terminal

Press **Cmd + Space** to open Spotlight. Type **Terminal** and press Enter. A window with a blinking cursor will open. This is where you will paste the commands below.

Each command does one specific thing. Copy and paste them exactly as written.

---

## Step 4 — Install uv (a package manager)

Paste this into Terminal and press Enter:

```
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Wait for it to finish. When you see a new cursor line, **close Terminal completely and reopen it**. This step is important — closing and reopening makes the new tool available.

---

## Step 5 — Install the browser component

Paste this into Terminal and press Enter:

```
uvx patchright install chromium
```

This takes about 2 minutes. Wait until you see a new cursor line before moving on.

---

## Step 6 — Log into LinkedIn

Paste this into Terminal and press Enter:

```
uvx linkedin-scraper-mcp --login
```

A browser window will open automatically. Log into LinkedIn as you normally would. Once you are logged in the browser will close on its own. Your session is saved — you will not need to do this again unless LinkedIn logs you out.

---

## Step 7 — Find your uvx path (save this)

Paste this into Terminal and press Enter:

```
which uvx
```

It will print a file path — something like `/Users/yourname/.local/bin/uvx`

Copy that entire path and save it in Notes. You will need it in the next step.

---

## Step 8 — Write the config file

Paste this entire block into Terminal, replacing `YOUR_UVX_PATH` with the path you just copied in Step 7. Then press Enter.

```
cat > ~/Library/Application\ Support/Claude/claude_desktop_config.json << 'EOF'
{
  "mcpServers": {
    "linkedin": {
      "command": "/Users/chrisprendergast/.local/bin/uvx",
      "args": ["linkedin-scraper-mcp"]
    }
  }
}
EOF
```

For example if your path was `/Users/janedoe/.local/bin/uvx` the command line would read:

```
      "command": "/Users/janedoe/.local/bin/uvx",
```

---

## Step 9 — Verify the config saved correctly

Paste this into Terminal and press Enter:

```
cat ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

It should print back exactly what you entered in Step 8 with your path in place. If it looks right, move on.

---

## Step 10 — Restart Claude Desktop and confirm

1. Fully quit Claude Desktop — press **Cmd + Q** (do not just close the window)
2. Reopen Claude Desktop from your Applications folder
3. Log in with your Claude account
4. Click the **+** button at the bottom left of the chat input bar
5. Click **Connectors**
6. You should see **linkedin** with a blue toggle — that means it is connected

---

## Step 11 — Test it

Type this into a new chat:

```
Find VP Engineering contacts at BMO Financial Group on LinkedIn
```

If it returns names, titles, and LinkedIn profile links — you are fully set up.

---

## Troubleshooting

**uvx command not found after Step 4**
Close Terminal completely and reopen it, then try the command again.

**Browser did not open in Step 6**
Make sure Step 5 completed fully. Run `uvx patchright install chromium` again and wait for it to finish before retrying Step 6.

**LinkedIn connector not showing in Step 10**
The config file path may be wrong. Go back to Step 9 and verify the file contents look correct. Make sure you fully quit and restarted Claude Desktop with Cmd + Q.

**LinkedIn logs you out after a few weeks**
This is normal. Just run `uvx linkedin-scraper-mcp --login` again in Terminal, log in when the browser opens, and you are back up. Set a monthly calendar reminder to stay ahead of it.

---

## What you can ask Claude once connected

- "Find VP Engineering contacts at [company]"
- "Get me the LinkedIn profile for [name] at [company]"
- "Search for Platform Engineering leaders at Canadian banks"
- "Find Director level security contacts at [company]"
- "Get the company profile for [company name]"

---

## Important notes on usage

LinkedIn has rate limits and monitors for unusual activity. To keep your account safe:

- Do not run more than 20 to 30 profile lookups in a single session
- Space out searches — do not fire 10 requests in 2 minutes
- Use this for research only — never automate sending messages
- Always review and send outreach messages manually

---

*Created for internal team use. Do not share externally.*
