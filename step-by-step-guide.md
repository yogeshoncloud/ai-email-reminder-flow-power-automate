# ⚙️ Step-by-Step Implementation Guide

## Step 1 — Create Recurrence Trigger
- Run: Every 1 day
- Time: 9:00 AM

---

## Step 2 — Get Sent Emails
Action: Get emails (V3)  
Folder: Sent Items  
Top: 50  
Order by: sentDateTime desc

---

## Step 3 — Apply to Each
Input: Value from Get emails

---

## Step 4 — AI Classification
Action: Run a prompt (AI Builder)

Categories:
- Needs Response
- No Response Needed

Input:
Body Preview

---

## Step 5 — Add Switch
Condition:
AI Output Text

Case:
Needs Response

---

## Step 6 — Check Inbox for Reply
Action: Get emails (V3)

Folder: Inbox  
Top: 50  
Subject Filter:
Re: Original Subject

---

## Step 7 — Add Condition

Expression:

length(outputs('Get_emails_(V3)_2')?['body/value'])

If equal to:

0

---

## Step 8 — Send Reminder

To: Original Recipient  
Subject:

Reminder: Original Subject

Body:

This is a gentle reminder regarding my previous email.
