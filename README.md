# 🤖 AI Agent for Project Management & Meetings

Automatically convert meeting transcripts into actionable tasks. AI listens to Fireflies recordings, extracts action items, creates tasks in Airtable, notifies participants, and schedules follow-up calls.

---

## 🎯 Overview

This n8n workflow automates meeting follow-up:
1. Meeting completes on Fireflies
2. AI extracts action items from transcript
3. Tasks automatically created in Airtable
4. Participants notified via email
5. Follow-up calls scheduled on Google Calendar

---

## ⚙️ How It Works

**Scenario 1: AI Agent Processing**
- Fireflies webhook triggers workflow
- Get meeting transcript via Fireflies API
- AI Agent (GPT-4O) analyzes transcript
- AI extracts tasks, participants, and meeting details
- Creates tasks in Airtable
- Sends notifications to participants
- Schedules calls on Google Calendar

**Scenario 2: Task Creation**
- Execute workflow trigger splits tasks
- Each task created in Airtable database
- Stores: Name, Description, Priority, Due Date, Project

---

## 🔧 Features

✅ **Automatic Task Extraction** - AI finds action items  
✅ **Airtable Integration** - Tasks stored in database  
✅ **Email Notifications** - Participants get updates  
✅ **Google Calendar** - Auto-schedule follow-ups  
✅ **Fireflies Webhook** - Trigger on meeting end  
✅ **GPT-4O Powered** - Advanced AI analysis  

---

## 🚀 Setup

### Requirements
- n8n account
- Fireflies.ai account
- Airtable workspace
- OpenAI API key
- Gmail account
- Google Calendar

### Configuration Steps

1. **Import workflow** into n8n
2. **Add Fireflies API key** in "Get Meeting Content" node
3. **Connect OpenAI** with GPT-4O model
4. **Configure Airtable** base and table
5. **Add Gmail** credentials for notifications
6. **Connect Google Calendar** for scheduling
7. **Enable webhook** in Fireflies settings
8. **Replace email/calendar IDs** with your own

---

## 📊 Airtable Structure

Tasks table fields:
- **Name** - Task title
- **Description** - Detailed info
- **Priority** - Low, Medium, Urgent
- **Due Date** - Task deadline
- **Project** - Associated project

---

## 💡 Use Cases

- **Agency Teams** - Manage client deliverables
- **Project Managers** - Track meeting action items
- **Sales Teams** - Follow up on client calls
- **Development** - Create tickets from meetings

---

## 🔐 Credentials Needed

- Fireflies API key
- OpenAI API key
- Airtable Personal Access Token
- Gmail OAuth2
- Google Calendar OAuth2

---

## 📝 Author

**Furqan** | AI Engineer  
Saylani Mass IT Training (SMIT)

---

## 📄 License

MIT License

---

**Start automating your meetings!** 🚀
