# Social Media Content Pipeline

An AI-powered social media content automation project built using Make.com, Anthropic Claude, Telegram Bot, Google Sheets, and Google Calendar.

The system automates social media content generation, draft review, approval, rejection, regeneration, and scheduling.

## 1. What Does This Project Do?

Managing content across multiple social media platforms requires time and effort.

This project simplifies the process by allowing users to submit a content idea through Telegram. Anthropic Claude generates platform-specific drafts, which are sent back to the user for review.

The user can approve, reject, or request revisions. Approved content is recorded and scheduled using Google Calendar.

### Key Features

- Generate LinkedIn posts, Twitter/X threads, and Instagram captions.
- AI-powered content generation using Anthropic Claude.
- Submit content ideas through Telegram.
- Review and approve generated drafts.
- Regenerate content using custom revision instructions.
- Store content records in Google Sheets.
- Schedule approved content in Google Calendar.
- Automate the complete workflow using Make.com.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Make.com | Workflow automation |
| Anthropic Claude | AI content generation |
| Telegram Bot | User interaction |
| Google Sheets | Content storage |
| Google Calendar | Content scheduling |
| JSON | Structured AI response processing |

## 3. AI Model Used and Why

**AI Provider:** Anthropic

**AI Model:** Claude (the specific model version selected in the Make.com Anthropic module).

### Why Anthropic Claude?

Claude is used because it can:
- Understand natural-language content instructions.
- Generate structured, platform-specific content.
- Adapt writing tone to different target audiences.
- Follow revision instructions.
- Return structured JSON responses for automation.

The same Claude provider is used for both initial content generation and regeneration.

No OpenAI or Gemini models are used.

> Update this section with the exact Claude model name displayed in your Make.com module before publishing the repository.

## 4. System Architecture

```text
             TELEGRAM BOT
                   |
                   v
           RECEIVE CONTENT IDEA
                   |
                   v
            ANTHROPIC CLAUDE
                   |
                   v
           GENERATE 3 DRAFTS
                   |
                   v
               PARSE JSON
                   |
                   v
             GOOGLE SHEETS
                   |
                   v
           SEND DRAFTS TO USER
                   |
                   v
              USER DECISION
                   |
                   v
           APPROVAL PROCESSING
              /     |      \
             /      |       \
        APPROVE   REJECT   REGENERATE
           |        |         |
           v        v         v
       UPDATE     UPDATE    CLAUDE
       SHEETS     SHEETS      |
           |        |         v
           v        v      UPDATE ROW
       GOOGLE    TELEGRAM     |
      CALENDAR   MESSAGE      v
           |              TELEGRAM
           v              NEW DRAFTS
       TELEGRAM
      CONFIRMATION
```

The diagram represents the logical business process. In the actual Make.com implementation, each incoming Telegram message starts a new trigger execution, so the decision-processing flow must correctly receive subsequent user messages.

## 5. How to Run the Project

### Prerequisites

Before starting, you need:

- A Make.com account.
- An Anthropic account with access to Claude.
- A Telegram account and bot created using BotFather.
- A Google account.
- A Google Sheets spreadsheet.
- A Google Calendar.

### Step 1: Set Up Telegram Bot

1. Open Telegram.
2. Search for BotFather.
3. Create a new bot using `/newbot`.
4. Copy the bot token securely.
5. Connect the bot to Make.com.

### Step 2: Configure Anthropic Claude

1. Create or access your Anthropic account.
2. Set up the required API access.
3. Connect Anthropic Claude to Make.com.
4. Select the Claude model.
5. Configure the content generation prompt.

### Step 3: Set Up Google Sheets

Create a spreadsheet named:

`Social Media Content Pipeline`

Create a worksheet named:

`Content Records`

Add these columns:

- Brief_ID
- Chat_ID
- Content_Idea
- Target_Audience
- Brand_Tone
- LinkedIn_Draft
- Twitter_Thread
- Instagram_Caption
- Approval_Status
- Created_At
- Scheduled_Date

### Step 4: Connect Google Calendar

1. Connect your Google account to Make.com.
2. Select the required calendar.
3. Configure the event title, date, time, and description.
4. Ensure calendar events are created only for approved content.

### Step 5: Configure Make.com Workflow

Configure the existing modules:

1. Telegram – Watch Updates
2. Anthropic Claude – Generate Drafts
3. JSON – Parse Drafts
4. Google Sheets – Add a Row
5. Telegram – Send Drafts
6. Google Sheets – Search Rows
7. Router – Approval Decision
8. Google Sheets – Update a Row
9. Google Calendar – Create an Event
10. Anthropic Claude – Regenerate Drafts
11. Telegram – Send Confirmation

Configure the incoming Telegram decision handling so that approval, rejection, and regeneration messages are processed by a new trigger execution.

### Step 6: Test the Workflow

Send a sample content brief through Telegram:

```text
IDEA: Productivity tips for small business owners

AUDIENCE: Small business owners

TONE: Professional and engaging
```

Check that:

- Claude generates all three drafts.
- JSON parsing extracts the generated content.
- Google Sheets stores the drafts.
- Telegram sends the generated drafts.

Then test:

```text
APPROVE BR001
```

```text
REJECT BR001
```

```text
REGENERATE BR001 Make it shorter and more engaging.
```

Verify that each decision performs the correct action.

### Step 7: Activate the Scenario

After successful testing and verification, activate the configured Make.com scenario or scenarios.

## 6. Environment Variables and Credentials

This project uses Make.com cloud integrations and native service connections.

**A traditional `.env` file is not required.**

Credentials are managed through Make.com connections rather than hardcoded in the workflow.

| Credential / Setting | Purpose |
|---|---|
| Telegram Bot Token | Connect Telegram Bot |
| Anthropic API Key | Authenticate Claude access |
| Google OAuth Connection | Access Google Sheets |
| Google Calendar OAuth Connection | Create calendar events |
| Claude Model Selection | Specify the AI model |

### Security Notes

- Never upload Telegram bot tokens to GitHub.
- Never publish Anthropic API keys.
- Do not share Google OAuth credentials.
- Use Make.com's secure connection management.
- Keep sensitive values out of workflow screenshots and exported files.

## 7. Google Sheets Data Management

Each content idea is stored as one record.

Example:

| Brief_ID | Content Idea | Approval Status |
|---|---|---|
| BR001 | Productivity tips | PENDING |
| BR002 | Business automation | APPROVED |
| BR003 | Digital marketing | REJECTED |

When content is regenerated, the existing record is updated instead of creating a duplicate row.

## 8. Project Workflow

### Content Generation
Telegram → Claude → JSON Parser → Google Sheets → Telegram

### Approval
Find Existing Record → Update Google Sheets → Google Calendar → Telegram Confirmation

### Rejection
Find Existing Record → Update Google Sheets → Telegram Confirmation

### Regeneration
Find Existing Record → Claude → JSON Parser → Update Existing Row → Telegram

## 9. Future Enhancements

- Automated social media publishing.
- Additional social media platform support.
- Content performance analytics.
- Multilingual content generation.
- Automated hashtag recommendations.
- Content performance dashboard.

## 10. Project Information

| Field | Details |
|---|---|
| Project Name | Social Media Content Pipeline |
| Category | AI Automation |
| Automation Platform | Make.com |
| AI Provider | Anthropic Claude |
| Messaging Platform | Telegram |
| Storage | Google Sheets |
| Scheduling | Google Calendar |
| Project Status | Development |

## Conclusion

The Social Media Content Pipeline demonstrates how AI and workflow automation can simplify social media content management.

By combining Anthropic Claude with Make.com and Google integrations, the project provides an automated process for generating, reviewing, managing, and scheduling social media content.

---

**Developed as an AI-powered workflow automation project.**
