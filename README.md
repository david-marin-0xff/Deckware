\# 🃏 Deckware



\*\*Deckware\*\* is a desktop application built with \*\*Tauri\*\*, \*\*Rust\*\*, and a \*\*web frontend (HTML, CSS, and JavaScript)\*\*.  

It presents a responsive card-based interface for exploring decks in an elegant, lightweight way — designed to run smoothly on Windows without external dependencies.



---



\## 🚀 Versions



Deckware comes in two build variants:



| Version | Description | Executable Name | Location |

|----------|--------------|-----------------|-----------|

| \*\*Standard Build\*\* | Requires Tauri runtime dependencies (Rust and WebView). Smaller build, ideal for development or systems that already have the Tauri environment. | `tauri-app.exe` | `Deckware-standard/src-tauri/target/release/` |

| \*\*Portable Build\*\* | Fully self-contained `.exe` that runs without any prerequisites or installations. Perfect for “plug and play” use on any Windows system. | `tauri-app.exe` | `Deckware-portable/src-tauri/target/release/` |



---



\## ⚙️ Technical Stack



Deckware is primarily written using:



\- 🦀 \*\*Rust\*\* — Backend logic and Tauri integration  

\- 🪶 \*\*Tauri\*\* — Framework for building secure and lightweight desktop apps  

\- 🌐 \*\*HTML5\*\* — User interface structure  

\- 🎨 \*\*CSS3\*\* — Styling and responsive layout  

\- ⚡ \*\*JavaScript (Vite)\*\* — Frontend logic and interactivity  



This combination allows Deckware to use the \*\*performance of Rust\*\* with the \*\*flexibility of web technologies\*\*.



---



\## 🏗️ Build Process (Overview)



To recreate or modify Deckware from source:



```bash

\# 1. Clone the repository

git clone https://github.com/david-marin-0xff/Deckware.git

cd Deckware



\# 2. Install dependencies

npm install



\# 3. Run in development mode

npm run tauri dev



\# 4. Build the final executable

npm run tauri build



