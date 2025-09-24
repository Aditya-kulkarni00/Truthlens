<p align="center">
  <img src="icon.png.png" alt="Deepfake Extension Logo" width="200">
</p>

# Trthlens  (Deepfake Detection chrome Extension)

🔍 Detect Deepfakes in Real-Time

This project is a **chrome extension** designed to **scan webpages and detect deepfake media** using a **pretrained AI model**. Perfect for online security and misinformation detection!

---

## 📂 File Structure
```
DEEPFAKE_EXTENSION/
│── Extension/
│   ├── about.css
│   ├── about.html
│   ├── about.js
│   ├── background.js
│   ├── content.js
│   ├── dashboard.css
│   ├── dashboard.html
│   ├── dashboard.js
│   ├── history.css
│   ├── history.html
│   ├── history.js
│   ├── html2canvas.min.js
│   ├── manifest.json
│   ├── popup.css
│   ├── popup.html
│   ├── popup.js
│
│── Model/
│   ├── app.py  # Backend server to process deepfake detection
│   ├── audio-classifier.ipynb  # Notebook for AI-based audio deepfake detection
│
│── .gitignore
│── requirements.txt
```

---

## 🚀 Installation & Setup
### 1️⃣ Clone the Repository
```sh
git clone https://github.com/torichoudhury/Deepfake-Detection-chrome-Extension.git

```
### 2️⃣ Install Dependencies
```sh
pip install -r requirements.txt
```
### 3️⃣ Load the chrome Extension
1. Open **Google chrome**
2. Navigate to `chrome://extensions/`
3. Enable **Developer Mode** (top right corner)
4. Click **Load Unpacked** and select the `Extension/` folder

---

## 🎯 Features
✅ **Scans Webpages in Real-Time**
✅ **Detects AI-Generated Fake Media** (Images and Audio)
✅ **User-Friendly Dashboard**
✅ **Uses Advanced Deep Learning Models**

---

## 🎮 How to Use
1. Click on the extension icon in chrome
2. The extension will **analyze media on the page by using a snipping tool**
3. View history of scans in the **dashboard**



