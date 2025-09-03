# Toonami Aftermath TV – Kodi Add-on

A lightweight, fully working Kodi video add-on to stream **Toonami Aftermath TV** — a 24/7 fan-powered broadcast of classic Cartoon Network and anime programming.  
Built for **Kodi 19 and above**, including full support for **Fire Stick** and **Python 3**.

🎥 Classic cartoons and anime  
📺 Fire Stick–ready  
🐍 Pure Python 3 (no external modules required)

---

## 📦 Features

- ✅ Lists Toonami Aftermath live channels from their API
- ✅ Streams content directly in Kodi using standard playback
- ✅ Compatible with Kodi 19, 20, and newer (Python 3+)
- ✅ Minimal dependency: no `requests` module needed
- ✅ Lightweight and fast — great for Fire TV and older devices

---

## 🔧 Installation (Manual ZIP Method)

1. Clone or download this repo and zip the folder:
   ```
   git clone https://github.com/yourusername/plugin.video.tatv.git
   cd plugin.video.tatv
   zip -r plugin.video.tatv.zip .
   ```

2. Open Kodi → Add-ons → **Install from zip file**

3. Choose `plugin.video.tatv.zip` and wait for the success message

4. Go to **Add-ons → Video Add-ons → Toonami Aftermath TV**

---

## 📲 How to Install on Fire Stick via Terminal (ADB Method)

If you're using a Fire Stick, you can sideload the ZIP file directly using `adb` (Android Debug Bridge) from your Mac/Linux terminal:

### ✅ Step 1: Enable Developer Options on Fire Stick
1. On your Fire Stick:  
   `Settings → My Fire TV → About → [Click Fire TV Stick 7x] → Developer Options`
2. Turn ON:
   - **ADB Debugging**
   - **Apps from Unknown Sources**

### ✅ Step 2: Find Fire Stick IP Address
Go to: `Settings → My Fire TV → About → Network`  
Write down the IP (e.g., `192.166.1.39`)

### ✅ Step 3: Connect via Terminal

On your computer (Mac/Linux):

```bash
brew install android-platform-tools  # install adb (Mac)
adb connect 192.166.1.39             # replace with your Fire Stick's IP
```

### ✅ Step 4: Push the ZIP File to Fire Stick

Assuming your zip is on the Desktop:

```bash
adb push ~/Desktop/plugin.video.tatv.zip /sdcard/
```

### ✅ Step 5: Install in Kodi

1. Open Kodi on the Fire Stick  
2. Go to `Add-ons → Install from zip file → External storage (or Root filesystem)`  
3. Select `plugin.video.tatv.zip` and install  
4. You're done!

---

## 💡 Notes

- The stream and video data are pulled from:
  - `http://toonamiaftermath.com/tatv.json`
  - `http://api.toonamiaftermath.com:3000/streamUrl`

- This project is **fan-made**, non-commercial, and not affiliated with Toonami, Adult Swim, or Cartoon Network.

---

## 🙌 Credits

Created by: **Jose Bautista**  
>  **Note:**  
>  This add-on was inspired by various **Toonami Aftermath TV** distributions offered through popular Kodi repositories (e.g., The Crew), though no official or public GitHub implementation was available at the time of writing.

---

## 📄 License

This project is open source under the [MIT License](LICENSE).

Enjoy the nostalgia!
