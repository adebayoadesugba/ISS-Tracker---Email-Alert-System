# 🛰️ ISS-Tracker Email Alert System (Python Automation)

A Python automation script that **notifies you via email when the International Space Station (ISS) is above your location at night**.

The program continuously checks the ISS position using a public API and compares it with your coordinates. If the ISS is nearby and it’s dark, it sends you an email alert to **look up and see it in the sky**.

This project demonstrates **API integration, real-time automation, and conditional event-based notifications** using Python.

---

## 🚀 Features

- 🛰️ Tracks the real-time location of the ISS
- 🌙 Detects whether it is currently night at your location
- 📍 Compares ISS position with your coordinates
- ✉️ Sends email notification when conditions are met
- 🔁 Runs continuously with timed checks (every 60 seconds)

---

## 🛠 Technologies Used

- Python 3
- Requests (API calls)
- Datetime module
- smtplib (email sending)
- EmailMessage (email formatting)
- Time module

---

## 📂 Project Structure

```bash
ISS-Tracker---Email-Alert-System/
│
├── main.py        # Main automation script
│
└── README.md
```

---

## Requirements

Ensure Python is installed:

```bash
python --version
```

Install required library:

```bash
pip install requests
```

---

## How to Run the Project

### Clone the Repository

```bash
git clone https://github.com/adebayoadesugba/iss-overhead-notifier.git
```

### Navigate into the Folder

```bash
cd iss-overhead-notifier
```

### Run the Script

```bash
python main.py
```

---

## Configuration

Before running the program, update the following variables in `main.py`:

```python
MY_EMAIL = "your_email@gmail.com"
MY_PASSWORD = "your_app_password"
MY_LAT = 0.0000
MY_LONG = 0.0000
```

### 📍 How to Get Your Coordinates

- Search your location on Google Maps
- Right-click → copy latitude and longitude

---

## How It Works

1. The script fetches the **current ISS location** from an API  
2. It checks if the ISS is within **±5 degrees** of your location  
3. It determines if it's currently **night time** using a sunrise/sunset API  
4. If both conditions are met:
   - An email notification is sent  
5. The script repeats every **60 seconds**

---

## APIs Used

- ISS Location API  
```
http://api.open-notify.org/iss-now.json
```

- Sunrise/Sunset API  
```
https://api.sunrise-sunset.org/json
```

---

## 📧 Example Notification

```
Subject: Look Up 👆

The ISS is above you in the sky.
```

---

## ⚠️ Important Security Note

- Do NOT expose your real email credentials in your code  
- Use **App Passwords** instead of your main password  
- Store sensitive data using environment variables  

---

## Key Concepts Demonstrated

- Working with external APIs
- Real-time data processing
- Conditional automation logic
- Email automation with SMTP
- Infinite loops with timed execution
- Location-based event detection

---

## Future Improvements

- Add desktop notifications
- Add SMS alerts (Twilio integration)
- Add GUI interface
- Show live ISS tracking map
- Deploy as a background service
- Use environment variables for security

---

## Author

**Adebayo Adesugba**

Full Stack Developer  
Python | JavaScript | React | Node.js | AI Development  

---

## Support

If you like this project:

- ⭐ Star the repository  
- 🍴 Fork it  
- 🧑‍💻 Contribute  

---

##📜 License

This project is open-source and available under the **MIT License**.
