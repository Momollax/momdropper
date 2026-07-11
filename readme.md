# EXERCICE: Dropper Architecture — Complete Techniques & Mechanisms

**École 2600 · Offensive Security Course — v4.0**

## Objectif

Concevoir et implémenter une **architecture modulaire, extensible et testable** d’un dropper en **Rust**, en respectant les bonnes pratiques du langage (ownership, traits, error handling, zéro cost abstraction, etc.).

## Contraintes obligatoires

- Architecture **modulaire** et orientée "plugin-like"
- Utilisation intensive de **Traits** pour l’abstraction
- Tests unitaires complets sur la partie **Delivery**
- Code safe, idiomatique Rust, bien documenté et sans `unsafe` sauf si explicitement justifié
- Configuration externe pour activer/désactiver les techniques

## Phases à implémenter

Pour **chaque phase**, implémentez **entre 1 et 3 techniques** :

1. **Reconnaissance / Environment Check**
2. **Delivery** (téléchargement / chargement du payload)
3. **Installation / Injection**
4. **Persistence**
5. **Anti-Analysis & Evasion** *(fortement recommandé)*
6. **Cleanup / Self-Removal** *(optionnel)*

# Architecture Offensive — Trois couches distinctes
 
## 1. DROPPER — Périmètre de l'exercice
 
**Arguments attendus en entrée :**
- `--url <URL>` : URL de téléchargement du payload
- `--key <AES-256-key>` : Clé de déchiffrement du payload
- `--ip <C2-IP>` : IP/domaine du C2 de base
- `--timeout <seconds>` : Timeout de connexion (optionnel)
- `--no-persist` : Désactiver la persistence simple (flag booléen, optionnel)
```mermaid
flowchart TD
    %%═══════════════════════════════════════════════════════════════
    %% PHASE 1 — DELIVERY VECTOR
    %%═══════════════════════════════════════════════════════════════
    subgraph PH1["① DELIVERY VECTOR"]
        direction LR
        EP["Entry Point<br/>Stage 0 stub<br/>Polymorphic · Signed if possible<br/>Minimal footprint on disk"]
        D1["Container<br/>ZIP · ISO · IMG · LNK · VHD<br/>HTML Smuggling · SFX archive<br/>MOTW bypass · Zone.ID strip<br/>CAB self-extract"]
        D2["Malicious Document<br/>VBA macro · XLM 4.0 · XLSB<br/>PDF JS · OneNote embed<br/>RTF exploit · DOCX remote template<br/>VBA Stomping · VBA Purging"]
        D3["Steganography / Polyglot<br/>LSB pixel data · IDAT PNG chunk<br/>ID3 audio tag · EXIF metadata<br/>Appended data after EOF marker<br/>Valid in two formats simultaneously"]
        D4["Legitimate App Abuse<br/>DLL Sideloading · MSI abuse<br/>CI/CD pipeline poisoning<br/>Fake update · ClickOnce<br/>Zoom / Teams / VPN CVE exploit"]
        D5["Social Engineering<br/>Spearphishing · BEC · Vishing<br/>AiTM: EvilGinx2 · Modlishka<br/>Browser-in-the-Browser BitB<br/>QR phishing · OAuth Consent Grant"]
        D6["Physical / HID<br/>BadUSB · Rubber Ducky<br/>O.MG Cable · LAN Turtle<br/>Thunderbolt DMA PCILeech<br/>FireWire IEEE 1394 DMA"]
        
        EP --> D1
        EP --> D2
        EP --> D3
        EP --> D4
        EP --> D5
        EP --> D6
    end
 
    %%═══════════════════════════════════════════════════════════════
    %% PHASE 2 — FIRST STAGE STUB & UNPACK
    %%═══════════════════════════════════════════════════════════════
    subgraph PH2["② FIRST STAGE STUB & UNPACKING"]
        direction LR
        S1["Stage 0 Stub<br/>Minimal inline code<br/>No imports visible<br/>No strings in plaintext<br/>Self-contained PIC shellcode"]
        U1["Layer 1 — Outer Shell<br/>XOR / ROL decode<br/>Key derived from env hostname hash<br/>Exposes encrypted Layer 2 blob"]
        U2["Layer 2 — Packer<br/>AES-256-CBC decrypt<br/>Key + IV embedded obfuscated<br/>Exposes compressed core"]
        U3["Layer 3 — Core Loader<br/>LZ4 / zstd decompress<br/>Reflective PE map in memory<br/>Wipe decrypt key from RAM<br/>Never touches disk"]
        S2["Core Dropper<br/>Position-Independent Code<br/>All imports resolved via API Hash<br/>PEB walk: no LoadLibrary call<br/>Manual PE map: no Windows loader"]
        
        S1 --> U1 --> U2 --> U3 --> S2
    end
 
    %%═══════════════════════════════════════════════════════════════
    %% PHASE 3 — PRE-FLIGHT QUICK CHECKS
    %%═══════════════════════════════════════════════════════════════
    subgraph PH3["③ PRE-FLIGHT — QUICK CHEAP CHECKS"]
        direction LR
        QC["Quick Check Engine<br/>Fail-fast: &lt;50ms<br/>No network · No disk I/O"]
        QC1["Obvious Sandbox Signals<br/>CPUID ECX bit 31 set?<br/>RAM &lt; 2 GB?<br/>CPU cores = 1?<br/>Screen res = 800x600?<br/>Process: wireshark · procmon · x32dbg<br/>MAC prefix: VMware/VBox/QEMU?"]
        QC2["Debugger Presence<br/>IsDebuggerPresent PEB.BeingDebugged<br/>PEB.NtGlobalFlag = 0x70<br/>Heap flags: 0x40000060<br/>NtQueryInformationProcess Class 7<br/>DR0-DR3 hardware breakpoints set?"]
        QC3["Process Parent Check<br/>Parent PID = expected shell?<br/>If parent = cscript/wscript/mshta: OK<br/>If parent = winword/excel: OK<br/>If parent = unknown: suspect — sleep"]
        
        QC --> QC1
        QC --> QC2
        QC --> QC3
    end
 
    QSAFE{"Quick checks<br/>passed?"}
    QDORMANT["Short Dormancy<br/>Sleep 30-120 min jitter<br/>Simulate benign HTTP GET<br/>Retry counter +1<br/>Max 3 retries → self-delete"]
 
    %%═══════════════════════════════════════════════════════════════
    %% PHASE 4 — DEEP ENVIRONMENT FINGERPRINT
    %%═══════════════════════════════════════════════════════════════
    subgraph PH4["④ DEEP ENVIRONMENT FINGERPRINT"]
        direction LR
        DF["Deep Fingerprint<br/>Builds CTX struct in memory<br/>Encrypted · Never written to disk<br/>Feeds all downstream decisions"]
        DF1["Hardware & Timing<br/>CPUID leaf 0x40000000 hypervisor<br/>RDTSC delta: &lt; threshold = VM<br/>GPU: Direct3D feature level<br/>Disk: WMI size &lt; 80GB?<br/>Physical CPU model vs VM<br/>Hardware serial: all zeros?"]
        DF2["EDR / AV Cartography<br/>NTDLL export scan: hooks present?<br/>Which functions are hooked?<br/>Process list → known EDR names<br/>CrowdStrike: CSFalcon<br/>Defender: MsMpEng · WdNisSvc<br/>SentinelOne: SentinelAgent<br/>Elastic: elastic-endpoint<br/>Minifilter list: fltMC filters<br/>PPL level of LSASS<br/>ETW providers: logman query<br/>ALPC port names enumeration<br/>Kernel callbacks: PsSetLoad*"]
        DF3["Privilege & Context<br/>Token: IsAdmin? SeDebugPriv?<br/>Integrity level: Med/High/System<br/>Domain member or standalone?<br/>OS Build + KB patch level<br/>Installed software fingerprint<br/>Hostname pattern: CORP-/DC-/WKSTN-<br/>Language + timezone CIS exclusion<br/>LAPS deployed? SCCM running?<br/>Active directory reachable?"]
        DF4["User Behavior Signals<br/>Mouse trajectory: real movement?<br/>Keyboard: any real keystrokes?<br/>Browser history: &gt; 100 entries?<br/>Recent files: &gt; 10 entries?<br/>Clipboard: non-empty content?<br/>Uptime &gt; 30 min?<br/>Active windows: &gt; 3?<br/>Business hours: 08:00-19:00?"]
        DF5["Network Context<br/>External IP → geo lookup DNS<br/>Corporate proxy detected?<br/>DNS suffix: internal domain?<br/>Network interfaces: VPN adapter?<br/>ARP table: active hosts &gt; 5?<br/>Firewall outbound: test port 443<br/>Test port 53 UDP DNS available?"]
        
        DF --> DF1
        DF --> DF2
        DF --> DF3
        DF --> DF4
        DF --> DF5
    end
 
    DSAFE{"Environment<br/>legit target?"}
    DDORMANT["Long Dormancy<br/>Adaptive sleep 2h-48h + jitter<br/>Time-bomb: resume at specific date<br/>Forked child holds sleep<br/>Fiber-based sleep harder to detect<br/>Fake benign traffic during wait<br/>Auto-delete if never triggered in 7d"]
 
    %%═══════════════════════════════════════════════════════════════
    %% PHASE 5 — SIMPLE TECHNIQUE SELECTION (dropper version)
    %%═══════════════════════════════════════════════════════════════
    subgraph PH5["⑤ SIMPLE TECHNIQUE SELECTION"]
        direction LR
        TSE["Technique Decision Engine<br/>Reads basic CTX<br/>Decides: direct inject vs C2"]
        TSE1["Injection Path Decision<br/>Is SYSTEM? → svchost.exe<br/>Is Admin? → explorer.exe<br/>Is User? → self-inject"]
        TSE2["C2 Channel Check<br/>443 open? → HTTPS primary<br/>53 open? → DNS fallback<br/>All blocked? → dormancy"]
        
        TSE --> TSE1
        TSE --> TSE2
    end
 
    %%═══════════════════════════════════════════════════════════════
    %% PHASE 10 — SIMPLE PERSISTENCE (dropper version)
    %%═══════════════════════════════════════════════════════════════
    subgraph PH10["⑩ SIMPLE PERSISTENCE — config.persist flag"]
        direction LR
        PER["Persistence Module<br/>Config-gated<br/>Privilege-aware"]
        PER1["High Privilege<br/>Run registry key<br/>Scheduled Task SYSTEM<br/>Service Binary"]
        PER2["Low / Medium Privilege<br/>Run / RunOnce registry key<br/>Startup folder LNK<br/>Scheduled Task user context"]
    
        PER --> PER1
        PER --> PER2
    end
 
    %%═══════════════════════════════════════════════════════════════
    %% PHASE 12 — CLEANUP & HANDOFF
    %%═══════════════════════════════════════════════════════════════
    subgraph PH12["⑫ DROPPER CLEANUP & HANDOFF"]
        direction LR
        CLN["Cleanup & Handoff Sequence"]
        CLN1["Memory Cleanup<br/>Scrub all dropper pages RtlZeroMemory<br/>Free decrypt key material<br/>Free CTX struct zeroed first<br/>Scrub stack frames<br/>Scrub heap allocations<br/>Unmap dropper PE"]
        CLN2["Trace Cleanup<br/>Self-delete: rename to temp<br/>MoveFileEx DELAY_UNTIL_REBOOT<br/>Clear Prefetch entry<br/>Clear Amcache entry<br/>Timestamp any created files"]
        CLN3["Handoff<br/>Payload owns execution<br/>Dropper context fully erased<br/>Payload signals C2: Stage 2 active<br/>Dropper code unreachable"]
        
        CLN --> CLN1 --> CLN2 --> CLN3
    end
 
    FINAL["Stage 2 Agent Active<br/>In memory · No disk artifact<br/>C2 channel live · CTX handed off<br/>Dropper fully erased"]
 
    %%═══════════════════════════════════════════════════════════════
    %% CONTROL FLOW
    %%═══════════════════════════════════════════════════════════════
    EP --> S1
    S2 --> QC
    QC --> QSAFE
    
    QSAFE -->|"No"|QDORMANT
    QDORMANT -->|"Retry"|QC
    
    QSAFE -->|"Yes"|DF
    DF --> DSAFE
    
    DSAFE -->|"No"|DDORMANT
    DDORMANT -->|"Retry"|DF
    
    DSAFE -->|"Yes"|TSE
    TSE --> PH10
    PH10 --> CLN
    CLN --> FINAL
 
    %%═══════════════════════════════════════════════════════════════
    %% STYLES
    %%═══════════════════════════════════════════════════════════════
    style PH1 fill:#c0392b,color:#fff
    style S1 fill:#e67e22,color:#fff
    style S2 fill:#e67e22,color:#fff
    style QC fill:#d35400,color:#fff
    style QSAFE fill:#2c3e50,color:#fff
    style QDORMANT fill:#626567,color:#fff
    style DF fill:#d35400,color:#fff
    style DSAFE fill:#2c3e50,color:#fff
    style DDORMANT fill:#626567,color:#fff
    style TSE fill:#8e44ad,color:#fff
    style PH10 fill:#f39c12,color:#fff
    style CLN fill:#616a6b,color:#fff
    style FINAL fill:#1a1a2e,color:#fff
```
 
---
 
## 2. C2 & EVASION AVANCÉE — Au-delà du dropper
 
**Arguments attendus en entrée :**
- `--driver <path.sys>` : Driver vulnérable pour BYOVD
- `--edr-bypass <mode>` : Mode d'évasion EDR (ntdll_refresh, syscalls_direct, etc.)
- `--c2-domain <domain>` : Domaine C2 primaire
- `--c2-key <AES-key>` : Clé de chiffrement C2
- `--dga-seed <seed>` : Seed pour DGA
- `--dead-drop-url <url>` : URL dead-drop (Pastebin/GitHub)
- `--beacon-interval <seconds>` : Intervalle beacon
- `--operator-key <ed25519-pub>` : Clé publique Ed25519 opérateur
- `--module-key <key>` : Clé de déchiffrement modules
- `--inject-method <name>` : Méthode d'injection (hollowing, doppelgänging, etc.)
- `--target-process <name>` : Processus cible injection
- `--persist-method <name>` : Méthode persistence (wmi, ssp, service)
- `--persist-name <artifact>` : Nom de l'artefact persistence
- `--jitter <ms>` : Jitter pour timing obfuscation
```mermaid
flowchart TD
    %%═══════════════════════════════════════════════════════════════
    %% PHASE 5 — FULL TECHNIQUE SELECTION ENGINE
    %%═══════════════════════════════════════════════════════════════
    subgraph PH5["⑤ TECHNIQUE SELECTION ENGINE — CTX-driven decisions"]
        direction LR
        TSE["Technique Selection Engine<br/>Reads full CTX struct<br/>Outputs ordered technique list"]
        
        TSE1["EDR Bypass Route<br/>─────────────────<br/>No EDR detected:<br/>Standard API calls OK<br/>─────────────────<br/>Defender only:<br/>AMSI patch + ETW patch<br/>─────────────────<br/>CrowdStrike Falcon:<br/>Fresh NTDLL map + indirect syscalls<br/>─────────────────<br/>SentinelOne PPL:<br/>BYOVD required first<br/>─────────────────<br/>Multiple / unknown:<br/>Full chain: BYOVD + fresh NTDLL<br/>+ indirect syscalls + ETW + AMSI"]
        
        TSE2["Privilege Route<br/>─────────────────<br/>SYSTEM / High integrity:<br/>Kernel techniques available<br/>BYOVD if EDR PPL-protected<br/>Token duplication direct<br/>─────────────────<br/>Medium integrity user:<br/>UAC bypass required<br/>User-mode injection only<br/>No kernel driver loading<br/>─────────────────<br/>Low integrity:<br/>Very limited options<br/>Escape sandbox first<br/>AppContainer bypass if applicable"]
        
        TSE3["Injection Target Route<br/>─────────────────<br/>Long-lived system process:<br/>svchost.exe select instances<br/>lsass.exe risky flagged<br/>spoolsv.exe<br/>─────────────────<br/>User-space target:<br/>Browser child process<br/>Office process<br/>Explorer.exe<br/>─────────────────<br/>Self-injection:<br/>New suspended process<br/>Spawn + hollow<br/>Doppelgänging TxF"]
        
        TSE4["C2 Channel Route<br/>─────────────────<br/>Port 443 open:<br/>HTTPS primary<br/>─────────────────<br/>443 blocked, 53 open:<br/>DNS-over-HTTPS DoH<br/>─────────────────<br/>All filtered:<br/>DNS TXT fallback<br/>ICMP covert channel<br/>─────────────────<br/>All blocked:<br/>Dead drop polling only<br/>Pastebin / GitHub Gist"]
        
        TSE --> TSE1
        TSE --> TSE2
        TSE --> TSE3
        TSE --> TSE4
    end
 
    %%═══════════════════════════════════════════════════════════════
    %% PHASE 6 — DEFENSE EVASION
    %%═══════════════════════════════════════════════════════════════
    subgraph PH6["⑥ DEFENSE EVASION — ordered execution"]
        direction LR
        EV["Evasion Sequencer<br/>Ordered steps<br/>Abort if critical step fails"]
        
        EV1["Step 1 — BYOVD if needed<br/>Load signed vulnerable driver<br/>Capcom.sys · gdrv.sys · RTCore64<br/>DBUtil_2_3 · mhyprot2.sys<br/>Kernel write primitive acquired<br/>Disable PPL on LSASS<br/>Patch EDR kernel callbacks<br/>Remove EDR minifilter registration"]
        
        EV2["Step 2 — NTDLL Refresh<br/>Map fresh NTDLL from disk<br/>Overwrite hooked stubs in memory<br/>Method A: NtOpenFile + NtCreateSection<br/>Method B: Manual PE map from KnownDLLs<br/>Method C: Copy from suspended process<br/>Verify: re-scan for remaining hooks"]
        
        EV3["Step 3 — Syscall Bypass<br/>Hell's Gate: read syscall ID from NTDLL<br/>Tartarus Gate: handle hooked stubs<br/>SysWhispers3: per-function stub gen<br/>Heaven's Gate: x86→x64 far call<br/>All sensitive alloc/exec via raw syscall<br/>No call to hooked ntdll functions"]
        
        EV4["Step 4 — Telemetry Suppression<br/>ETW patch: NtTraceEvent ret stub<br/>ETW provider: EtwEventWrite patch<br/>AMSI: AmsiScanBuffer ret+0 patch<br/>AMSI: AmsiOpenSession stub<br/>CLR ETW: bypass for .NET assembly<br/>Sysmon: if PPL not active → unload"]
        
        EV5["Step 5 — Call Stack & Timing<br/>Call Stack Spoofing: synthetic frames<br/>PPID Spoofing: spawn via CreateProcess<br/>Return Address Spoofing<br/>Sleep obfuscation: encrypt .text<br/>during sleep Ekko / Foliage<br/>Jitter all timing: no fixed intervals"]
        
        EV --> EV1 --> EV2 --> EV3 --> EV4 --> EV5
    end
 
    EVSAFE{"Evasion<br/>complete?"}
    EVRETRY["Partial Evasion Retry<br/>Report partial status to C2<br/>Request alternate technique params<br/>Attempt next bypass variant<br/>If all variants exhausted:<br/>Operate in degraded stealth mode<br/>Or abort + self-delete if risk too high"]
 
    %%═══════════════════════════════════════════════════════════════
    %% PHASE 7 — C2 RESOLUTION
    %%═══════════════════════════════════════════════════════════════
    subgraph PH7["⑦ C2 RESOLUTION — multi-layer fallback"]
        direction LR
        C2R["C2 Resolution Engine<br/>Multi-layer decrypt<br/>of embedded config"]
        
        C2R1["Primary C2<br/>HTTPS to hardcoded domain<br/>JA3/JA3S spoofed Chrome profile<br/>Malleable profile: mimics Office365<br/>Domain Fronting via CDN if needed<br/>Custom TLS fingerprint<br/>Beacon: random interval + jitter"]
        
        C2R2["Fallback: Dead Drops<br/>Pastebin → parse specific format<br/>GitHub Gist → specific account<br/>DNS TXT record known domain<br/>Blockchain OP_RETURN ETH/BTC<br/>Notion page · Google Doc<br/>MS Graph API OneDrive file<br/>Parse → extract encrypted C2 addr"]
        
        C2R3["Last Resort: DGA<br/>Seed: date + hostname hash<br/>Generate 1000 candidate domains<br/>Probe each via DNS A record<br/>First responsive → attempt C2<br/>DoH 1.1.1.1/dns-query if DNS blocked"]
        
        C2R4["C2 Comms Protocol<br/>All traffic: AES-256-CBC + HMAC<br/>Custom header mimicry<br/>HTTP/2 or WebSocket if available<br/>gRPC tunnel as alternative<br/>Beacon: send encrypted CTX fingerprint<br/>Receive: encrypted config + module list"]
        
        C2R --> C2R1
        C2R --> C2R2
        C2R --> C2R3
        C2R1 --> C2R4
        C2R2 --> C2R4
        C2R3 --> C2R4
    end
 
    C2SAFE{"C2 reachable<br/>& authenticated?"}
    C2RETRY["C2 Retry Logic<br/>Sleep exponential: 5m→10m→30m→2h<br/>Rotate through all fallback channels<br/>If operator sends kill: self-delete<br/>If max retries: long dormancy 24-72h<br/>Then retry full C2 resolution sequence"]
 
    %%═══════════════════════════════════════════════════════════════
    %% PHASE 8 — CONFIG & MODULE RECEPTION
    %%═══════════════════════════════════════════════════════════════
    subgraph PH8["⑧ CONFIG RECEPTION & OPERATOR VALIDATION"]
        direction LR
        CFG["Config & Module Reception"]
        
        CFG1["Receive Operator Config<br/>Human-in-the-Loop validation<br/>Operator reviews CTX fingerprint<br/>Decides: proceed / abort / sleep<br/>Sends signed config blob back<br/>Config includes: targets · modules<br/>timing · persistence yes/no · privesc path"]
        
        CFG2["Config Contents encrypted<br/>Target injection process<br/>C2 beacon interval + jitter<br/>Presistence: enabled / method<br/>Privesc: required / method<br/>Anti-forensics: level 1-3<br/>Module list: which plugins to load<br/>Payload URL + expected hash<br/>Payload decrypt key ephemeral<br/>Self-destruct date"]
        
        CFG3["Module Download<br/>Receive plugin blobs on demand<br/>Each plugin: encrypted + signed<br/>Verify HMAC before any exec<br/>Load in isolated memory region<br/>Rollback if integrity check fails<br/>Plugins never written to disk"]
        
        CFG --> CFG1 --> CFG2 --> CFG3
    end
 
    %%═══════════════════════════════════════════════════════════════
    %% PHASE 9 — ADVANCED MEMORY PREPARATION & INJECTION
    %%═══════════════════════════════════════════════════════════════
    subgraph PH9["⑨ MEMORY PREPARATION & PROCESS INJECTION"]
        direction LR
        MEM["Memory Preparation Engine"]
        
        MEM1["Allocate Execution Region<br/>VirtualAllocEx with RW not RWX<br/>Write shellcode / PE<br/>VirtualProtect → RX only after write<br/>Avoid RWX: flagged by most EDRs<br/>Use TX-patched TxF if available"]
        
        MEM2["Injection Technique from TSE<br/>─── High Priv ───<br/>Process Hollowing: ZwUnmapViewOfSection<br/>Module Stomping: overwrite legit DLL<br/>Transacted Hollowing TxF NTFS<br/>Phantom DLL Hollowing<br/>Process Doppelgänging<br/>─── Any Priv ───<br/>Early Bird APC: before thread runs<br/>Thread Hijacking: SuspendThread+Ctx<br/>Reflective DLL: self-loading PE<br/>Ghost Writing: no WriteProcessMemory<br/>Fiber Execution: CreateFiber<br/>Callback abuse: EnumWindows etc.<br/>Pool Party: thread pool Work Items"]
        
        MEM3["Execution Trigger<br/>ResumeThread APC / hollowing<br/>SetThreadContext hijacking<br/>CreateRemoteThread fallback<br/>QueueUserAPC + alertable wait<br/>NtCreateThreadEx direct syscall<br/>RtlCreateUserThread"]
        
        MEM --> MEM1 --> MEM2 --> MEM3
    end
 
    %%═══════════════════════════════════════════════════════════════
    %% PHASE 10 — ADVANCED PERSISTENCE
    %%═══════════════════════════════════════════════════════════════
    subgraph PH10ADV["⑩ PERSISTENCE — only if config.persistence = true"]
        direction LR
        PER["Persistence Module<br/>Config-gated<br/>Privilege-aware"]
        
        PER1["High Privilege Methods<br/>WMI Event Subscription permanent<br/>SCTask via COM hidden · SYSTEM<br/>Service Binary registration<br/>SSP DLL loaded by LSASS<br/>Port Monitor DLL<br/>Boot: BootExecute · PendingFileRename<br/>UEFI nation-state level · rare"]
        
        PER2["Low / Medium Privilege<br/>Run / RunOnce registry key<br/>Scheduled Task user context<br/>COM Hijacking: InprocServer32<br/>DLL Search Order Hijacking<br/>Startup folder LNK<br/>Office Add-in DLL<br/>ScreenSaver SCRNSAVE key<br/>BITS Job background service"]
        
        PER3["Persistence Anti-Detection<br/>Timestamp the persistence artifact<br/>Match name to legit system entry<br/>Hide in deep registry path<br/>Use indirect trigger not direct run<br/>Test: reboot simulation in memory<br/>Log persistence method to C2"]
        
        PER --> PER1
        PER --> PER2
        PER --> PER3
    end
 
    %%═══════════════════════════════════════════════════════════════
    %% CONTROL FLOW
    %%═══════════════════════════════════════════════════════════════
    TSE --> EV
    EV --> EVSAFE
    
    EVSAFE -->|"No"|EVRETRY
    EVRETRY -->|"Retry"|EV
    
    EVSAFE -->|"Yes"|C2R
    C2R --> C2SAFE
    
    C2SAFE -->|"No"|C2RETRY
    C2RETRY -->|"Retry"|C2R
    
    C2SAFE -->|"Yes"|CFG
    CFG --> MEM
    MEM --> PH10ADV
 
    %%═══════════════════════════════════════════════════════════════
    %% STYLES
    %%═══════════════════════════════════════════════════════════════
    style PH5 fill:#8e44ad,color:#fff
    style PH6 fill:#2980b9,color:#fff
    style EV fill:#2980b9,color:#fff
    style EVSAFE fill:#2c3e50,color:#fff
    style EVRETRY fill:#626567,color:#fff
    style C2R fill:#2471a3,color:#fff
    style C2SAFE fill:#2c3e50,color:#fff
    style C2RETRY fill:#626567,color:#fff
    style CFG fill:#2471a3,color:#fff
    style MEM fill:#1a5276,color:#fff
    style PH10ADV fill:#1a5276,color:#fff
```
 
---
 
## 3. PAYLOAD STAGING — Pipeline mémoire complet
 
**Arguments attendus en entrée :**
- `--payload-url <url>` : URL du payload complet
- `--chunk-size <n>` : Taille des chunks téléchargés
- `--expected-hash <sha256>` : Hash SHA-256 du payload complet
- `--hmac-key <key>` : Clé HMAC-SHA256
- `--operator-pubkey <ed25519>` : Clé publique Ed25519 opérateur
- `--aes-key <key>` : Clé AES-256-GCM (éphémère)
- `--aes-iv <iv>` : IV pour AES-256-GCM
- `--machine-seed <seed>` : Seed machine pour XOR secondaire
- `--ctx-json <struct>` : Structure CTX à passer au payload
```mermaid
flowchart TD
    %%═══════════════════════════════════════════════════════════════
    %% PHASE 11 — PAYLOAD STAGING
    %%═══════════════════════════════════════════════════════════════
    subgraph PH11["⑪ PAYLOAD STAGING — download · verify · decrypt · reflect-load"]
        direction LR
        STG["Payload Staging Sequence"]
        
        STG1["Download via active C2 channel<br/>Receive chunked encrypted blob<br/>Chunks: random size + random delay<br/>Mimics legitimate file download<br/>HTTPS / DNS tunnel / WebSocket<br/>Resumable if connection drops<br/>Store chunks in named heap alloc<br/>Never touch disk"]
        
        STG2["Integrity Verification<br/>SHA-256 hash of full blob<br/>Expected hash received from C2<br/>If mismatch: discard + re-request<br/>HMAC-SHA256 with session key<br/>Verify operator signature Ed25519<br/>Abort if any check fails"]
        
        STG3["In-Memory Decryption<br/>AES-256-GCM with ephemeral key<br/>Key received once via C2 deleted after<br/>XOR second pass with machine-derived key<br/>Hostname + MAC + install timestamp<br/>Decrypted PE/shellcode in isolated page<br/>Scrub ciphertext from RAM after decrypt"]
        
        STG4["Reflect-Load & Execute<br/>Reflective DLL loader no LoadLibrary<br/>Fix relocations · resolve imports<br/>Manually map sections RW then RX<br/>Call DllMain / entry point<br/>Pass CTX struct as parameter<br/>Payload inherits C2 channel<br/>Payload receives full CTX fingerprint"]
        
        STG --> STG1 --> STG2 --> STG3 --> STG4
    end
 
    FINAL["Stage 2 Agent Active<br/>In memory · No disk artifact<br/>C2 channel live · CTX handed off<br/>Dropper fully erased"]
 
    %%═══════════════════════════════════════════════════════════════
    %% CONTROL FLOW
    %%═══════════════════════════════════════════════════════════════
    STG4 --> FINAL
 
    %%═══════════════════════════════════════════════════════════════
    %% NOTE
    %%═══════════════════════════════════════════════════════════════
    NOTE["⚠️ CRITICAL NOTE<br/>──────────────────────────────────────<br/>Clé AES éphémère: reçue du C2 UNE FOIS,<br/>utilisée pour déchiffrer le payload,<br/>puis EFFACÉE de la RAM immédiatement après.<br/>Jamais réutilisée · Jamais stockée sur disque<br/>──────────────────────────────────────"]
    
    style NOTE fill:#f39c12,color:#000,stroke:#e67e22,stroke-width:2px
 
    %%═══════════════════════════════════════════════════════════════
    %% STYLES
    %%═══════════════════════════════════════════════════════════════
    style PH11 fill:#1e8449,color:#fff
    style STG fill:#1e8449,color:#fff
    style FINAL fill:#1a1a2e,color:#fff
```
 
---
 
## Résumé des trois couches
 
| Couche | Périmètre | Phase | Arguments clés |
|--------|-----------|-------|-----------------|
| **Dropper** | Exercice | 1-4, 5 simple, 10 simple, 12 | `--url`, `--key`, `--ip`, `[--no-persist]` |
| **C2 & Evasion** | Framework APT | 5 complet, 6, 7, 8, 9 | `--driver`, `--edr-bypass`, `--c2-domain`, `--operator-key`, etc. |
| **Payload Staging** | Implant niveau 2 | 11 | `--payload-url`, `--aes-key`, `--operator-pubkey`, etc. |
 
**Important** : le dropper ne peut faire que les phases 1-4 et une version simplifiée de 5, 10, 12. Tout ce qui relève de BYOVD, syscalls directs, DGA, WMI permanent, ou staging chiffré multi-couches dépasse le périmètre et appartient à un framework offensif complet.

---

# Prototype pédagogique implémenté

Le dépôt contient désormais un premier prototype local et entièrement Dockerisé.
Il ne réalise aucune injection de processus et n'exécute aucun payload. Les
implémentations actuelles servent à apprendre l'architecture Rust, les traits,
l'orchestration, la configuration et les tests dans un environnement fermé.

## Gestion du laboratoire

Le script `manage.sh` centralise les commandes Docker. Depuis Git Bash, WSL ou
un shell Linux :

```bash
chmod +x manage.sh
./manage.sh up
./manage.sh test
./manage.sh logs
./manage.sh down
```

`rebuild` reconstruit les quatre images, tandis que `clean` arrête le projet et
supprime ses volumes Compose. Le script utilise `set -Eeuo pipefail` afin de
s'arrêter immédiatement lorsqu'une commande échoue.

## Organisation

```text
momdropper/
├── Cargo.toml                 # Workspace Rust
├── crates/
│   ├── core/                  # Traits, implémentations et pipeline
│   └── admin/                 # API Axum et interface web
├── Dockerfile                 # Image de production minimale
├── Dockerfile.test            # Compilation et tests Rust
└── compose.yaml               # Réseau frontal local + réseau de laboratoire fermé
```

`momdrop-core` ne dépend pas de l'interface web. Il définit les contrats des
phases et orchestre leur exécution. `momdrop-admin` transforme le formulaire
HTML en `RunRequest`, appelle directement la bibliothèque puis renvoie un
`RunReport` JSON. Aucune commande shell n'est construite depuis le formulaire.

## Implémentations disponibles

| Phase | Implémentation | Comportement pédagogique |
|---|---|---|
| Delivery | `inline` | Convertit le texte du formulaire en octets inertes |
| Delivery | `fixture` | Lit un fichier de fixture présent dans le conteneur |
| Installation | `memory` | Conserve les octets en mémoire sans les exécuter |
| Installation | `workspace` | Écrit un artefact temporaire suivi par le contexte |
| Persistence | `disabled` | Ne crée rien |
| Persistence | `marker` | Crée un marqueur temporaire réversible |
| Cleanup | `dry-run` | Explique ce qui serait supprimé |
| Cleanup | `artifacts` | Supprime les artefacts enregistrés par le pipeline |

Le mode `dry-run` global est activé par défaut. Il autorise Delivery, puis
arrête volontairement le pipeline avant les phases qui pourraient écrire.

L'interface peut générer une clé AES-256 avec Web Crypto. Le bouton produit
32 octets aléatoires, encodés en 64 caractères hexadécimaux. Le serveur valide
son format mais ne copie jamais sa valeur dans les logs ou le rapport.

Trois scénarios prédéfinis documentent les combinaisons importantes : une
simulation mémoire sans écriture, une lecture de fixture Docker et un cycle
temporaire réversible. Appliquer un scénario remplit le formulaire mais ne le
lance pas automatiquement, afin que les arguments restent vérifiables.

Le bouton **Créer et héberger l'URL sur :8081** envoie le payload inerte au
service `lab-server`. Celui-ci retourne les URLs navigateur et Docker, le
SHA-256 et l'identifiant de campagne. Le tableau de télémétrie est accessible
sur <http://127.0.0.1:8081>.

Le client accepte désormais un manifeste JSON versionné et une liste blanche
d'instructions (`echo`, `wait`, `collect_safe_fingerprint`, `send_telemetry`).
Il refuse les campagnes incohérentes, les manifestes expirés, les attentes de
plus de cinq secondes et toute instruction inconnue.

## Lancer l'interface

Depuis le dossier contenant `compose.yaml` :

```powershell
docker compose up --build admin
```

Ouvrir ensuite <http://127.0.0.1:8080>. Le port est publié uniquement sur la
boucle locale. Le service possède un réseau `frontend` pour cet accès et un
réseau `lab` interne pour les futurs services isolés. Pour conserver le terminal disponible,
utiliser le mode détaché :

```powershell
docker compose up --build -d admin
docker compose logs -f admin
```

Arrêter l'environnement avec :

```powershell
docker compose down
```

## Lire les logs

Chaque exécution reçoit un `run_id`. Les logs indiquent :

- la réception de la requête HTTP ;
- les implémentations sélectionnées dans le registre ;
- le début de chaque phase ;
- la taille du payload inerte ;
- le nombre d'artefacts suivis ;
- l'arrêt volontaire dû au `dry-run` ;
- le nettoyage et le statut final.

Le niveau de détail est configuré par `RUST_LOG` dans `compose.yaml` :

```yaml
environment:
  RUST_LOG: momdrop=debug
```

La réponse JSON contient également un tableau `events`. Il représente la même
exécution sous forme de chronologie lisible dans l'interface web.

## Scénarios d'apprentissage

Premier essai sans écriture :

1. conserver `inline`, `memory`, `disabled` et `dry-run` ;
2. laisser la case globale **Dry run** cochée ;
3. cliquer sur **Valider et lancer** ;
4. observer que seule Delivery est exécutée.

Second essai réversible :

1. choisir `inline`, `workspace`, `marker` et `artifacts` ;
2. décocher la case globale **Dry run** ;
3. lancer l'exécution ;
4. observer la création de deux artefacts temporaires puis leur suppression.

## Lancer les tests dans Docker

```powershell
docker compose --profile test build tests
docker compose --profile test run --rm tests
```

La résolution des dépendances se fait pendant le build. Le conteneur exécute
ensuite les tests avec `--offline` sur le réseau Docker interne.

Les tests couvrent aussi le serveur de laboratoire (validation, bornes du
timeout et SHA-256) ainsi que le client (hash correct, payload modifié et
structure minimale du fingerprint).

## Limites actuelles et prochaines étapes

- le rapport est renvoyé immédiatement et n'est pas encore conservé en base ;
- les sélecteurs HTML sont encore statiques, même si l'API
  `GET /api/techniques` expose le registre ;
- Reconnaissance et Anti-Analysis doivent encore recevoir leurs deux
  implémentations pédagogiques ;
- `fixture` nécessite encore le montage explicite d'un volume de fixtures ;
- la validation détaillée des champs sera renforcée avant l'ajout de nouvelles
  phases.
