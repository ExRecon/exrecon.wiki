🔍 What is ExRecon?
ExRecon is a modular, TOR-routed Nmap automation and reconnaissance framework built for Kali Linux. It is designed to perform stealth-driven network mapping, vulnerability scanning, and web reconnaissance through anonymized TOR traffic — with a strong focus on operational security (OPSEC), flexibility, and ease of use.

🚨 Why We Built It

⚠️ The Problem

Most reconnaissance tools:
Assume direct connections or VPNs
Leave noisy digital footprints
Don't scale well for modular, combined scans
Lack automation for stealth techniques like decoys, TTL tuning, or circuit rotation
In red team operations, stealth and deniability are critical. ExRecon was built to fill that gap — to help operators perform recon safely, silently, and efficiently over TOR.


🌍 Real-World Impact

🔐 Used in adversary simulations and CTF competitions
🛰️ Supports OSINT gathering via anonymous recon
🛡️ Trusted by privacy researchers to audit exposed surfaces of web apps
📚 Incorporated into ethical hacking curriculum and labs


Feature | Description
-- | --
🔒 TOR Integration | All scans route through TOR, auto-verifying exit nodes
🔁 Circuit Rotation | Dynamically requests new TOR circuits using ControlPort
🎭 Decoy Injection | Uses --decoy to confuse tracebacks (when supported)
🛠️ Modular Scans | Run any mix of scan types: TCP, UDP, Aggressive, Web
📜 Reporting Engine | Outputs .txt, .pdf, and .delta logs
📈 Anomaly Detection | Automatically compares new results with historical logs
📂 Central Log Storage | Timestamped scans are stored in ~/tor_scan_logs/
🧠 Nikto Integration | Adds detailed web app enumeration using Nikto
🧼 Evasion Engine | TTL spoofing, MAC spoofing, and stealth flags


📦 Components

exrecon.sh: The main scan engine
exrecon-install.sh: Smart installer for all dependencies
README.md: Overview and usage guide
CHANGELOG.md: Version history
SECURITY.md: Disclosure and patch policy


🚀 Who Should Use It?

🧑‍💻 Penetration Testers
🕵️ Red Team Operators
🎯 Bug Bounty Hunters
🔍 Privacy Researchers
📖 Security Students


🧠 How It Works

User selects scan types
Script verifies TOR circuit + Nmap capabilities
Applies stealth flags (TTL, decoys, etc.)
Runs chosen scan modules via proxychains4
Generates detailed summaries and saves results
Optionally visualizes logs with bat, less, or GUI viewer


🔮 Planned Features (v2.x Roadmap)

🚦 Live Nmap timing throttle
🔍 Shodan and Censys API integration
🌐 URL fuzzing via GoBuster or DirB
🕒 Scheduled scan mode
📡 Passive recon plugins


🙋‍♀️ Get Involved

📂 Clone the repo: git clone https://github.com/ExRecon/exrecon.git
🐛 File issues, suggest features, or submit PRs

📣 Join discussions on future modules or stealth enhancements


📜 License
Licensed under the MIT License — use it ethically and responsibly.

🧠 Powered by ExRecon https://www.linkedin.com/in/exrecon — Master Kali Linux, Excel in Offensive Security