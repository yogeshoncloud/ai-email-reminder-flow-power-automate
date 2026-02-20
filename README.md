# 📧 AI Email Reminder Flow (Power Automate + AI Builder)

An intelligent Power Automate solution that automatically identifies emails that need a response and sends reminders only when no reply is received.

---

## 🚀 Key Features

- 🤖 AI detects if an email needs a response
- 🔍 Automatically checks for replies
- ⏰ Sends scheduled reminders
- 📬 Works on Sent Items
- ❌ Avoids duplicate follow-ups
- ⚙️ Fully automated

---

## 🧠 How It Works

1. Fetch sent emails
2. AI classifies them:
   - Needs Response
   - No Response Needed
3. Search inbox for replies
4. If no reply → send reminder email

---

## 🏗 Flow Architecture

Recurrence Trigger (Daily 9 AM)
↓
Get Sent Emails
↓
Apply to Each
↓
AI Classify
↓
Switch (Needs Response)
↓
Check Inbox for Reply
↓
Condition: Reply Count = 0
↓
Send Reminder


---

## 🛠 Tech Stack

- Microsoft Power Automate
- AI Builder
- Office 365 Outlook

---

## 📦 Import Instructions

1. Download **flow-package.zip**
2. Go to Power Automate → Import
3. Configure connections
4. Turn ON the flow

---

## 🎯 Use Cases

- Sales follow-ups
- Approval reminders
- Client communication tracking
- Task follow-ups
- Vendor response monitoring

---

## 🧪 Testing

- Send a test email
- Do not reply
- Run the flow manually
- Reminder will be triggered

---

## 📈 Business Value

✅ No manual tracking  
✅ No missed follow-ups  
✅ Increased productivity  
✅ Smart email management  

---

## 🔮 Future Enhancements

- Escalation reminders
- Teams notifications
- Response time analytics
- Dashboard integration

---

## 👤 Author

**Your Name**

If you found this useful, give it a ⭐ on GitHub!
