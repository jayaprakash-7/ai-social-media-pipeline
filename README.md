# 🚀 Social Media Content Pipeline

An AI-powered social media content automation system built using **Make.com, Anthropic Claude, Telegram Bot, Google Sheets, and Google Calendar**.

The project automates social media content generation, draft management, approval, rejection, regeneration, and scheduling through a simple Telegram-based workflow.

## 📌 Project Overview

Creating social media content for multiple platforms requires time, creativity, and consistent effort.

This project simplifies that process by using Anthropic Claude to generate platform-specific content and Make.com to automate the entire workflow.

Users can submit a content idea through Telegram, receive AI-generated drafts, review them, and choose whether to approve, reject, or regenerate the content.

Approved content is scheduled through Google Calendar, while Google Sheets maintains the content records.

## 🎯 Key Features

- **AI Content Generation:** Generate social media content using Anthropic Claude.
- **Multi-Platform Drafts:** Create content for LinkedIn, Twitter/X, and Instagram.
- **Telegram Integration:** Submit content ideas and receive generated drafts through Telegram.
- **Content Approval:** Approve or reject generated content directly through Telegram.
- **Content Regeneration:** Improve existing drafts using additional instructions.
- **Google Sheets Integration:** Store and update content records.
- **Google Calendar Scheduling:** Schedule approved content using calendar events.
- **Automated Workflow:** Connect all services using Make.com.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Make.com | Workflow automation |
| Anthropic Claude | AI content generation |
| Telegram Bot | User interaction |
| Google Sheets | Content storage |
| Google Calendar | Content scheduling |
| JSON | Structured AI response processing |

## 🏗️ System Architecture

```text
              USER
                |
                v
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
          APPROVAL ROUTER
          /      |       \
         /       |        \
        v        v         v
     APPROVE   REJECT   REGENERATE
        |        |         |
        v        v         v
     UPDATE   UPDATE    CLAUDE AI
     SHEETS   SHEETS       |
        |        |         v
        v        v      UPDATE ROW
     GOOGLE   TELEGRAM     |
    CALENDAR  CONFIRM     v
        |              TELEGRAM
        v              NEW DRAFTS
     TELEGRAM
    CONFIRMATION
```

*Note: This represents the logical workflow. In Make.com, a new Telegram message starts a new trigger execution. The decision-processing architecture must be configured to receive that message correctly.*

## ⚙️ How It Works

### 1. Submit a Content Idea

The user sends a content brief through Telegram.

Example:

```text
IDEA: Productivity tips for small business owners

AUDIENCE: Small business owners

TONE: Professional and engaging
```

### 2. Generate Social Media Drafts

Anthropic Claude processes the content brief and generates three platform-specific drafts:

- LinkedIn post
- Twitter/X thread
- Instagram caption

### 3. Parse and Store Drafts

The generated response is processed into structured JSON.

Google Sheets stores the content details, including:

- Brief ID
- Content idea
- Target audience
- Brand tone
- LinkedIn draft
- Twitter/X thread
- Instagram caption
- Approval status
- Creation date

Each content idea is stored as one record.

### 4. Send Drafts Through Telegram

The generated drafts are sent to the user's Telegram chat.

The user receives three options:

```text
APPROVE BR001

REJECT BR001

REGENERATE BR001 Make it shorter and more engaging.
```

### 5. Approval Process

**APPROVE**

- Update the existing Google Sheets record.
- Change the status to APPROVED.
- Create a Google Calendar event.
- Send an approval confirmation through Telegram.

**REJECT**

- Update the existing Google Sheets record.
- Change the status to REJECTED.
- Send a rejection confirmation through Telegram.

**REGENERATE**

- Retrieve the original content brief.
- Send previous drafts and revision instructions to Claude.
- Generate improved drafts.
- Update the same Google Sheets record.
- Send the revised drafts through Telegram.

The regeneration process can be repeated until the user approves or rejects the content.

## 📊 Google Sheets Structure

The project uses Google Sheets as its persistent storage.

| Column | Description |
|---|---|
| Brief_ID | Unique content identifier |
| Chat_ID | Telegram chat identifier |
| Content_Idea | Original content idea |
| Target_Audience | Intended audience |
| Brand_Tone | Preferred writing tone |
| LinkedIn_Draft | Generated LinkedIn content |
| Twitter_Thread | Generated Twitter/X content |
| Instagram_Caption | Generated Instagram content |
| Approval_Status | PENDING / APPROVED / REJECTED |
| Created_At | Record creation timestamp |
| Scheduled_Date | Planned scheduling date |

Regeneration updates the existing record instead of creating a new content record.

## 🔄 Workflow Components

| Module | Responsibility |
|---|---|
| Telegram – Watch Updates | Receive user messages |
| Anthropic Claude | Generate and regenerate drafts |
| JSON – Parse JSON | Extract structured content |
| Google Sheets – Add a Row | Store new drafts |
| Google Sheets – Search Rows | Retrieve existing drafts |
| Google Sheets – Update a Row | Update approval and draft details |
| Make.com Router | Route approval decisions |
| Google Calendar – Create Event | Schedule approved content |
| Telegram – Send Message | Deliver drafts and confirmations |

## 🔑 Configuration Requirements

Before running the automation, configure:

1. Telegram Bot connection.
2. Anthropic Claude connection.
3. Google Sheets connection.
4. Google Calendar connection.
5. Claude generation and regeneration prompts.
6. JSON parsing structure.
7. Google Sheets field mappings.
8. Telegram Chat ID mappings.
9. Approval Router filters.
10. Google Calendar event details.

## 📁 Project Structure

```text
Social-Media-Content-Pipeline/
│
├── README.md
│
├── workflow/
│   ├── social-media-content-pipeline.json
│   └── workflow-screenshots/
│
├── prompts/
│   ├── generate-drafts.md
│   └── regenerate-drafts.md
│
└── documentation/
    └── system-architecture.md
```

*Suggested repository structure. Export and add your actual Make.com blueprint and documentation files when available. Never upload API keys, bot tokens, or credentials.*

## 🔒 Security Considerations

- Keep Telegram Bot tokens private.
- Never commit Anthropic API credentials.
- Protect Google account credentials.
- Use environment or platform-managed credential storage.
- Avoid publishing private user content or chat identifiers.

## 🚀 Future Enhancements

- Support additional social media platforms.
- Add scheduled publishing integrations.
- Introduce content performance analytics.
- Add multilingual content generation.
- Generate platform-specific hashtags automatically.
- Build a content performance dashboard.

## 🎓 Project Objective

The main objective of this project is to demonstrate how AI-powered content generation and no-code workflow automation can simplify social media content management.

It combines AI, messaging platforms, cloud-based spreadsheets, and calendar automation into one integrated workflow.

## 👨‍💻 Project Information

**Project Name:** Social Media Content Pipeline

**Category:** AI Automation / Workflow Automation

**Automation Platform:** Make.com

**AI Provider:** Anthropic Claude

**Integrations:** Telegram, Google Sheets, Google Calendar

**Project Status:** Development and configuration

---

⭐ If you find this project useful, consider giving the repository a star.
