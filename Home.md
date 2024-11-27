# Welcome to the DiscordBot Wiki!

---

## FEATURES
- Responds to commands from corresponding messages.
- Logs the commands in the console for debugging purposes.
- This bot is currently running on Replit: [https://replit.com/](https://replit.com/)

---

## COMMANDS

### 1. `$cat_spin`
- Sends a spinning cat GIF.
- Says "This cat spins."

### 2. `$cat_huh`
- Sends a "huh" cat GIF.

---

## SETUP

### Step 1: Prepare Your Development Environment
- Navigate to [Replit](https://replit.com/).
- Clone this repository or upload the bot script.

### Step 2: Add GIFs
- Ensure the following GIF files are uploaded to your Replit project:
  - `spinningcat.gif`: A spinning cat GIF.
  - `huhcat.gif`: A "huh" reaction cat GIF.

### Step 3: Configure Environment Variables
- Go to the **Secrets** tab in Replit (🔒 icon).
- Add your bot token as an environment variable:
  - **Key**: `TOKEN`
  - **Value**: Your Discord bot token.

### Step 4: Install Dependencies
Run the following command in the Replit shell to install the required library:

```bash
pip install discord.py
/replit.com/ and run