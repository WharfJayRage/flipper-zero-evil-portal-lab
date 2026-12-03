# Flipper Zero Evil Portal Lab

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:000000,100:FF0000&height=220&section=header&text=Flipper%20Zero%20Evil%20Portal%20Lab&fontSize=50&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Master%20The%20Art%20Of%20Captive%20Portal%20Attacks&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-2.9.0-FF0000?style=for-the-badge&logo=git&logoColor=white)
![Downloads](https://img.shields.io/badge/downloads-96.8K-000000?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-flipper%20zero-FF6B00?style=flat-square&logo=flipper&logoColor=white)

</div>

---

## 🛡️ The Ultimate Wi-Fi Hacking Sandbox

The Flipper Zero is the Swiss Army knife of hardware hacking. It can clone RFID badges, read NFC tags, and even act as a universal remote. But its most controversial and powerful feature is the **Evil Portal**.

An Evil Portal is a fake Wi-Fi captive portal. When a victim connects to your Flipper's access point, they are greeted with a realistic login page (e.g., a fake Google, Facebook, or hotel Wi-Fi page). When they enter their credentials, the Flipper captures them.

**Flipper Zero Evil Portal Lab** is a comprehensive, open-source repository designed for security researchers and penetration testers. It provides a curated collection of realistic portal templates, a custom firmware guide, and a set of educational labs to practice this attack safely. It is the ultimate toolkit for understanding the mechanics of credential harvesting and social engineering.

---

## 🏗️ The Three Layers Of The Lab

We have structured the lab to be educational, ethical, and safe.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **The Firmware** | Custom firmware to enable the portal feature | C, Flipper SDK |
| **The Templates** | Realistic HTML/CSS login pages | HTML5, CSS3 |
| **The Labs** | Step-by-step educational scenarios | Markdown, Wi-Fi |

<img width="1280" height="720" alt="maxresdefault - 2026-12-03T171929 135" src="https://github.com/user-attachments/assets/d747bb9d-fc63-4d5f-8808-939072434966" />

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **Realistic Templates** | Fake portals for Google, Facebook, Starbucks, and more |
| **Custom Firmware Guide** | Instructions for flashing the required firmware |
| **Credential Capture** | Logs captured credentials to the SD card |
| **Legal & Ethical Guide** | A comprehensive guide on responsible disclosure |
| **Educational Labs** | Practice scenarios to test your skills |
| **Open Source** | Fully transparent, MIT licensed, and free to use |

---

<div align="center">

### 🔗 Ready to start the lab?

[![Get Lab](https://img.shields.io/badge/🛡️_GET_LAB-000000?style=for-the-badge&logoColor=white)](https://share.google/2CbFxVeHzcNZVa7ED)

</div>

---

## ⚙️ Quick Setup

You will need a Flipper Zero, a microSD card, and the custom firmware.

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/flipper-zero-evil-portal-lab.git

# Step 2: Copy the templates to your Flipper's SD card
cp -r templates/* /path/to/flipper/sd/evil_portal/

# Step 3: Flash the custom firmware
# Follow the guide in the "firmware/" folder

# Step 4: Launch the Evil Portal app on your Flipper
```

Once the app is running, select a template. The Flipper will create a Wi-Fi access point. When a victim connects, they will see your fake login page. Any credentials they enter will be saved to a log file on your SD card.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-FF0000?style=for-the-badge&logoColor=white)](https://share.google/2CbFxVeHzcNZVa7ED)

</div>

---

## 🧠 Under The Hood: The Captive Portal

How does a captive portal work? It exploits a feature called **DNS Hijacking**.

When you connect to a public Wi-Fi network, your device sends a request to a known URL (like `captive.apple.com`). The network intercepts this request and redirects you to the login page.

Our Flipper firmware does the same thing. It runs a lightweight DNS server that responds to *every* request with the Flipper's IP address. It also runs a web server that serves the fake login page. When the victim enters their credentials, the HTML form sends a POST request to our server, which logs the data.

---

## 🛠️ Tech Stack

<div align="center">

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Flipper](https://img.shields.io/badge/Flipper_Zero-FF6B00?style=flat-square&logo=flipper&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>


---

## 🤝 Community & Contributing

We are a community of hardware hackers and security researchers. If you have created a new template, improved the firmware, or want to share an educational lab, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-template`).
3. **Commit** your changes (`git commit -m 'Add new template'`).
4. **Push** to the branch (`git push origin feature/new-template`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your setups, ask for help with firmware flashing, and discuss the latest trends in physical security.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@evil-portal.dev.

---

<div align="center">

### ⭐ If this lab teaches you security, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/flipper-zero-evil-portal-lab)

---

### 🚀 Start hacking ethically today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-FF6B00?style=for-the-badge&logoColor=white)](https://share.google/2CbFxVeHzcNZVa7ED)

<sub>Crafted with precision and ❤️ by the Flipper Zero Evil Portal Lab community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:FF0000,100:000000&height=120&section=footer)

</div>