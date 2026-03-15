# OpenCode for CBPS: Proposal Writing Setup Guide

## A Guide for Centre for Budget and Policy Studies Researchers

---

## What is This?

This is an AI-powered proposal writing assistant built specifically for CBPS. It helps you:

- Draft grant proposals for funders like Ford Foundation, UNICEF, World Bank, Spencer Foundation
- Research education policy topics
- Clean and analyze survey data
- Edit and polish publications

It runs locally on your computer and uses your own AI subscription (ChatGPT, Claude, etc.)

---

## Prerequisites

Before you begin, you need:

1. **A computer** (Windows, Mac, or Linux)
2. **ChatGPT subscription** (or OpenAI API key) - You already have this!
3. **About 30 minutes** for initial setup

---

## Step 1: Install OpenCode

### Option A: Windows (Recommended)

1. Open Command Prompt or PowerShell
2. Run this command:
```
winget install opencode
```
Or download from: https://opencode.ai/download

### Option B: Mac

Open Terminal and run:
```bash
brew install opencode
```

### Option C: Manual Download

1. Go to https://opencode.ai/download
2. Download the version for your operating system
3. Install the application

---

## Step 2: Get the CBPS Setup Files

The CBPS proposal system is located at:

```
C:\Users\Kamal\opencode-cbps
```

**Copy this entire folder** to your own computer. You can:
- Use a USB drive
- Email it to yourself
- Use Google Drive/Dropbox

---

## Step 3: Connect Your ChatGPT

1. Open the `opencode-cbps` folder
2. Edit `opencode.json` in any text editor (Notepad, VS Code)
3. Find this line:
   ```json
   "apiKey": "YOUR_OPENAI_API_KEY",
   ```
4. Replace with your actual API key

**To get an API key:**
1. Go to https://platform.openai.com/api-keys
2. Log in to your ChatGPT account
3. Click "Create new secret key"
4. Copy the key (it looks like: `sk-xxxxxxxxxxxxxxxx`)
5. Paste it into the config file

---

## Step 4: Start Using It

### Open the terminal

Navigate to the CBPS folder:
```bash
cd opencode-cbps
```

### Launch OpenCode
```bash
opencode
```

You'll see a welcome screen. Now you're ready to ask for help!

---

## How to Use the Agents

Once OpenCode is running, you can type commands to get help. Here are the main agents available:

### 1. Proposal Writer
**Use for:** Drafting new grant proposals

```
@proposal-writer help me write a proposal for UNICEF on early childhood education
```

**What it knows:**
- Ford Foundation, UNICEF, World Bank requirements
- CBPS expertise and track record
- Budget templates
- Proposal structure

### 2. Research Assistant
**Use for:** Literature reviews, policy research

```
@research-assistant find recent studies on foundational learning in India
```

**What it knows:**
- Indian education policy (NEP, RTE, SDG-4)
- Key data sources (UDISE+, ASER, NCERT)
- Academic research methods

### 3. Data Cleaner
**Use for:** Cleaning survey data, Excel files

```
@data-cleaner help me clean this Excel file with missing values
```

**What it knows:**
- Excel/CSV processing
- Survey data cleaning
- Data validation

### 4. Editor
**Use for:** Proofreading publications, reports

```
@editor review this policy brief for CBPS
```

**What it knows:**
- CBPS style guide
- Indian English spelling
- Citation formats

---

## Example Commands to Try

### "Write a concept note"
```
@proposal-writer draft a 2-page concept note for Ford Foundation on girls' education in Rajasthan
```

### "Find background research"
```
@research-assistant what are the key challenges in implementing FLN mission in India?
```

### "Clean data"
```
@data-cleaner I have a survey Excel file with 500 rows. Some cells are empty and some have inconsistent spellings. Help me clean it.
```

### "Edit a document"
```
@editor this is a draft of a policy brief. Please check for clarity, grammar, and CBPS style.
```

---

## Tips for Best Results

### Be Specific
- ❌ "Help me with education"
- ✅ "Help me write a proposal for Ford Foundation on improving reading outcomes in Karnataka primary schools"

### Provide Context
- Mention the funder (Ford, UNICEF, World Bank, etc.)
- State the specific topic and geography
- Note any deadlines

### Iterate
- Start with a draft
- Ask for revisions
- Build on each response

---

## Common Tasks

### Task: Write a New Proposal

1. Tell the agent:
   - Which funder?
   - What topic?
   - Which states/regions?
   - Budget range?

2. Agent will ask clarifying questions

3. Review the draft

4. Ask for edits as needed

### Task: Research a Topic

1. Tell the agent what you want to learn
2. It will search and summarize
3. Ask for more detail on specific areas

### Task: Clean Data

1. Tell the agent about your file
2. Explain what cleaning is needed
3. The agent will write Python/code to help

---

## Troubleshooting

### "Command not found"
Make sure you ran `cd opencode-cbps` first

### "API key not working"
Check that you pasted the key correctly in opencode.json (no extra spaces)

### "It's not responding"
Press `Ctrl+C` to stop, then try again

### Need help during use?
Just describe what you need in plain language!

---

## File Locations

All CBPS files are organized as:

```
opencode-cbps/
├── opencode.json           ← Your config (with API key)
├── README.md              ← Setup guide
├── proposals/             ← Saved proposals
│   └── spencer-foundation-2026/
├── knowledge/             ← Reference materials
│   ├── education/        ← Education policy info
│   └── funders/          ← Funder guides
└── .opencode/prompts/    ← Agent instructions
```

---

## Next Steps

1. Copy the `opencode-cbps` folder to your computer
2. Add your API key to opencode.json
3. Try running `opencode` and test with:
   ```
   @proposal-writer hello
   ```

---

## Need Help?

- **OpenCode docs**: https://opencode.ai/docs
- **CBPS setup questions**: Contact the person who shared this with you
- **While using**: Just describe what you need!

---

**Remember:** The AI is a helper, not a replacement. Your expertise in education policy is what makes CBPS proposals strong. The AI helps you write faster and more consistently.

Good luck!

---

*Setup guide prepared for CBPS researchers*
*Version 1.0 - March 2026*
