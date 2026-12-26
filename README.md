# 👋 [🇮🇹 Italiano](#-italiano) · [🇬🇧 English](#-english)

---

# 🇮🇹 Italiano

## Ciao, sono Andrea 👋

Appassionato di Linux, Docker, Git, AI in locale e retrogaming — costruisco tool, laboratori e container, soprattutto per divertimento e per imparare (di questi tempi molto con **Claude** e **Codex**). Vivo in Toscana; al **CNR-IFAC** mando avanti un datacenter di medie dimensioni insieme ad altri due colleghi. Da autodidatta, per scelta. Fuori dal codice: radioamatore **IU5VMO** (patente presa, stazione ancora da montare) e scrivo canzoni, soprattutto per me, con [Suno](https://suno.com/@manzolo).

> 🗂️ **Menu interattivo dei progetti:** [manzolo.github.io/manzolo](https://manzolo.github.io/manzolo/) — una home coi macroargomenti e sottopagine dedicate ([🤖 AI & LLM](https://manzolo.github.io/manzolo/#/ai) · [🧪 Laboratori](https://manzolo.github.io/manzolo/#/labs) · [🖥️ Manzolo OS](https://manzolo.github.io/manzolo/#/apps) · [🐳 Docker](https://manzolo.github.io/manzolo/#/docker) · [🛠️ Tool](https://manzolo.github.io/manzolo/#/tools) · [🔬 Scienza](https://manzolo.github.io/manzolo/#/science) · [🗃️ Altri repo](https://manzolo.github.io/manzolo/#/more), aggiornati dal vivo), con ricerca globale e stelle aggiornate da GitHub.

### 🤖 AI & LLM

Mi piace far girare l'AI **in locale**: riconoscimento vocale, voice cloning, agenti LLM, analisi documenti — tutto Dockerizzato, senza API key cloud. Tutti questi progetti formano il **[Local AI Lab](https://github.com/manzolo/local-ai-lab)**: condividono le stesse convenzioni (rete `local-ai-net`, `OLLAMA_HOST`) e si combinano in pipeline.

#### 🧱 Capire l'AI da zero

| Repo | Descrizione |
|------|-------------|
| [MyFirstModel](https://github.com/manzolo/MyFirstModel) | Il mio primo modello: costruisci da zero una piccola rete neurale, un'idea per volta, da un numero solo a un modello che scrive con PyTorch. 20 lezioni con video; le prime 15 si provano nella pagina (IT/EN). Nato per imparare: può contenere errori · [🌐 Apri](https://manzolo.github.io/MyFirstModel/) |

#### 🎙️ Voce e parlato

| Repo | Descrizione |
|------|-------------|
| [openai-whisper-docker](https://github.com/manzolo/openai-whisper-docker) ![stelle](https://img.shields.io/github/stars/manzolo/openai-whisper-docker?style=flat&label=%E2%AD%90) | Ambiente Docker per OpenAI Whisper, riconoscimento vocale automatico |
| [myshell-openvoice-docker](https://github.com/manzolo/myshell-openvoice-docker) ![stelle](https://img.shields.io/github/stars/manzolo/myshell-openvoice-docker?style=flat&label=%E2%AD%90) | OpenVoice (MyShell AI) in Docker: manipolazione e conversione della voce |
| [ai-voice-offline](https://github.com/manzolo/ai-voice-offline) | Conversazione vocale AI offline con GPU e voice cloning |
| [ai-voice-tts](https://github.com/manzolo/ai-voice-tts) / [ai-voice-stt](https://github.com/manzolo/ai-voice-stt) | Sintesi e trascrizione vocale offline con interfaccia web |
| [bark-tts-server](https://github.com/manzolo/bark-tts-server) | Servizio HTTP FastAPI per Suno Bark TTS, Dockerizzato con GPU |
| [whisper-audio-transcriber](https://github.com/manzolo/whisper-audio-transcriber) | Pipeline di conversione audio e trascrizione con Whisper su GPU |
| [poetry-voice](https://github.com/manzolo/poetry-voice) | Trasforma poesie in audiolibri espressivi: analisi prosodica LLM + TTS |
| [uvr-docker](https://github.com/manzolo/uvr-docker) | Ultimate Vocal Remover in Docker: separa voce e strumenti |

#### 🧠 LLM, agenti e Ollama

| Repo | Descrizione |
|------|-------------|
| [local-ai-lab](https://github.com/manzolo/local-ai-lab) 🧠 | L'hub della famiglia AI locale: mappa dei progetti, convenzioni e pipeline componibili |
| [local-ai-core](https://github.com/manzolo/local-ai-core) | I servizi di AI locale dietro una sola API e una pagina web: ricerca per significato e risposte con le fonti sulle tue note, PDF e scansioni in Markdown, trascrizioni, immagini e voce, tutto sulla tua GPU |
| [ollama-docker](https://github.com/manzolo/ollama-docker) | Ollama + Open WebUI con supporto NVIDIA: il cuore del Local AI Lab |
| [mcp-lab](https://github.com/manzolo/mcp-lab) | Playground Model Context Protocol: dai "braccia e gambe" a un LLM con tool locali |
| [ollama-agents](https://github.com/manzolo/ollama-agents) | Architettura Docker Compose per agenti AI specializzati |
| [ollama-actions](https://github.com/manzolo/ollama-actions) | Agente LLM che ragiona ed esegue azioni Bash/HTTP in sicurezza |
| [ollama-model-train-guide](https://github.com/manzolo/ollama-model-train-guide) | Guida per addestrare e personalizzare modelli Ollama · [🌐 Guida online](https://manzolo.github.io/ollama-model-train-guide/) |
| [qemu-lab-generator](https://github.com/manzolo/qemu-lab-generator) | Meta-prompt che fa generare a un'AI laboratori QEMU completi |
| [claude-cheatsheets](https://github.com/manzolo/claude-cheatsheets) | Cheatsheet PDF su Claude Code e Claude.ai (IT/EN) · [🌐 Sito](https://manzolo.github.io/claude-cheatsheets/) |
| [claude-statusline](https://github.com/manzolo/claude-statusline) | Statusline personalizzata per Claude Code: contesto, git e Docker |

#### 📄 Documenti intelligenti

| Repo | Descrizione |
|------|-------------|
| [ollapdf](https://github.com/manzolo/ollapdf) | Chatta con i tuoi PDF in locale via Ollama |
| [dots.ocr-docker](https://github.com/manzolo/dots.ocr-docker) | OCR Dockerizzato con modello vision-language dots.ocr su vLLM |
| [text-converter](https://github.com/manzolo/text-converter) | Conversione testi in DOCX/PDF/HTML/Markdown con AI locale |
| [memvid-docker](https://github.com/manzolo/memvid-docker) | Documenti codificati come QR-code in MP4, interrogabili via Ollama |

#### 🕰️ Superati

| Repo | Cosa faceva | Al suo posto |
|------|-------------|-------------|
| [fooocus-docker](https://github.com/manzolo/fooocus-docker) | Fooocus (Stable Diffusion XL) con Docker Compose | [local-ai-core](https://github.com/manzolo/local-ai-core) |
| [PDF-Chatbot-Ollama-Langchain-Docker](https://github.com/manzolo/PDF-Chatbot-Ollama-Langchain-Docker) | Chatbot sui tuoi PDF con LangChain e Ollama | [local-ai-core](https://github.com/manzolo/local-ai-core) |
| [pdf2text-converter](https://github.com/manzolo/pdf2text-converter) | Estrazione testo da PDF con AI (FastAPI + Docker) | [local-ai-core](https://github.com/manzolo/local-ai-core) |
| [bark-docker](https://github.com/manzolo/bark-docker) | Bark (Suno) containerizzato: file audio generati dal testo | [bark-tts-server](https://github.com/manzolo/bark-tts-server) |

### 🧪 Virtualizzazione e laboratori

| Repo | Descrizione |
|------|-------------|
| [qemu-iso-lab](https://github.com/manzolo/qemu-iso-lab) 🆕 | VM Linux, BSD e Windows su QEMU/KVM installate a zero clic: oltre 100 profili JSON (56 unattended, da Ubuntu 8.04 a Windows NT 4), lab multi-VM (pfSense + Pi-hole, cluster Proxmox), dashboard web e da terminale, reinstallazioni verificate da una matrice di test |
| [qemu-playground](https://github.com/manzolo/qemu-playground) | Lubuntu 26.04 e Windows 11 installati unattended, con le prove di ogni run: timeline, screenshot QMP e report HTML offline. Niente libvirt, niente root |
| [proxmox-lab](https://github.com/manzolo/proxmox-lab) · [omv-qemu-lab](https://github.com/manzolo/omv-qemu-lab) | Cluster Proxmox VE a 3 nodi su un solo host · NAS OpenMediaVault in VM: RAID, dischi guasti e recupero |
| [ubuntu-autoinstall-builder](https://github.com/manzolo/ubuntu-autoinstall-builder) · [terraform-libvirt-playground](https://github.com/manzolo/terraform-libvirt-playground) | Wizard per ISO Ubuntu autoinstall · VM KVM locali come infrastructure-as-code con Terraform + libvirt |
| [qlab](https://github.com/manzolo/qlab) | Laboratori QEMU pronti all'uso, a plugin (DNS, firewall, RAID, LDAP, mail…) |
| [qemu-storage-lab](https://github.com/manzolo/qemu-storage-lab) | Impara RAID mdadm e LVM in una VM usa-e-getta |
| [multipass-microk8s-cluster-demo](https://github.com/manzolo/multipass-microk8s-cluster-demo) | Cluster MicroK8s dimostrativo su VM Multipass |
| [linux-builder](https://github.com/manzolo/linux-builder) | Costruisci una distro Linux minimale da zero (kernel + BusyBox) |
| [qlab-plugin-cyber-lab](https://github.com/manzolo/qlab-plugin-cyber-lab) | Lab attacco/difesa a plugin per qlab: due VM su una LAN interna, l'attacco è il test — fail2ban col ban dimostrato, PHP vulnerabile, trappola Docker/FORWARD, mail SPF/DKIM/DMARC (rimpiazza cybersecurity-lab, archiviato) |
| [qlab-plugin-systems-lab](https://github.com/manzolo/qlab-plugin-systems-lab) | Linux Systems a plugin per qlab: **il boot è il test** — parametro kernel via GRUB, recovery di un boot rotto dalla VM di soccorso, sysctl/moduli, partizioni per UUID, LUKS contro l'attaccante col disco in mano, rete persistente, diagnostica dal vivo e un capstone recuperato da macchina spenta (8 capitoli, 104 asserzioni su VM vere) |
| [qlab-plugin-container-lab](https://github.com/manzolo/qlab-plugin-container-lab) | Container Lab a plugin per qlab: **un container è un processo, e lo si misura** — namespace/cgroup a mano prima di Docker, immagini immutabili, build non-root riproducibili, volumi, DNS dei container, sicurezza (l'operazione vietata fallisce davvero), l'incidente del registry senza auth, e un capstone Compose multi-servizio (11 capitoli) |
| Altri plugin qlab | [dns](https://github.com/manzolo/qlab-plugin-dns-lab) · [dhcp](https://github.com/manzolo/qlab-plugin-dhcp-lab) · [firewall](https://github.com/manzolo/qlab-plugin-firewall-lab) · [vpn](https://github.com/manzolo/qlab-plugin-vpn-lab) · [ssh](https://github.com/manzolo/qlab-plugin-ssh-lab) · [pxe](https://github.com/manzolo/qlab-plugin-pxe-lab) · [nginx](https://github.com/manzolo/qlab-plugin-nginx-lab) · [apache](https://github.com/manzolo/qlab-plugin-apache-lab) · [mail](https://github.com/manzolo/qlab-plugin-mail-lab) · [ldap](https://github.com/manzolo/qlab-plugin-ldap-lab) · [pam](https://github.com/manzolo/qlab-plugin-pam-lab) · [mysql](https://github.com/manzolo/qlab-plugin-mysql-lab) · [postgres](https://github.com/manzolo/qlab-plugin-postgres-lab) · [raid](https://github.com/manzolo/qlab-plugin-raid-lab) · [lvm](https://github.com/manzolo/qlab-plugin-lvm-lab) · [filesharing](https://github.com/manzolo/qlab-plugin-filesharing-lab) · [docker](https://github.com/manzolo/qlab-plugin-docker-lab) · [systemd](https://github.com/manzolo/qlab-plugin-systemd-lab) · [git](https://github.com/manzolo/qlab-plugin-git-lab) · [ml-network](https://github.com/manzolo/qlab-plugin-ml-network-lab) · [hello](https://github.com/manzolo/qlab-plugin-hello-lab) |
| [mailcow-multipass-lab](https://github.com/manzolo/mailcow-multipass-lab) · [multipass-*](https://github.com/manzolo/?tab=repositories&q=multipass) | Tre mail server Mailcow con DNS integrato · la famiglia di lab Multipass (MariaDB, PostgreSQL, MongoDB, Redis, ELK, GNS3, Rust, RDP…) |

#### 🕰️ Superati

| Repo | Cosa faceva | Al suo posto |
|------|-------------|-------------|
| [kvm-lab](https://github.com/manzolo/kvm-lab) | Il mio lab KVM/libvirt: registro unico delle VM, ISO con autoinstall integrato, installazioni senza tastiera | [qemu-iso-lab](https://github.com/manzolo/qemu-iso-lab) |

### 🖥️ Manzolo OS e programmi

| Repo | Descrizione |
|------|-------------|
| [manzolo-os](https://github.com/manzolo/manzolo-os) | Un Linux personale piccolo, che parte in pochi secondi e porta solo quello che serve, su Debian, Ubuntu o Arch: ISO live con base Debian da provare senza toccare il PC, file disco per Ventoy con le altre due, e gli appunti per farsi il proprio. In cammino verso la 1.0 |
| [manzolo-commander](https://github.com/manzolo/manzolo-commander) | File manager a due pannelli alla Midnight Commander, ma grafico: anteprime, archivi, segnalibri e plugin. C e GTK3, per Linux e Windows |
| [manzolo-notepad](https://github.com/manzolo/manzolo-notepad) | Editor di testo essenziale: schede, colori per il codice, confronto fra due file, selezione a colonna. C e GTK3, per Linux e Windows |
| [manzolo-icons](https://github.com/manzolo/manzolo-icons) | Il tema di icone Manzolo per piccoli programmi GTK, chiaro e scuro: SVG disegnati a mano |
| [manzolo-pe](https://github.com/manzolo/manzolo-pe) | La tua WinPE fatta da zero con l'ADK gratuito di Microsoft: uno script, una ISO avviabile (BIOS, UEFI, Ventoy) con desktop e strumenti per capire cos'ha un PC che non parte |
| [manzolo-pe-shell](https://github.com/manzolo/manzolo-pe-shell) | Una piccola shell per Windows PE: desktop, barra e menu Start in un solo programma da 40 KB |

### 🐳 Tool Docker

| Repo | Descrizione |
|------|-------------|
| [cisco-packet-tracer-docker](https://github.com/manzolo/cisco-packet-tracer-docker) | Cisco Packet Tracer in un container |
| [nextcloud-onlyoffice-docker](https://github.com/manzolo/nextcloud-onlyoffice-docker) | Stack Nextcloud + OnlyOffice |
| [wordpress-docker-manager](https://github.com/manzolo/wordpress-docker-manager) | Gestione multi-sito WordPress con Nginx Proxy Manager |
| [ubuntu-repo-docker](https://github.com/manzolo/ubuntu-repo-docker) | Il tuo repository di pacchetti Ubuntu/Debian personale (stile PPA) |
| [docker-network-playground](https://github.com/manzolo/docker-network-playground) | Una rete intera simulata in Docker per imparare il networking |
| [docker-compose-playground](https://github.com/manzolo/docker-compose-playground) | Gestore di ambienti Docker di sviluppo: TUI, web, CLI o container |
| [imapsync-docker](https://github.com/manzolo/imapsync-docker) | imapsync in un container, per migrare caselle IMAP |

### 🛠️ Tool e automazione

| Repo | Descrizione |
|------|-------------|
| [hackrf-web](https://github.com/manzolo/hackrf-web) | La radio nel browser con un HackRF One: bande, spettro, waterfall e registrazioni; trasmette un file audio sulle bande radioamatoriali (serve la patente) |
| [garmin-activities](https://github.com/manzolo/garmin-activities) | Manzolo Fit: le attività di un orologio Garmin sfogliate come un album di foto, con mappa, calendario e statistiche, tutto in locale |
| [flow-manager](https://github.com/manzolo/flow-manager) | Flussi decisionali interattivi scritti in YAML: una domanda alla volta fino all'esito, con editor visuale ed esportazione in PDF · [🌐 Apri](https://manzolo.github.io/flow-manager/) |
| [rsync-backup](https://github.com/manzolo/rsync-backup) | Backup rsync unificato: configurazione a plugin, anteprima, dry-run e TUI |
| [private-backup](https://github.com/manzolo/private-backup) | Backup cifrato dei file privati: remoti SSH, GPG AES256, restore selettivo, rclone |
| [notevault](https://github.com/manzolo/notevault) | Knowledge base self-hosted con vault di segreti cifrati AES-256-GCM |
| [software-checker](https://github.com/manzolo/software-checker) | Tiene d'occhio le release del software e avvisa quando esce una versione nuova |
| [zsh-infra-status](https://github.com/manzolo/zsh-infra-status) · [github-dashboard](https://github.com/manzolo/github-dashboard) | Docker, Multipass e VM nel prompt zsh · dashboard GitHub da terminale |
| [BashCollection](https://github.com/manzolo/BashCollection) · [gh-pillole](https://github.com/manzolo/gh-pillole) | I miei script bash preferiti · guida pratica alla CLI gh, in italiano |
| [pc_metrics_ha](https://github.com/manzolo/pc_metrics_ha) · [PyTuyaGetDevicesLocalKey](https://github.com/manzolo/PyTuyaGetDevicesLocalKey) | Metriche del PC in Home Assistant via MQTT · local key dei dispositivi Tuya |
| [skeleton-web](https://github.com/manzolo/skeleton-web) · [ManzoloAppImage](https://github.com/manzolo/ManzoloAppImage) | Template FastAPI + React + PostgreSQL · dall'idea all'AppImage su Ubuntu |

### 🔬 Scienza e didattica

Tutti provabili subito nel browser, senza installare nulla. 👇

#### 🌌 Scienza in 3D

| Repo | Descrizione | 🌐 Demo |
|------|-------------|---------|
| [TavolaPeriodica3D](https://github.com/manzolo/TavolaPeriodica3D) | Tavola periodica interattiva 3D con orbite elettroniche animate | [Apri](https://manzolo.github.io/TavolaPeriodica3D/) |
| [SistemaSolare](https://github.com/manzolo/SistemaSolare) | Simulatore interattivo del sistema solare: pianeti, orbite e schede informative | [Apri](https://manzolo.github.io/SistemaSolare/) |
| [IfacGalaxy](https://github.com/manzolo/IfacGalaxy) | Simulatore 3D interattivo di esopianeti | [Apri](https://manzolo.github.io/IfacGalaxy/) |
| [GeoTimeVoyage](https://github.com/manzolo/GeoTimeVoyage) | Viaggio 3D in 4,6 miliardi di anni di storia della Terra | [Apri](https://manzolo.github.io/GeoTimeVoyage/) |
| [EvoTree3D](https://github.com/manzolo/EvoTree3D) | Albero filogenetico 3D della vita, da LUCA alle specie moderne | [Apri](https://manzolo.github.io/EvoTree3D/) |
| [GeneFlow3D](https://github.com/manzolo/GeneFlow3D) | DNA, RNA, trascrizione e traduzione in 3D | [Apri](https://manzolo.github.io/GeneFlow3D/) |
| [StarLife3D](https://github.com/manzolo/StarLife3D) | Ciclo di vita delle stelle in 3D interattivo | [Apri](https://manzolo.github.io/StarLife3D/) |
| [CellCycle3D](https://github.com/manzolo/CellCycle3D) | Simulatore 3D della divisione cellulare (mitosi e meiosi) | [Apri](https://manzolo.github.io/CellCycle3D/) |
| [ProteinSuite](https://github.com/manzolo/ProteinSuite) | Web app didattica su proteine, FASTA e proprietà biochimiche (IT/EN) | [Apri](https://manzolo.github.io/ProteinSuite/) |
| [MuseoScientificoVirtuale](https://github.com/manzolo/MuseoScientificoVirtuale) | Portale di esperienze scientifiche interattive | [Apri](https://manzolo.github.io/MuseoScientificoVirtuale/) |
| [quiz-didattici](https://github.com/manzolo/quiz-didattici) | Raccolta di quiz educativi interattivi | [Apri](https://manzolo.github.io/quiz-didattici/) |

#### 🔌 Elettronica al banco

| Repo | Descrizione | 🌐 Demo |
|------|-------------|---------|
| [piccolo-elettronico](https://github.com/manzolo/piccolo-elettronico) | Schede animate dei componenti elettronici, ognuna col suo laboratorio dei guasti: multimetro e oscilloscopio virtuali e «indovina il guasto». Fatto per il telefono | [Apri](https://manzolo.github.io/piccolo-elettronico/) |
| [banco-prova](https://github.com/manzolo/banco-prova) | Banco di prova: componenti, multimetro e oscilloscopio che si usano, e sbagliano, come quelli veri. 24 esercizi con varianti e un banco libero (IT/EN) | [Apri](https://manzolo.github.io/banco-prova/) |

#### 💻 Informatica interattiva (EDU)

| Repo | Descrizione | 🌐 Demo |
|------|-------------|---------|
| [NumberSimulator](https://github.com/manzolo/NumberSimulator) | Come i computer rappresentano i numeri, ogni bit passo per passo: basi, complemento a due, IEEE 754, UTF-8, 14 livelli guidati + sandbox (IT/EN) | [Apri](https://manzolo.github.io/NumberSimulator/) |
| [AssemblerSimulator](https://github.com/manzolo/AssemblerSimulator) | Impara l'assembly su una CPU didattica 16-bit: 14 livelli guidati + sandbox (IT/EN) | [Apri](https://manzolo.github.io/AssemblerSimulator/) |
| [OsSimulator](https://github.com/manzolo/OsSimulator) | Come un sistema operativo sparte il computer: gestione della memoria (allocazione + paging) e scheduling della CPU, passo per passo, 2 piani + sandbox (IT/EN) | [Apri](https://manzolo.github.io/OsSimulator/) |
| [AlgoSimulator](https://github.com/manzolo/AlgoSimulator) | Come un computer organizza e cerca i dati: strutture dati (alberi BST/AVL, heap, tabelle hash) e algoritmi su grafi (BFS, DFS, Dijkstra, A*), passo per passo, 2 piani + sandbox (IT/EN) | [Apri](https://manzolo.github.io/AlgoSimulator/) |
| [NetworkSimulator](https://github.com/manzolo/NetworkSimulator) | Impara le reti TCP/IP con pacchetti animati e comandi Linux: 14 livelli guidati + sandbox (IT/EN) | [Apri](https://manzolo.github.io/NetworkSimulator/) |
| [RegexSimulator](https://github.com/manzolo/RegexSimulator) | Impara le regex vedendole girare come automi animati: 14 livelli guidati + sandbox (IT/EN) | [Apri](https://manzolo.github.io/RegexSimulator/) |
| [SqlSimulator](https://github.com/manzolo/SqlSimulator) | Impara SQL vedendo ogni fase della query animata su un database in-memoria: 14 livelli guidati + sandbox (IT/EN) | [Apri](https://manzolo.github.io/SqlSimulator/) |
| [GitSimulator](https://github.com/manzolo/GitSimulator) | Apri il cofano di Git: object store content-addressed, SHA-1 reale, 14 livelli guidati + sandbox (IT/EN) | [Apri](https://manzolo.github.io/GitSimulator/) |
| [GitBranchingSimulator](https://github.com/manzolo/GitBranchingSimulator) | Impara i branch di git sul DAG animato: merge, rebase, cherry-pick, 14 livelli guidati + sandbox (IT/EN) | [Apri](https://manzolo.github.io/GitBranchingSimulator/) |
| [CryptoSimulator](https://github.com/manzolo/CryptoSimulator) | Impara la crittografia guardandola girare: cifrari classici, chiave pubblica/RSA e hashing, motori scritti a mano, livelli guidati + sandbox (IT/EN) | [Apri](https://manzolo.github.io/CryptoSimulator/) |
| [NeuralSimulator](https://github.com/manzolo/NeuralSimulator) | Impara le reti neurali e il pre-training degli LLM: backprop animata, attention heatmap, un Transformer giocattolo, 14 livelli guidati + sandbox (IT/EN) | [Apri](https://manzolo.github.io/NeuralSimulator/) |
| [ElectronicsSimulator](https://github.com/manzolo/ElectronicsSimulator) | Impara l'elettronica analogica guardandola lavorare: risolutore MNA + Newton-Raphson scritto a mano, fili colorati per potenziale, correnti animate, multimetro e oscilloscopio, i componenti bruciano davvero — dalla legge di Ohm al guasto da trovare con la sonda, 14 livelli guidati + sandbox (IT/EN) | [Apri](https://manzolo.github.io/ElectronicsSimulator/) |
| [AiAtlas](https://github.com/manzolo/AiAtlas) | Guida da campo interattiva all'IA moderna: token, parametri, MoE, vision/tools/thinking, calcolatore VRAM e cassetta degli attrezzi (Ollama, agenti di coding), con modalità BASE/PRO (IT/EN) | [Apri](https://manzolo.github.io/AiAtlas/) |
| [LinuxLab](https://github.com/manzolo/LinuxLab) | Impara Linux con un terminale **vero**: un kernel Linux reale gira nel browser via v86, 24 capitoli dalla prima riga di comando a un server in piedi, esercizi verificati sulla macchina (IT/EN) | [Apri](https://manzolo.github.io/LinuxLab/) |
| [SshLab](https://github.com/manzolo/SshLab) | Impara SSH con due host Linux **veri** affiancati nel browser: OpenSSH reale, 12 capitoli e 25 esercizi verificati sulle macchine (IT/EN) | [Apri](https://manzolo.github.io/SshLab/) |
| [CyberLab](https://github.com/manzolo/CyberLab) | Impara a difenderti con due host Linux **veri** affiancati nel browser (attaccante e difensore su una LAN): l'attacco è il test — scoperta delle porte, fail2ban col ban dimostrato, il filtro cieco, falle web (XSS, traversal, RCE), 11 capitoli verificati sulle macchine (IT/EN) | [Apri](https://manzolo.github.io/CyberLab/) |
| [FsLab](https://github.com/manzolo/FsLab) | La radice Linux **cartella per cartella** su un kernel vero nel browser: `/etc`, `/var/log`, `/proc`, `/dev`… ogni capitolo dice cosa c'è, cambia qualcosa e osserva l'effetto vivo, poi indaga. 14 capitoli, 41 esercizi verificati sulla macchina — «/etc è la promessa, /proc è la verità» (IT/EN) | [Apri](https://manzolo.github.io/FsLab/) |

### 🎮 Giochi

| Repo | Descrizione | Gioca |
|------|-------------|-------|
| [manzolo-rush](https://github.com/manzolo/manzolo-rush) | **Manzolo Rush**, il giochino di famiglia: endless runner 3D a tre corsie (Three.js) con corsa, salto, scivolata e sparo in tre ambienti, e i personaggi della famiglia da scegliere — anche da telefono | [Gioca](https://manzolo.github.io/manzolo-rush/) |
| [retropie-docker](https://github.com/manzolo/retropie-docker) | RetroPie in un container per il desktop Linux (Wayland), con GPU NVIDIA o senza: un'immagine sola, una cartella di dati portabile e gli emulatori scelti da un elenco | — |

---

# 🇬🇧 English

## Hi, I'm Andrea 👋

Linux, Docker, Git, local-AI and retrogaming enthusiast — I build tools, hands-on labs and containers, mostly for fun and learning (these days a lot with **Claude** and **Codex**). Based in Tuscany; at **CNR-IFAC** I run a mid-sized datacenter with two colleagues. Self-taught, by choice. Beyond code: ham radio **IU5VMO** (licence earned, station still to set up) and I write songs, mostly for myself, with [Suno](https://suno.com/@manzolo).

> 🗂️ **Interactive project menu:** [manzolo.github.io/manzolo](https://manzolo.github.io/manzolo/) — a home page of macro-topics with dedicated subpages ([🤖 AI & LLM](https://manzolo.github.io/manzolo/#/ai) · [🧪 Labs](https://manzolo.github.io/manzolo/#/labs) · [🖥️ Manzolo OS](https://manzolo.github.io/manzolo/#/apps) · [🐳 Docker](https://manzolo.github.io/manzolo/#/docker) · [🛠️ Tools](https://manzolo.github.io/manzolo/#/tools) · [🔬 Science](https://manzolo.github.io/manzolo/#/science) · [🗃️ More repos](https://manzolo.github.io/manzolo/#/more), updated live), with global search and live GitHub stars.

### 🤖 AI & LLM

I love running AI **locally**: speech recognition, voice cloning, LLM agents, document intelligence — all Dockerized, no cloud API keys required. Together these projects form the **[Local AI Lab](https://github.com/manzolo/local-ai-lab)**: they share the same conventions (`local-ai-net` network, `OLLAMA_HOST`) and compose into pipelines.

#### 🧱 Understand AI from zero

| Repo | Description |
|------|-------------|
| [MyFirstModel](https://github.com/manzolo/MyFirstModel) | My first model: build a small neural network from zero, one idea at a time, from a single number to a model that writes with PyTorch. 20 lessons with videos; the first 15 run in the page (IT/EN). Made to learn: it may contain mistakes · [🌐 Open](https://manzolo.github.io/MyFirstModel/) |

#### 🎙️ Speech & Voice

| Repo | Description |
|------|-------------|
| [openai-whisper-docker](https://github.com/manzolo/openai-whisper-docker) ![stelle](https://img.shields.io/github/stars/manzolo/openai-whisper-docker?style=flat&label=%E2%AD%90) | Docker environment for OpenAI Whisper automatic speech recognition |
| [myshell-openvoice-docker](https://github.com/manzolo/myshell-openvoice-docker) ![stelle](https://img.shields.io/github/stars/manzolo/myshell-openvoice-docker?style=flat&label=%E2%AD%90) | OpenVoice (MyShell AI) voice manipulation & conversion in Docker |
| [ai-voice-offline](https://github.com/manzolo/ai-voice-offline) | Local GPU-accelerated AI voice conversation with voice cloning |
| [ai-voice-tts](https://github.com/manzolo/ai-voice-tts) / [ai-voice-stt](https://github.com/manzolo/ai-voice-stt) | Local TTS & STT services with web UI, fully offline |
| [bark-tts-server](https://github.com/manzolo/bark-tts-server) | FastAPI HTTP service for Suno Bark TTS, Dockerized with GPU support |
| [whisper-audio-transcriber](https://github.com/manzolo/whisper-audio-transcriber) | Audio conversion + transcription pipeline with Whisper on GPU |
| [poetry-voice](https://github.com/manzolo/poetry-voice) | Poems → expressive audiobooks: LLM prosody analysis + configurable TTS |
| [uvr-docker](https://github.com/manzolo/uvr-docker) | Ultimate Vocal Remover in Docker: split vocals & instrumentals |

#### 🧠 LLM, Agents & Ollama

| Repo | Description |
|------|-------------|
| [local-ai-lab](https://github.com/manzolo/local-ai-lab) 🧠 | The hub of the local AI family: project map, shared conventions and composable pipelines |
| [local-ai-core](https://github.com/manzolo/local-ai-core) | Local AI services behind one API and one web page: semantic search and cited answers over your notes, PDFs and scans to Markdown, transcription, images and speech, all on your own GPU |
| [ollama-docker](https://github.com/manzolo/ollama-docker) | Ollama + Open WebUI with NVIDIA support: the heart of the Local AI Lab |
| [mcp-lab](https://github.com/manzolo/mcp-lab) | Model Context Protocol playground: give an LLM "arms and legs" with local tools |
| [ollama-agents](https://github.com/manzolo/ollama-agents) | Docker Compose architecture for multiple specialized AI agents |
| [ollama-actions](https://github.com/manzolo/ollama-actions) | LLM agent that reasons and executes Bash/HTTP actions safely |
| [ollama-model-train-guide](https://github.com/manzolo/ollama-model-train-guide) | Train, customize and manage Ollama models with Docker Compose · [🌐 Online guide](https://manzolo.github.io/ollama-model-train-guide/) |
| [qemu-lab-generator](https://github.com/manzolo/qemu-lab-generator) | Meta-prompt that makes any AI generate a complete working QEMU lab |
| [claude-cheatsheets](https://github.com/manzolo/claude-cheatsheets) | PDF cheatsheets for Claude Code and Claude.ai (IT/EN) · [🌐 Site](https://manzolo.github.io/claude-cheatsheets/) |
| [claude-statusline](https://github.com/manzolo/claude-statusline) | Custom Claude Code statusline: context window, git & Docker info |

#### 📄 Document Intelligence

| Repo | Description |
|------|-------------|
| [ollapdf](https://github.com/manzolo/ollapdf) | Chat with your PDFs locally via Ollama |
| [dots.ocr-docker](https://github.com/manzolo/dots.ocr-docker) | Dockerized OCR with the dots.ocr vision-language model on vLLM |
| [text-converter](https://github.com/manzolo/text-converter) | Ollama-powered text transformation to DOCX/PDF/HTML/Markdown |
| [memvid-docker](https://github.com/manzolo/memvid-docker) | Documents encoded as QR-codes in MP4, queried via Ollama |

#### 🕰️ Superseded

| Repo | What it did | Use instead |
|------|-------------|-------------|
| [fooocus-docker](https://github.com/manzolo/fooocus-docker) | Fooocus (Stable Diffusion XL) with Docker Compose | [local-ai-core](https://github.com/manzolo/local-ai-core) |
| [PDF-Chatbot-Ollama-Langchain-Docker](https://github.com/manzolo/PDF-Chatbot-Ollama-Langchain-Docker) | Chat with your PDFs via LangChain and Ollama | [local-ai-core](https://github.com/manzolo/local-ai-core) |
| [pdf2text-converter](https://github.com/manzolo/pdf2text-converter) | AI-powered PDF text extraction (FastAPI + Docker) | [local-ai-core](https://github.com/manzolo/local-ai-core) |
| [bark-docker](https://github.com/manzolo/bark-docker) | Bark (Suno) containerized: generate audio files from text | [bark-tts-server](https://github.com/manzolo/bark-tts-server) |

### 🧪 Virtualization & Hands-on Labs

| Repo | Description |
|------|-------------|
| [qemu-iso-lab](https://github.com/manzolo/qemu-iso-lab) 🆕 | Linux, BSD and Windows VMs on QEMU/KVM installed with zero clicks: 100+ JSON profiles (56 unattended, from Ubuntu 8.04 to Windows NT 4), multi-VM labs (pfSense + Pi-hole, Proxmox cluster), web and terminal dashboards, reinstalls checked by a real test matrix |
| [qemu-playground](https://github.com/manzolo/qemu-playground) | Lubuntu 26.04 and Windows 11 installed unattended, with evidence of every run: timelines, QMP screenshots and offline HTML reports. No libvirt, no root |
| [proxmox-lab](https://github.com/manzolo/proxmox-lab) · [omv-qemu-lab](https://github.com/manzolo/omv-qemu-lab) | 3-node Proxmox VE cluster on one host · OpenMediaVault NAS in a VM: RAID, failing disks and recovery |
| [ubuntu-autoinstall-builder](https://github.com/manzolo/ubuntu-autoinstall-builder) · [terraform-libvirt-playground](https://github.com/manzolo/terraform-libvirt-playground) | Wizard for Ubuntu autoinstall ISOs · local KVM VMs as infrastructure-as-code with Terraform + libvirt |
| [qlab](https://github.com/manzolo/qlab) | Plugin-based hands-on QEMU labs (DNS, firewall, RAID, LDAP, mail…) |
| [qemu-storage-lab](https://github.com/manzolo/qemu-storage-lab) | Learn mdadm RAID & LVM inside a disposable QEMU VM |
| [multipass-microk8s-cluster-demo](https://github.com/manzolo/multipass-microk8s-cluster-demo) | MicroK8s cluster demo on Multipass VMs |
| [linux-builder](https://github.com/manzolo/linux-builder) | Build a minimal Linux distro from scratch (kernel + BusyBox) |
| [qlab-plugin-cyber-lab](https://github.com/manzolo/qlab-plugin-cyber-lab) | Attack/defense qlab plugin: two VMs on an internal LAN, the attack is the test — fail2ban with a proven ban, vulnerable PHP, the Docker/FORWARD trap, mail SPF/DKIM/DMARC (replaces the archived cybersecurity-lab) |
| [qlab-plugin-systems-lab](https://github.com/manzolo/qlab-plugin-systems-lab) | Linux Systems qlab plugin: **the boot is the test** — kernel cmdline via GRUB, rescue of a broken boot from a helper VM, sysctl/modules, partitions by UUID, LUKS vs the attacker holding the disk, persistent networking, live diagnostics, and a capstone recovered from a powered-off machine (8 chapters, 104 assertions on real VMs) |
| [qlab-plugin-container-lab](https://github.com/manzolo/qlab-plugin-container-lab) | Container Lab qlab plugin: **a container is a process, and we measure it** — namespaces/cgroups by hand before Docker, immutable images, reproducible non-root builds, volumes, container DNS, security (the forbidden op really fails), the no-auth registry incident, and a multi-service Compose capstone (11 chapters) |
| More qlab plugins | [dns](https://github.com/manzolo/qlab-plugin-dns-lab) · [dhcp](https://github.com/manzolo/qlab-plugin-dhcp-lab) · [firewall](https://github.com/manzolo/qlab-plugin-firewall-lab) · [vpn](https://github.com/manzolo/qlab-plugin-vpn-lab) · [ssh](https://github.com/manzolo/qlab-plugin-ssh-lab) · [pxe](https://github.com/manzolo/qlab-plugin-pxe-lab) · [nginx](https://github.com/manzolo/qlab-plugin-nginx-lab) · [apache](https://github.com/manzolo/qlab-plugin-apache-lab) · [mail](https://github.com/manzolo/qlab-plugin-mail-lab) · [ldap](https://github.com/manzolo/qlab-plugin-ldap-lab) · [pam](https://github.com/manzolo/qlab-plugin-pam-lab) · [mysql](https://github.com/manzolo/qlab-plugin-mysql-lab) · [postgres](https://github.com/manzolo/qlab-plugin-postgres-lab) · [raid](https://github.com/manzolo/qlab-plugin-raid-lab) · [lvm](https://github.com/manzolo/qlab-plugin-lvm-lab) · [filesharing](https://github.com/manzolo/qlab-plugin-filesharing-lab) · [docker](https://github.com/manzolo/qlab-plugin-docker-lab) · [systemd](https://github.com/manzolo/qlab-plugin-systemd-lab) · [git](https://github.com/manzolo/qlab-plugin-git-lab) · [ml-network](https://github.com/manzolo/qlab-plugin-ml-network-lab) · [hello](https://github.com/manzolo/qlab-plugin-hello-lab) |
| [mailcow-multipass-lab](https://github.com/manzolo/mailcow-multipass-lab) · [multipass-*](https://github.com/manzolo/?tab=repositories&q=multipass) | Three Mailcow mail servers with integrated DNS · the Multipass lab family (MariaDB, PostgreSQL, MongoDB, Redis, ELK, GNS3, Rust, RDP…) |

#### 🕰️ Superseded

| Repo | What it did | Use instead |
|------|-------------|-------------|
| [kvm-lab](https://github.com/manzolo/kvm-lab) | My KVM/libvirt lab: a single VM registry, ISOs with built-in autoinstall, hands-off installs | [qemu-iso-lab](https://github.com/manzolo/qemu-iso-lab) |

### 🖥️ Manzolo OS & Programs

| Repo | Description |
|------|-------------|
| [manzolo-os](https://github.com/manzolo/manzolo-os) | A small personal Linux that starts in seconds and carries only what it needs, on Debian, Ubuntu or Arch: Debian-based live ISOs to try without touching the PC, disk files for Ventoy with the other two, and the notes to make your own. On its way to 1.0 |
| [manzolo-commander](https://github.com/manzolo/manzolo-commander) | Two-panel file manager after Midnight Commander, but graphical: previews, archives, bookmarks and plugins. C and GTK3, for Linux and Windows |
| [manzolo-notepad](https://github.com/manzolo/manzolo-notepad) | Minimal text editor: tabs, syntax colours, two files side by side, column selection. C and GTK3, for Linux and Windows |
| [manzolo-icons](https://github.com/manzolo/manzolo-icons) | The Manzolo icon theme for small GTK programs, light and dark: hand-written SVG |
| [manzolo-pe](https://github.com/manzolo/manzolo-pe) | Your own WinPE built from scratch with Microsoft's free ADK: one script, a bootable ISO (BIOS, UEFI, Ventoy) with a desktop and tools to find out what is wrong with a PC that does not start |
| [manzolo-pe-shell](https://github.com/manzolo/manzolo-pe-shell) | A small shell for Windows PE: desktop, taskbar and Start menu in one 40 KB program |

### 🐳 Docker Tools

| Repo | Description |
|------|-------------|
| [cisco-packet-tracer-docker](https://github.com/manzolo/cisco-packet-tracer-docker) | Cisco Packet Tracer in a container |
| [nextcloud-onlyoffice-docker](https://github.com/manzolo/nextcloud-onlyoffice-docker) | Nextcloud + OnlyOffice stack |
| [wordpress-docker-manager](https://github.com/manzolo/wordpress-docker-manager) | Manage multiple WordPress instances with Nginx Proxy Manager |
| [ubuntu-repo-docker](https://github.com/manzolo/ubuntu-repo-docker) | Your own PPA-like Ubuntu/Debian package repository |
| [docker-network-playground](https://github.com/manzolo/docker-network-playground) | A whole network simulated in Docker to learn networking |
| [docker-compose-playground](https://github.com/manzolo/docker-compose-playground) | Manager for Docker dev environments: TUI, web, CLI or container |
| [imapsync-docker](https://github.com/manzolo/imapsync-docker) | imapsync in a container, to migrate IMAP mailboxes |

### 🛠️ Tools & Automation

| Repo | Description |
|------|-------------|
| [hackrf-web](https://github.com/manzolo/hackrf-web) | The radio in your browser with a HackRF One: bands, spectrum, waterfall and recordings; transmits an audio file on the amateur bands (licence needed) |
| [garmin-activities](https://github.com/manzolo/garmin-activities) | Manzolo Fit: browse the activities of a Garmin watch like a photo roll, with map, calendar and statistics, all local |
| [flow-manager](https://github.com/manzolo/flow-manager) | Interactive decision flows written in YAML: one question at a time down to the outcome, with a visual builder and PDF export · [🌐 Open](https://manzolo.github.io/flow-manager/) |
| [rsync-backup](https://github.com/manzolo/rsync-backup) | Unified rsync backup: plugin-based config, preview, dry-run and TUI |
| [private-backup](https://github.com/manzolo/private-backup) | Encrypted backup of private files: SSH remotes, GPG AES256, selective restore, rclone |
| [notevault](https://github.com/manzolo/notevault) | Self-hosted knowledge base with an AES-256-GCM encrypted secrets vault |
| [software-checker](https://github.com/manzolo/software-checker) | Tracks software releases and notifies you when a new version is out |
| [zsh-infra-status](https://github.com/manzolo/zsh-infra-status) · [github-dashboard](https://github.com/manzolo/github-dashboard) | Docker, Multipass and VMs in your zsh prompt · terminal dashboard for GitHub |
| [BashCollection](https://github.com/manzolo/BashCollection) · [gh-pillole](https://github.com/manzolo/gh-pillole) | My favourite bash scripts · a practical gh CLI guide (Italian) |
| [pc_metrics_ha](https://github.com/manzolo/pc_metrics_ha) · [PyTuyaGetDevicesLocalKey](https://github.com/manzolo/PyTuyaGetDevicesLocalKey) | PC metrics in Home Assistant via MQTT · local key of Tuya devices |
| [skeleton-web](https://github.com/manzolo/skeleton-web) · [ManzoloAppImage](https://github.com/manzolo/ManzoloAppImage) | FastAPI + React + PostgreSQL template · from idea to AppImage on Ubuntu |

### 🔬 Science & Education

All playable right in your browser, nothing to install. 👇

#### 🌌 Science in 3D

| Repo | Description | 🌐 Demo |
|------|-------------|---------|
| [TavolaPeriodica3D](https://github.com/manzolo/TavolaPeriodica3D) | Interactive 3D periodic table with animated electron orbits | [Open](https://manzolo.github.io/TavolaPeriodica3D/) |
| [SistemaSolare](https://github.com/manzolo/SistemaSolare) | Interactive solar-system simulator: planets, orbits and info cards | [Open](https://manzolo.github.io/SistemaSolare/) |
| [IfacGalaxy](https://github.com/manzolo/IfacGalaxy) | Interactive 3D exoplanet simulator | [Open](https://manzolo.github.io/IfacGalaxy/) |
| [GeoTimeVoyage](https://github.com/manzolo/GeoTimeVoyage) | 3D journey through 4.6 billion years of Earth's history | [Open](https://manzolo.github.io/GeoTimeVoyage/) |
| [EvoTree3D](https://github.com/manzolo/EvoTree3D) | Interactive 3D phylogenetic tree of life, from LUCA to modern species | [Open](https://manzolo.github.io/EvoTree3D/) |
| [GeneFlow3D](https://github.com/manzolo/GeneFlow3D) | 3D visualization of DNA, RNA, transcription and translation | [Open](https://manzolo.github.io/GeneFlow3D/) |
| [StarLife3D](https://github.com/manzolo/StarLife3D) | Interactive 3D stellar life-cycle viewer | [Open](https://manzolo.github.io/StarLife3D/) |
| [CellCycle3D](https://github.com/manzolo/CellCycle3D) | Interactive 3D cell-division simulator (mitosis & meiosis) | [Open](https://manzolo.github.io/CellCycle3D/) |
| [ProteinSuite](https://github.com/manzolo/ProteinSuite) | Educational web app for proteins, FASTA and biochemical properties (IT/EN) | [Open](https://manzolo.github.io/ProteinSuite/) |
| [MuseoScientificoVirtuale](https://github.com/manzolo/MuseoScientificoVirtuale) | Portal of interactive science experiences | [Open](https://manzolo.github.io/MuseoScientificoVirtuale/) |
| [quiz-didattici](https://github.com/manzolo/quiz-didattici) | Collection of interactive educational quizzes | [Open](https://manzolo.github.io/quiz-didattici/) |

#### 🔌 Electronics at the bench

| Repo | Description | 🌐 Demo |
|------|-------------|---------|
| [piccolo-elettronico](https://github.com/manzolo/piccolo-elettronico) | Animated cards of the electronic components, each with its own fault lab: virtual multimeter and oscilloscope, and «guess the fault». Made for phones (Italian) | [Open](https://manzolo.github.io/piccolo-elettronico/) |
| [banco-prova](https://github.com/manzolo/banco-prova) | Test bench: components, a multimeter and an oscilloscope that work, and go wrong, like the real ones. 24 exercises with variants and a free bench (IT/EN) | [Open](https://manzolo.github.io/banco-prova/) |

#### 💻 Interactive Computer Science (EDU)

| Repo | Description | 🌐 Demo |
|------|-------------|---------|
| [NumberSimulator](https://github.com/manzolo/NumberSimulator) | How computers represent numbers, every bit step by step: bases, two's complement, IEEE 754, UTF-8, 14 guided levels + sandbox (IT/EN) | [Open](https://manzolo.github.io/NumberSimulator/) |
| [AssemblerSimulator](https://github.com/manzolo/AssemblerSimulator) | Learn assembly on a 16-bit educational CPU: 14 guided levels + sandbox (IT/EN) | [Open](https://manzolo.github.io/AssemblerSimulator/) |
| [OsSimulator](https://github.com/manzolo/OsSimulator) | How an OS shares the computer: memory management (allocation + paging) and CPU scheduling, step by step, 2 floors + sandbox (IT/EN) | [Open](https://manzolo.github.io/OsSimulator/) |
| [AlgoSimulator](https://github.com/manzolo/AlgoSimulator) | How a computer organises and searches data: data structures (BST/AVL trees, heaps, hash tables) and graph algorithms (BFS, DFS, Dijkstra, A*), step by step, 2 floors + sandbox (IT/EN) | [Open](https://manzolo.github.io/AlgoSimulator/) |
| [NetworkSimulator](https://github.com/manzolo/NetworkSimulator) | Learn TCP/IP networking with animated packets and Linux-style commands: 14 guided levels + sandbox (IT/EN) | [Open](https://manzolo.github.io/NetworkSimulator/) |
| [RegexSimulator](https://github.com/manzolo/RegexSimulator) | Learn regex by watching them run as animated automata: 14 guided levels + sandbox (IT/EN) | [Open](https://manzolo.github.io/RegexSimulator/) |
| [SqlSimulator](https://github.com/manzolo/SqlSimulator) | Learn SQL by watching each query phase animate on an in-memory database: 14 guided levels + sandbox (IT/EN) | [Open](https://manzolo.github.io/SqlSimulator/) |
| [GitSimulator](https://github.com/manzolo/GitSimulator) | Open the hood on Git: content-addressed object store, real SHA-1, 14 guided levels + sandbox (IT/EN) | [Open](https://manzolo.github.io/GitSimulator/) |
| [GitBranchingSimulator](https://github.com/manzolo/GitBranchingSimulator) | Learn git branching on an animated commit DAG: merge, rebase, cherry-pick, 14 guided levels + sandbox (IT/EN) | [Open](https://manzolo.github.io/GitBranchingSimulator/) |
| [CryptoSimulator](https://github.com/manzolo/CryptoSimulator) | Learn cryptography by watching it run: classic ciphers, public-key/RSA and hashing, hand-written engines, guided levels + sandbox (IT/EN) | [Open](https://manzolo.github.io/CryptoSimulator/) |
| [NeuralSimulator](https://github.com/manzolo/NeuralSimulator) | Learn neural networks and LLM pre-training: animated backprop, attention heatmaps, a toy Transformer, 14 guided levels + sandbox (IT/EN) | [Open](https://manzolo.github.io/NeuralSimulator/) |
| [ElectronicsSimulator](https://github.com/manzolo/ElectronicsSimulator) | Learn analog electronics by watching it work: a hand-written MNA + Newton-Raphson solver, wires coloured by potential, animated currents, multimeter and oscilloscope, parts that really burn — from Ohm's law to finding the broken part with a probe, 14 guided levels + sandbox (IT/EN) | [Open](https://manzolo.github.io/ElectronicsSimulator/?lang=en) |
| [AiAtlas](https://github.com/manzolo/AiAtlas) | Interactive field guide to modern AI: tokens, parameters, MoE, vision/tools/thinking, a VRAM calculator and a toolbox (Ollama, coding agents), with BASE/PRO depth (IT/EN) | [Open](https://manzolo.github.io/AiAtlas/) |
| [LinuxLab](https://github.com/manzolo/LinuxLab) | Learn Linux with a **real** terminal: a real Linux kernel runs in your browser via v86, 24 chapters from your first command line to a running server, exercises checked on the machine itself (IT/EN) | [Open](https://manzolo.github.io/LinuxLab/?lang=en) |
| [SshLab](https://github.com/manzolo/SshLab) | Learn SSH with two **real** Linux hosts side by side in the browser: real OpenSSH, 12 chapters and 25 exercises checked on the machines (IT/EN) | [Open](https://manzolo.github.io/SshLab/?lang=en) |
| [CyberLab](https://github.com/manzolo/CyberLab) | Learn to defend with two **real** Linux hosts side by side in the browser (attacker and defender on a LAN): the attack is the test — port discovery, fail2ban with a proven ban, the blind filter, web flaws (XSS, traversal, RCE), 11 chapters checked on the machines (IT/EN) | [Open](https://manzolo.github.io/CyberLab/?lang=en) |
| [FsLab](https://github.com/manzolo/FsLab) | The Linux root **one directory at a time** on a real kernel in the browser: `/etc`, `/var/log`, `/proc`, `/dev`… each chapter says what is there, changes something and observes the live effect, then investigates. 14 chapters, 41 exercises checked on the machine — "/etc is the promise, /proc is the truth" (IT/EN) | [Open](https://manzolo.github.io/FsLab/) |

### 🎮 Games

| Repo | Description | Play |
|------|-------------|------|
| [manzolo-rush](https://github.com/manzolo/manzolo-rush) | **Manzolo Rush**, the family game: a three-lane 3D endless runner (Three.js) with running, jumping, sliding and shooting across three worlds, starring the family as playable characters — phone-friendly too | [Play](https://manzolo.github.io/manzolo-rush/) |
| [retropie-docker](https://github.com/manzolo/retropie-docker) | RetroPie in a container for the Linux desktop (Wayland), with or without an NVIDIA GPU: one image, one portable data directory and emulators picked from a list | — |

---

## 📊 Stats

![Andrea's GitHub stats](https://github-readme-stats.vercel.app/api?username=manzolo&show_icons=true&theme=transparent)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=manzolo&layout=compact&theme=transparent)
