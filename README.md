# 🚀 Tasoki | Terrorist is Here (Allah o Akbar)

Tasoki is a **laboratory-use only** OTP attack simulation framework.  
It is designed for **researchers, CTF players, and red teamers** who want to test OTP workflows in controlled lab environments.  

⚠️ **Disclaimer:** This tool is intended **strictly for educational and lab purposes only**.  
Do **NOT** use it against real targets without proper authorization. Unauthorized usage is illegal.

---

## ✨ Features
- 🔑 OTP brute force with different attack modes
- 📧 Email incrementation (`test+1@gmail.com`, `test+2@gmail.com`, …)
- 🌍 Proxy support to bypass IP-based rate limits
- 🔐 OTP spray attacks (fixed OTP with multiple email variations)
- ⚡ Concurrency and rate control
- 📑 Custom headers and cookies
- 💾 Export results to JSON/CSV
- 🌈 Colored output like **ffuf**

---

## 🛠 Installation
Clone the repository and install required dependencies:
```bash
git clone https://github.com/yourusername/tasoki.git
cd tasoki
pip install -r requirements.txt
📖 Usage
Show help menu:

bash
Copy code
python tasoki3.py -h
Example output:

css
Copy code
usage: tasoki3.py [-h] [-u URL] [-e EMAIL] [-m {normal,proxy,increment,spray,master,worker}] ...
🎯 Attack Scenarios
1. Increment Mode (Bypassing OTP expiration)
Some sites expire OTP after 3 wrong attempts.
To bypass this, Tasoki increments the email address after each attempt:

bash
Copy code
python tasoki3.py -u "https://target.com/otp" -e test@gmail.com -m increment --count 10000 -c 10 --color
2. Proxy Mode (Bypassing IP rate limits)
When rate limiting is applied per IP, using a proxy list allows distributed attacks:

bash
Copy code
python tasoki3.py -u "https://target.com/otp" -e test@gmail.com -m proxy -p proxies.txt -c 20 --color
3. Spray Mode (OTP spraying with fixed code)
Keep OTP fixed and spray across multiple email variations:

bash
Copy code
python tasoki3.py -u "https://target.com/otp" -e test@gmail.com -m spray -o 76324 --count 100000 -c 30 --color
📂 Options
Option	Description
-u URL	Target URL
-e EMAIL	Base email (e.g. test@gmail.com)
-m MODE	Attack mode (normal, proxy, increment, spray, master, worker)
-p PROXIES	Proxy list file
-c CONCURRENCY	Concurrency level
-r RATE	Requests per second limit
-o OTP	Fixed OTP for spray mode
--count	Number of attempts
--headers	Custom headers JSON file
--cookie	Custom cookie string
--output	Save results (JSON/CSV)
--silent	Only log hits
-C, --color	Enable colored output
--filter-*	Filter by status, size, words, or lines

⚠️ Disclaimer
This tool is provided for research and educational purposes only.
The authors are not responsible for any misuse or illegal activities performed with this framework.

Use it only in labs, CTFs, or with explicit authorization.