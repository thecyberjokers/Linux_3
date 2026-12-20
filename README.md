# 🕶️ Hack Arena

Teen hacker-themed browser games ek hi page mein. No install, no backend, no dependencies. Sirf `index.html` kholo aur khelo.

## 🎮 Modes

### 💻 Hack the Terminal
Fake terminal mein 8 missions. Built-in tools (`rot`, `b64`, `hex`, `bin`, `rev`, `hash`) ki madad se puzzles solve karo:
Caesar cipher, Base64, Hex, Binary, ROT13, reversed text, SHA-256 hash crack (wordlist se) aur ek 2-layer final boss.

Commands: `help`, `missions`, `start <n>`, `brief`, `submit <answer>`, `hint`, `score`, `clear`, `exit`

### 🚩 CTF Mini Arena
10 beginner challenges, 4 categories:

| Category | Challenges |
|----------|------------|
| Crypto | Caesar/ROT13, Base64, Binary, Single-byte XOR |
| Web (simulated lab) | Login bypass (SQLi concept), Cookie tampering, View source |
| Forensics | EXIF metadata, Hexdump strings |
| Recon | Port scan banner |

Flag format `FLAG{...}`. Hint lene par 20% points kat te hain. Built-in **CyberKit** (Base64, Hex, Binary, ROT, XOR, URL, SHA-256) se decode karo.

### ⌨️ Hacker Typing Race
Linux/security commands type karo aur bot se race lagao. 3 difficulties (Script Kiddie / Pentester / Elite Hacker). Live WPM, accuracy aur personal best.

## 💾 Progress
Points aur solved challenges browser ke `localStorage` mein save hote hain. Menu se reset kar sakte ho.

## 🚀 Deploy on GitHub Pages
1. Repo mein `index.html`, `README.md`, `LICENSE` push karo
2. **Settings → Pages → Source: `main` branch, `/ (root)`**
3. Game live ho jayega: `https://<username>.github.io/<repo>/`

Local chalane ke liye: `index.html` double-click karo, ya `python3 -m http.server`.

## 🔒 Note about flags
Flag answers SHA-256 hashes ke roop mein check hote hain, plain text mein nahi. Fir bhi ye client-side game hai, isliye koi bhi source padh kar spoilers dekh sakta hai. Ye competition ke liye nahi, practice aur fun ke liye hai.

## ⚖️ Ethical Disclaimer

Ye project **sirf educational aur entertainment** purpose ke liye hai.

- Saare challenges, "web labs" aur scan outputs **simulated** hain. Koi real system, network ya website touch nahi hoti.
- Yahan sikhi concepts (SQL injection, cookie tampering, port scanning, hash cracking) ko **sirf apni ya likhit permission wali systems** par hi use karo (jaise apna lab, HackTheBox, TryHackMe).
- Bina permission kisi system ko test ya attack karna **illegal hai** aur is project ka maqsad nahi.
- Author kisi bhi misuse ki zimmedari nahi leta.

## 🗺️ Ideas for contributors
- Aur missions / challenges / command pool add karo
- Multiplayer typing race (WebRTC)
- Leaderboard (opt-in)

## 📄 License
MIT, [LICENSE](LICENSE) dekho.
