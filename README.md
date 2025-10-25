


# 📨 n8n Daily Motivation Workflow

Send yourself a motivational quote every morning — completely automated with **n8n**!

---

## 🌅 Overview
This workflow automatically retrieves a random motivational quote each day at **9:00 AM** and emails it to you using **Gmail (SMTP)**.  
It’s a great beginner-friendly project for exploring **n8n triggers, API calls, and email automation**.

---

## 🧠 Workflow Logic

| Node | Purpose |
|------|----------|
| 🕘 **Cron** | Triggers the workflow daily at 09:00 |
| 🌐 **HTTP Request** | Fetches a random quote from [zenquotes.io/api/random](https://zenquotes.io/api/random) |
| 🧩 **Set** | Formats the response into `"quote — author"` |
| ✉️ **Email (SMTP)** | Sends the formatted quote to your inbox |

---

## ⚙️ How to Use

### 1. Clone this repository
```bash
git clone https://github.com/<your-username>/n8n-daily-motivation.git
cd n8n-daily-motivation
````

### 2. Import the workflow into n8n

1. Open **n8n** in your browser (`http://localhost:5678`).
2. Go to **Workflows → Import Workflow**.
3. Select `workflows/daily-motivation.json`.

### 3. Set up Gmail App Password

If using Gmail SMTP:

1. Go to **Google Account → Security → App Passwords**.
2. Choose app = *Mail*, device = *Other* → name it "n8n".
3. Copy the generated 16-character password.

> 🔒 You must have **2-Step Verification** enabled on your Google account to use App Passwords.

### 4. Configure the Email (SMTP) Node

In the workflow:

* **Host:** `smtp.gmail.com`
* **Port:** `587`
* **SSL/TLS:** Off
* **STARTTLS:** Enabled
* **User:** `your@gmail.com`
* **Password:** *your Gmail app password*

### 5. Test it

Click **Execute Workflow** to send yourself a test email.

### 6. Activate

Once tested, click **Activate** (top-right).
n8n will now send your daily quote every morning at 9:00 AM (your local time).

---

## 📁 Project Structure

```text
n8n-daily-motivation/
│
├── workflows/
│   └── daily-motivation.json     # The exported n8n workflow
│
├── env.example                   # Example environment variables
├── .gitignore                    # Ignore sensitive and local files
└── README.md                     # Documentation (this file)
```

---

## 🧰 Requirements

* [n8n v1.116.2](https://docs.n8n.io)
* A Gmail account with an **App Password**
* Internet connection to fetch quotes from ZenQuotes API

---

## 🩵 Example Output

You’ll receive an email like this:

> **Subject:** Your Daily Quote ✨
>
> “It is useless to meet revenge with revenge; it will heal nothing.”
> — J.R.R. Tolkien

---

## 🧩 Troubleshooting

| Issue                                           | Cause                      | Fix                                                        |
| ----------------------------------------------- | -------------------------- | ---------------------------------------------------------- |
| `530-5.7.0 Must issue a STARTTLS command first` | STARTTLS disabled          | Ensure **Disable STARTTLS = OFF**                          |
| `Authentication failed`                         | Wrong password             | Use your **Gmail App Password**, not normal Gmail password |
| Workflow not triggering                         | Not activated              | Toggle the workflow **Active** switch                      |
| No email received                               | Spam or wrong “To” address | Check spam folder or verify recipient                      |

---

## 📜 License

This project is licensed under the **MIT License**.
Feel free to modify, fork, and improve!

---

## ✨ Author

**Sankalp Kulkarni**




