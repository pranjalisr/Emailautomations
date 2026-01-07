
# 📧 AI Email Automation for Customer Booking (n8n + OpenAI)

This project is an **n8n workflow** that automates **customer booking emails** using **OpenAI**.
It generates **smart, personalized, and context-aware emails** for booking confirmations, reminders, cancellations, and follow-ups—without writing backend code.

---

## 🚀 What This Workflow Does

✅ Listens for booking events
✅ Sends booking details to OpenAI
✅ Generates human-like email content
✅ Automatically sends emails to customers

All done visually using **n8n nodes**.

---

## 🧩 Workflow Overview

```
Webhook / Trigger
        ↓
Format Booking Data
        ↓
OpenAI (Generate Email)
        ↓
Email Node (Send Email)
```

---

## 🔧 Nodes Used

* **Trigger**

  * Webhook / Google Sheets / CRM / Booking App
* **Set / Function**

  * Format booking data into a clean prompt
* **OpenAI**

  * Generates subject + email body
* **Email**

  * SMTP / Gmail / SendGrid / SES

---

## 🧠 Supported Email Types

* 📩 Booking confirmation
* ⏰ Appointment reminder
* ❌ Cancellation notice
* 🔁 Reschedule update
* ⭐ Feedback / follow-up email

The email tone adapts automatically based on booking status.

---

## 📥 Input Data (Example)

The workflow expects booking data like:

```json
{
  "customerName": "John Doe",
  "email": "john@example.com",
  "service": "Haircut",
  "date": "15 Feb 2026",
  "time": "3:00 PM",
  "status": "confirmed"
}
```

---

## 🧪 OpenAI Prompt Example (inside n8n)

```text
Write a professional and friendly booking confirmation email.

Customer Name: {{$json.customerName}}
Service: {{$json.service}}
Date: {{$json.date}}
Time: {{$json.time}}
Tone: Friendly
```

---

## ✉️ Example AI Output

**Subject:** Your Booking Is Confirmed 🎉

**Email Body:**
Hello John,

Your **haircut appointment** has been successfully booked for **15 Feb 2026 at 3:00 PM**.
We look forward to seeing you!

If you need to reschedule or have questions, feel free to reply to this email.

Best regards,
Team Support

---

## 🔐 Required Credentials (n8n)

### OpenAI

* API Key

### Email (Any One)

* SMTP
* Gmail
* SendGrid
* AWS SES

---

## 🌱 Environment Variables (Optional)

If running n8n via Docker:

```env
OPENAI_API_KEY=your_openai_api_key
N8N_BASIC_AUTH_ACTIVE=true
```

---

## 📦 Setup Instructions

### 1️⃣ Import Workflow

* Download the workflow JSON
* In n8n → **Import workflow**
* Paste or upload JSON

### 2️⃣ Configure Credentials

* Add OpenAI credentials
* Add Email credentials

### 3️⃣ Activate Workflow

* Enable the workflow
* Trigger via webhook or booking source

---

## 🔗 Trigger Options

You can trigger this workflow using:

* Booking website webhook
* Google Sheets (new row)
* Airtable
* Calendly
* CRM tools
* Manual trigger (testing)

---

## 🧠 Customization Ideas

* Add **conditional logic** for different email types
* Generate **HTML emails**
* Add **WhatsApp / SMS** notifications
* Multilingual email generation
* Store sent emails in Google Sheets or DB

---

## 🏆 Use Cases

* Event registrations


## 📄 License

MIT License © 2026

---

