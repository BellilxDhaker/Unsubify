
# Unsubify – Smart & Safe Inbox Cleaner

Unsubify is a Python-based automation tool that helps you clean your Gmail inbox by identifying unwanted subscriptions and guiding you through a **safe, controlled unsubscription process**.
Unlike basic scripts, Unsubify prioritizes **security, transparency, and user control**.



## Features

- 📧 Secure Gmail connection via IMAP  
- 🔍 Smart detection of unsubscribe opportunities (body + headers)  
- 🔗 Advanced link extraction from HTML emails  
- 🧠 Grouping by service/domain (deduplication)  
- ⚠️ Safety checks for suspicious links (HTTPS filtering)  
- ✅ Manual confirmation before each unsubscribe action  
- 📊 Detailed execution summary (success/failure stats)  
- 📝 Export results to:
  - `unsubscribe_links.txt`
  - `unsubscribe_services.csv`  



## 🛠️ Tech Stack

- Python  
- imaplib – email retrieval  
- beautifulsoup4 – HTML parsing  
- requests – HTTP requests  
- tldextract – domain extraction  
- python-dotenv – environment management  


## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/BellilxDhaker/Unsubify.git
cd Unsubify
```

Install dependencies:

```bash
pip install -r requirements.txt
```


## 🔐 Configuration

Create a `.env` file in the root directory:

```
EMAIL="your.email@gmail.com"
PASSWORD="your-app-password"
```

⚠️ **Important:**  
Gmail requires an **App Password**, not your regular password.

### How to generate an App Password:
1. Enable 2-Step Verification: https://myaccount.google.com/security  
2. Generate App Password: https://myaccount.google.com/apppasswords  
3. Use it in your `.env` file  


## ▶️ Usage

Run the application:

```bash
python main.py
```



## ⚡ How It Works

1. Connects securely to your Gmail inbox  
2. Searches for emails containing unsubscribe patterns  
3. Extracts unsubscribe links from HTML content  
4. Groups links by service/domain  
5. Applies safety filters (HTTPS only)  
6. Prompts user confirmation before each action  
7. Visits unsubscribe links (on approval)  
8. Saves results and displays summary  



## 🛡️ Safety & Control

Unsubify is designed with **user safety in mind**:

- ❌ No automatic bulk unsubscribing  
- ✅ Manual confirmation for each service  
- 🔒 Filters non-secure (non-HTTPS) links  
- 👁️ Full visibility of URLs before visiting  



## 📁 Output Files

### `unsubscribe_links.txt`
- List of all extracted unsubscribe links  

### `unsubscribe_services.csv`
Structured data including:
- Company name  
- Domain  
- Unsubscribe URL  
- Number of emails detected  



## 📊 Example Output

```
==================================================
UNSUBIFY SUMMARY
==================================================
Total services found: 25
Successful visits: 18
Failed visits: 7
```



