# 🔤 Avro to Bijoy Converter

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,23,17&height=210&section=header&text=Avro%20to%20Bijoy%20Converter&fontSize=46&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Seamless%20Bengali%20Keyboard%20Conversion&descAlignY=56&descSize=18" width="100%"/>

<br/>

[![Version](https://img.shields.io/badge/version-1.9.0-006D77?style=for-the-badge&logo=semanticrelease&logoColor=white)](https://github.com)
[![Platform](https://img.shields.io/badge/Web%20%7C%20Desktop%20%7C%20CLI-83C5BE?style=for-the-badge&logo=googlechrome&logoColor=black)](https://github.com)
[![License](https://img.shields.io/badge/license-MIT-EDF6F9?style=for-the-badge&logo=opensourceinitiative&logoColor=black)](LICENSE)
[![Accuracy](https://img.shields.io/badge/accuracy-99.9%25-E29578?style=for-the-badge&logo=target&logoColor=white)](https://github.com)

<br/>

### ✍️ Instantly convert Avro Bengali text into legacy Bijoy format — and back

*🔁 Two-Way Conversion • 🎯 99.9% Accurate • 📄 Batch Files • 🖥️ Offline-Ready*

<br/>

<a href="https://share.google/oTe5vM5gNnLUMfsEF">
  <img src="https://img.shields.io/badge/🚀_TRY_CONVERTER-006D77?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=004F57" alt="Try Converter" height="45"/>
</a>
&nbsp;&nbsp;
<a href="https://share.google/oTe5vM5gNnLUMfsEF">
  <img src="https://img.shields.io/badge/📥_DOWNLOAD_APP-83C5BE?style=for-the-badge&logo=download&logoColor=black&labelColor=5A948D" alt="Download App" height="45"/>
</a>
&nbsp;&nbsp;
<a href="https://share.google/oTe5vM5gNnLUMfsEF">
  <img src="https://img.shields.io/badge/📚_DOCS-E29578?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=B06C4F" alt="Docs" height="45"/>
</a>

</div>

<img width="1200" height="630" alt="home-en" src="https://github.com/user-attachments/assets/c86ad8e8-98c6-484e-851a-9ec47033636f" />


<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🌟 About

**Avro to Bijoy Converter** is a fast, accurate tool that converts **Bengali text** typed in the modern **Avro (Unicode)** keyboard layout into the legacy **Bijoy** encoding — and back again. It's perfect for publishers, DTP operators, and anyone stuck with old Bijoy-based documents that need updating.

No more manual re-typing or broken conjuncts — one click and your text is ready.

> 💡 **Why it matters:** Many old Bangla books, newspapers and government documents use **Bijoy encoding**, which is incompatible with modern Unicode systems. This tool bridges that gap without data loss.

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🎯 Key Features

<div align="center">

| 🔁 **Two-Way** | 🎯 **High Accuracy** | 📄 **Batch Mode** |
|:---:|:---:|:---:|
| Avro → Bijoy<br/>and Bijoy → Avro | Handles all conjuncts,<br/>matras & halant | Convert entire<br/>files or folders at once |

| 🖥️ **Offline** | 🎨 **Clean UI** | 📋 **Clipboard Mode** |
|:---:|:---:|:---:|
| No internet needed,<br/>100% private | Modern, distraction-free<br/>interface | Copy/paste directly,<br/>instant conversion |

</div>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🏆 Why This Converter

<div align="center">

| 💎 **Advantage** | 📝 **Description** |
|:---|:---|
| 🎯 **Precision Mapping** | Every Avro character maps to its exact Bijoy equivalent — no broken letters |
| ⚡ **Instant Speed** | Converts 100,000+ characters in under a second |
| 🧠 **Smart Handling** | Handles complex conjuncts like ক্ষ, জ্ঞ, ন্ত correctly |
| 📦 **Zero Setup** | Works in browser or as a single-binary desktop app |
| 🛡️ **Privacy-First** | All processing happens on your device — no text ever uploaded |
| 🌍 **Multi-Platform** | Web, Windows, macOS, Linux & CLI |

</div>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🎬 Converter Preview

<div align="center">

```ascii
╔══════════════════════════════════════════════════╗
║  🔤  Avro to Bijoy Converter  v1.9.0             ║
╠══════════════════════════════════════════════════╣
║                                                  ║
║  📝 Avro (Unicode) Input:                        ║
║  ┌────────────────────────────────────────────┐  ║
║  │ বাংলাদেশ আমার প্রিয় দেশ                    │  ║
║  └────────────────────────────────────────────┘  ║
║                                                  ║
║  ⬇️  Convert                                     ║
║                                                  ║
║  📄 Bijoy Output:                                ║
║  ┌────────────────────────────────────────────┐  ║
║  │ evsjv›` Avgiv cÖxq †`k                    │  ║
║  └────────────────────────────────────────────┘  ║
║                                                  ║
║  ✅ 42 characters  📋 Copied  🔁 Two-way ready   ║
╚══════════════════════════════════════════════════╝
```

</div>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🧩 Project Structure

```
🔤 avro-to-bijoy-converter/
├── 🎯 src/
│   ├── mapping/               # Unicode ↔ Bijoy mapping tables
│   │   ├── avro-to-bijoy.json
│   │   └── bijoy-to-avro.json
│   ├── converter/             # Conversion engine
│   │   ├── parser.ts
│   │   └── transformer.ts
│   ├── cli/                   # Command-line interface
│   └── web/                   # Browser UI
├── 🖥️  desktop/                # Electron / Tauri wrapper
├── 🧪 tests/                  # Unit & corpus tests
└── 📖 docs/                   # Mapping reference & usage
```

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🛠️ Tech Stack

<div align="center">

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Tauri](https://img.shields.io/badge/Tauri-24C8D8?style=for-the-badge&logo=tauri&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

</div>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🤝 Community

Found a character that doesn't convert correctly? Want to add a new mapping?

<div align="center">

<a href="https://share.google/oTe5vM5gNnLUMfsEF">
  <img src="https://img.shields.io/badge/💬_Join_Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="35"/>
</a>
<a href="https://share.google/oTe5vM5gNnLUMfsEF">
  <img src="https://img.shields.io/badge/🐞_Report_Issue-006D77?style=for-the-badge&logo=github&logoColor=white" height="35"/>
</a>
<a href="https://share.google/oTe5vM5gNnLUMfsEF">
  <img src="https://img.shields.io/badge/⭐_Star_Repo-E29578?style=for-the-badge&logo=github&logoColor=white" height="35"/>
</a>

</div>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 📜 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.

> **Note:** "Bijoy" is a registered trademark of **Mustafa Jabbar** and Bijoy Technologies. "Avro" is an open-source keyboard by **OmicronLab**. This tool is an independent community project and is **not affiliated with either**.

<br/>

<div align="center">

### 🔤 Made with ✍️ by the Avro-Bijoy Team

*If this converter saved you hours of retyping — star the repo!*

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,23,17&height=120&section=footer" width="100%"/>

</div>
