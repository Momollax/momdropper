# Dropper Architecture — Complete Techniques & Mechanisms

## Diagram

```mermaid
flowchart TD
 
    %%══════════════════════════════════════════════════════════════
    %% PHASE 1 — DELIVERY
    %%══════════════════════════════════════════════════════════════
    subgraph PH1["① DELIVERY VECTOR"]
        direction LR
        EP["Entry Point\nStage 0 stub\nPolymorphic · Signed if possible\nMinimal footprint on disk"]
        D1["Container\nZIP · ISO · IMG · LNK · VHD\nHTML Smuggling · SFX archive\nMOTW bypass · Zone.ID strip\nCAB self-extract"]
        D2["Malicious Document\nVBA macro · XLM 4.0 · XLSB\nPDF JS · OneNote embed\nRTF exploit · DOCX remote template\nVBA Stomping · VBA Purging"]
        D3["Steganography / Polyglot\nLSB pixel data · IDAT PNG chunk\nID3 audio tag · EXIF metadata\nAppended data after EOF marker\nValid in two formats simultaneously"]
        D4["Legitimate App Abuse\nDLL Sideloading · MSI abuse\nCI/CD pipeline poisoning\nFake update · ClickOnce\nZoom / Teams / VPN CVE exploit"]
        D5["Social Engineering\nSpearphishing · BEC · Vishing\nAiTM: EvilGinx2 · Modlishka\nBrowser-in-the-Browser (BitB)\nQR phishing · OAuth Consent Grant"]
        D6["Physical / HID\nBadUSB · Rubber Ducky\nO.MG Cable · LAN Turtle\nThunderbolt DMA (PCILeech)\nFireWire IEEE 1394 DMA"]
 
        EP --> D1
        EP --> D2
        EP --> D3
        EP --> D4
        EP --> D5
        EP --> D6
    end
 
    %%══════════════════════════════════════════════════════════════
    %% PHASE 2 — FIRST STAGE STUB & UNPACK
    %%══════════════════════════════════════════════════════════════
    subgraph PH2["② FIRST STAGE STUB & UNPACKING SEQUENCE"]
        direction LR
        S1["Stage 0 Stub\nMinimal inline code\nNo imports visible\nNo strings in plaintext\nSelf-contained PIC shellcode"]
        U1["Layer 1 — Outer Shell\nXOR / ROL decode\nKey derived from env (hostname hash)\nExposes encrypted Layer 2 blob"]
        U2["Layer 2 — Packer\nAES-256-CBC decrypt\nKey + IV embedded obfuscated\nExposes compressed core"]
        U3["Layer 3 — Core Loader\nLZ4 / zstd decompress\nReflective PE map in memory\nWipe decrypt key from RAM\nNever touches disk"]
        S2["Core Dropper\nPosition-Independent Code\nAll imports resolved via API Hash\nPEB walk: no LoadLibrary call\nManual PE map: no Windows loader"]
 
        S1 --> U1 --> U2 --> U3 --> S2
    end
 
    %%══════════════════════════════════════════════════════════════
    %% PHASE 3 — PRE-FLIGHT QUICK CHECKS
    %%══════════════════════════════════════════════════════════════
    subgraph PH3["③ PRE-FLIGHT — QUICK CHEAP CHECKS (before any network call)"]
        direction LR
        QC["Quick Check\nEngine\nFail-fast: < 50ms\nNo network\nNo disk I/O"]
        QC1["Obvious Sandbox Signals\nCPUID ECX bit 31 set?\nRAM < 2 GB?\nCPU cores = 1?\nScreen res = 800x600?\nProcess: wireshark · procmon · x32dbg\nMAC prefix: VMware/VBox/QEMU?"]
        QC2["Debugger Presence\nIsDebuggerPresent (PEB.BeingDebugged)\nPEB.NtGlobalFlag = 0x70\nHeap flags: 0x40000060\nNtQueryInformationProcess Class 7\nDR0-DR3 hardware breakpoints set?"]
        QC3["Process Parent Check\nParent PID = expected shell?\nIf parent = cscript/wscript/mshta:\nexpected (script delivery)\nIf parent = winword/excel:\nexpected (doc delivery)\nIf parent = unknown process:\nsuspect — sleep"]
 
        QC --> QC1
        QC --> QC2
        QC --> QC3
    end
 
    QSAFE{"Quick checks\npassed?"}
    QDORMANT["Short Dormancy\nSleep 30-120 min (jitter)\nSimulate benign HTTP GET\nLog: obvious_sandbox=true\nRetry counter +1\nMax 3 retries → self-delete"]
 
    %%══════════════════════════════════════════════════════════════
    %% PHASE 4 — DEEP ENVIRONMENT FINGERPRINT
    %%══════════════════════════════════════════════════════════════
    subgraph PH4["④ DEEP ENVIRONMENT FINGERPRINT — builds CTX object in memory"]
        direction LR
        DF["Deep Fingerprint\nBuilds CTX struct in memory\nEncrypted · Never written to disk\nFeeds all downstream decisions"]
        DF1["Hardware & Timing\nCPUID leaf 0x40000000 (hypervisor)\nRDTSC delta: < threshold = VM\nGPU: Direct3D feature level check\nDisk: WMI size < 80GB?\nPhysical CPU model vs VM model\nHardware serial: all zeros?"]
        DF2["EDR / AV Cartography\nNTDLL export scan: hooks present?\nWhich functions are hooked?\nProcess list → known EDR names\nCrowdStrike: CSFalcon process\nDefender: MsMpEng · WdNisSvc\nSentinelOne: SentinelAgent\nElastic: elastic-endpoint\nMinifilter list: fltMC filters\nPPL level of LSASS process\nETW providers: logman query\nALPC port names enumeration\nKernel callbacks: PsSetLoad*"]
        DF3["Privilege & Context\nToken: IsAdmin? SeDebugPriv?\nIntegrity level: Medium/High/System\nDomain member or standalone?\nOS Build + KB patch level\nInstalled software fingerprint\nHostname pattern: CORP-/DC-/WKSTN-\nLanguage + timezone (CIS exclusion)\nLAPS deployed? SCCM running?\nActive directory reachable?"]
        DF4["User Behavior Signals\nMouse trajectory: real movement?\nKeyboard: any real keystrokes?\nBrowser history: > 100 entries?\nRecent files: > 10 entries?\nClipboard: non-empty content?\nUptime > 30 min?\nActive windows: > 3?\nBusiness hours: 08:00-19:00?"]
        DF5["Network Context\nExternal IP → geo lookup (DNS)\nCorporate proxy detected?\nDNS suffix: internal domain?\nNetwork interfaces: VPN adapter?\nARP table: active hosts > 5?\nFirewall outbound: test port 443\nTest port 53 UDP (DNS available?)"]
 
        DF --> DF1
        DF --> DF2
        DF --> DF3
        DF --> DF4
        DF --> DF5
    end
 
    DSAFE{"Environment\nlegit target?"}
    DDORMANT["Long Dormancy\nAdaptive sleep 2h-48h + crypto jitter\nTime-bomb: resume at specific date\nForked child holds sleep, parent exits\nFiber-based sleep (harder to detect)\nFake benign traffic during wait\nPositive ACK sent to C2 dead-drop\nAuto-delete if never triggered in 7d"]
 
    %%══════════════════════════════════════════════════════════════
    %% PHASE 5 — TECHNIQUE SELECTION ENGINE
    %%══════════════════════════════════════════════════════════════
    subgraph PH5["⑤ TECHNIQUE SELECTION ENGINE — CTX-driven decisions"]
        direction LR
        TSE["Technique\nSelection Engine\nReads CTX struct\nOutputs ordered\ntechnique list"]
        TSE1["EDR Bypass Route\n─────────────────\nNo EDR detected:\nStandard API calls OK\n─────────────────\nDefender only:\nAMSI patch + ETW patch\n─────────────────\nCrowdStrike Falcon:\nFresh NTDLL map + indirect syscalls\n─────────────────\nSentinelOne (PPL):\nBYOVD required first\n─────────────────\nMultiple / unknown:\nFull chain: BYOVD + fresh NTDLL\n+ indirect syscalls + ETW + AMSI"]
        TSE2["Privilege Route\n─────────────────\nSYSTEM / High integrity:\nKernel techniques available\nBYOVD if EDR PPL-protected\nToken duplication direct\n─────────────────\nMedium integrity (user):\nUAC bypass required\nUser-mode injection only\nNo kernel driver loading\n─────────────────\nLow integrity:\nVery limited options\nEscape sandbox first\nAppContainer bypass if applicable"]
        TSE3["Injection Target Route\n─────────────────\nLong-lived system process:\nsvchost.exe (select instances)\nlsass.exe (risky, flagged)\nspoolsv.exe\n─────────────────\nUser-space target:\nBrowser child process\nOffice process\nExplorer.exe\n─────────────────\nSelf-injection:\nNew suspended process\nSpawn + hollow\nDoppelgänging (TxF)"]
        TSE4["C2 Channel Route\n─────────────────\nPort 443 open:\nHTTPS primary\n─────────────────\n443 blocked, 53 open:\nDNS-over-HTTPS (DoH)\n─────────────────\nAll filtered:\nDNS TXT fallback\nICMP covert channel\n─────────────────\nAll blocked:\nDead drop polling only\n(Pastebin / GitHub Gist)"]
 
        TSE --> TSE1
        TSE --> TSE2
        TSE --> TSE3
        TSE --> TSE4
    end
 
    %%══════════════════════════════════════════════════════════════
    %% PHASE 6 — DEFENSE EVASION (ordered sequence)
    %%══════════════════════════════════════════════════════════════
    subgraph PH6["⑥ DEFENSE EVASION — ordered execution based on TSE output"]
        direction LR
        EV["Evasion\nSequencer\nOrdered steps\nAbort if any\ncritical step fails"]
        EV1["Step 1 — BYOVD (if needed)\nLoad signed vulnerable driver\nCapcom.sys · gdrv.sys · RTCore64\nDBUtil_2_3 · mhyprot2.sys\nKernel write primitive acquired\nDisable PPL on LSASS\nPatch EDR kernel callbacks\nRemove EDR minifilter registration"]
        EV2["Step 2 — NTDLL Refresh\nMap fresh NTDLL from disk\nOverwrite hooked stubs in memory\nMethod A: NtOpenFile + NtCreateSection\nMethod B: Manual PE map from KnownDLLs\nMethod C: Copy from suspended process\nVerify: re-scan for remaining hooks"]
        EV3["Step 3 — Syscall Bypass\nHell's Gate: read syscall ID from NTDLL\nTartarus Gate: handle hooked stubs\nSysWhispers3: per-function stub gen\nHeaven's Gate: x86→x64 far call\nAll sensitive alloc/exec via raw syscall\nNo call to hooked ntdll functions"]
        EV4["Step 4 — Telemetry Suppression\nETW patch: NtTraceEvent ret stub\nETW provider: EtwEventWrite patch\nAMSI: AmsiScanBuffer ret+0 patch\nAMSI: AmsiOpenSession stub\nCLR ETW: bypass for .NET assembly\nSysmon: if PPL not active → unload"]
        EV5["Step 5 — Call Stack & Timing\nCall Stack Spoofing: synthetic frames\nPPID Spoofing: spawn via CreateProcess\nReturn Address Spoofing\nSleep obfuscation: encrypt .text\nduring sleep (Ekko / Foliage)\nJitter all timing: no fixed intervals"]
 
        EV --> EV1
        EV --> EV2
        EV --> EV3
        EV --> EV4
        EV --> EV5
    end
 
    EVSAFE{"Evasion\ncomplete?"}
    EVRETRY["Partial Evasion Retry\nReport partial status to C2\nRequest alternate technique params\nAttempt next bypass variant\nIf all variants exhausted:\nOperate in degraded stealth mode\nOr abort + self-delete if risk too high"]
 
    %%══════════════════════════════════════════════════════════════
    %% PHASE 7 — C2 RESOLUTION
    %%══════════════════════════════════════════════════════════════
    subgraph PH7["⑦ C2 RESOLUTION — multi-layer fallback"]
        direction LR
        C2R["C2 Resolution\nEngine\nMulti-layer decrypt\nof embedded config"]
        C2R1["Primary C2\nHTTPS to hardcoded domain\nJA3/JA3S spoofed (Chrome profile)\nMalleable profile: mimics Office365\nDomain Fronting via CDN if needed\nCustom TLS fingerprint\nBeacon: random interval + jitter"]
        C2R2["Fallback: Dead Drops\nPastebin → parse specific format\nGitHub Gist → specific account\nDNS TXT record (known domain)\nBlockchain OP_RETURN (ETH/BTC)\nNotion page · Google Doc\nMS Graph API (OneDrive file)\nParse → extract encrypted C2 addr"]
        C2R3["Last Resort: DGA\nSeed: date + hostname hash\nGenerate 1000 candidate domains\nProbe each via DNS A record\nFirst responsive → attempt C2\nDoH (1.1.1.1/dns-query) if DNS blocked"]
        C2R4["C2 Comms Protocol\nAll traffic: AES-256-CBC + HMAC\nCustom header mimicry\nHTTP/2 or WebSocket if available\ngRPC tunnel as alternative\nBeacon: send encrypted CTX fingerprint\nReceive: encrypted config + module list"]
 
        C2R --> C2R1
        C2R --> C2R2
        C2R --> C2R3
        C2R1 --> C2R4
        C2R2 --> C2R4
        C2R3 --> C2R4
    end
 
    C2SAFE{"C2 reachable\n& authenticated?"}
    C2RETRY["C2 Retry Logic\nSleep exponential: 5m→10m→30m→2h\nRotate through all fallback channels\nIf operator sends kill: self-delete\nIf max retries: long dormancy 24-72h\nThen retry full C2 resolution sequence"]
 
    %%══════════════════════════════════════════════════════════════
    %% PHASE 8 — CONFIG & MODULE RECEPTION
    %%══════════════════════════════════════════════════════════════
    subgraph PH8["⑧ CONFIG RECEPTION & OPERATOR VALIDATION"]
        direction LR
        CFG["Config &\nModule\nReception"]
        CFG1["Receive Operator Config\nHuman-in-the-Loop validation\nOperator reviews CTX fingerprint\nDecides: proceed / abort / sleep\nSends signed config blob back\nConfig includes: targets · modules\ntiming · persistence yes/no · privesc path"]
        CFG2["Config Contents (encrypted)\nTarget injection process\nC2 beacon interval + jitter\nPresistence: enabled / method\nPrivesc: required / method\nAnti-forensics: level 1-3\nModule list: which plugins to load\nPayload URL + expected hash\nPayload decrypt key (ephemeral)\nSelf-destruct date"]
        CFG3["Module Download\nReceive plugin blobs on demand\nEach plugin: encrypted + signed\nVerify HMAC before any exec\nLoad in isolated memory region\nRollback if integrity check fails\nPlugins never written to disk"]
 
        CFG --> CFG1 --> CFG2 --> CFG3
    end
 
    %%══════════════════════════════════════════════════════════════
    %% PHASE 9 — MEMORY PREPARATION & INJECTION
    %%══════════════════════════════════════════════════════════════
    subgraph PH9["⑨ MEMORY PREPARATION & PROCESS INJECTION"]
        direction LR
        MEM["Memory\nPreparation\nEngine"]
        MEM1["Allocate Execution Region\nVirtualAllocEx with RW (not RWX)\nWrite shellcode / PE\nVirtualProtect → RX only after write\nAvoid RWX: flagged by most EDRs\nUse TX-patched (TxF) if available"]
        MEM2["Injection Technique (from TSE)\n─── High Priv ───\nProcess Hollowing: ZwUnmapViewOfSection\nModule Stomping: overwrite legit DLL\nTransacted Hollowing (TxF NTFS)\nPhantom DLL Hollowing\nProcess Doppelgänging\n─── Any Priv ───\nEarly Bird APC: before thread runs\nThread Hijacking: SuspendThread+Ctx\nReflective DLL: self-loading PE\nGhost Writing: no WriteProcessMemory\nFiber Execution: CreateFiber\nCallback abuse: EnumWindows etc.\nPool Party: thread pool Work Items"]
        MEM3["Execution Trigger\nResumeThread (APC / hollowing)\nSetThreadContext (hijacking)\nCreateRemoteThread (fallback)\nQueueUserAPC + alertable wait\nNtCreateThreadEx (direct syscall)\nRtlCreateUserThread"]
 
        MEM --> MEM1 --> MEM2 --> MEM3
    end
 
    %%══════════════════════════════════════════════════════════════
    %% PHASE 10 — PERSISTENCE (optional, config-driven)
    %%══════════════════════════════════════════════════════════════
    subgraph PH10["⑩ PERSISTENCE — only if config.persistence = true"]
        direction LR
        PER["Persistence\nModule\nConfig-gated\nPrivilege-aware"]
        PER1["High Privilege Methods\nWMI Event Subscription (permanent)\nSCTask via COM (hidden · SYSTEM)\nService Binary registration\nSSP DLL (loaded by LSASS)\nPort Monitor DLL\nBoot: BootExecute · PendingFileRename\nUEFI (nation-state level · rare)"]
        PER2["Low / Medium Privilege\nRun / RunOnce registry key\nScheduled Task (user context)\nCOM Hijacking: InprocServer32\nDLL Search Order Hijacking\nStartup folder LNK\nOffice Add-in DLL\nScreenSaver SCRNSAVE key\nBITS Job (background service)"]
        PER3["Persistence Anti-Detection\nTimestamp the persistence artifact\nMatch name to legit system entry\nHide in deep registry path\nUse indirect trigger (not direct run)\nTest: reboot simulation in memory\nLog persistence method to C2"]
 
        PER --> PER1
        PER --> PER2
        PER --> PER3
    end
 
    %%══════════════════════════════════════════════════════════════
    %% PHASE 11 — PAYLOAD STAGING
    %%══════════════════════════════════════════════════════════════
    subgraph PH11["⑪ PAYLOAD STAGING — download · verify · decrypt · reflect-load"]
        direction LR
        STG["Payload\nStaging\nSequence"]
        STG1["Download (via active C2 channel)\nReceive chunked encrypted blob\nChunks: random size + random delay\nMimics legitimate file download\nHTTPS / DNS tunnel / WebSocket\nResumable if connection drops\nStore chunks in named heap alloc\nNever touch disk"]
        STG2["Integrity Verification\nSHA-256 hash of full blob\nExpected hash received from C2\nIf mismatch: discard + re-request\nHMAC-SHA256 with session key\nVerify operator signature (Ed25519)\nAbort if any check fails"]
        STG3["In-Memory Decryption\nAES-256-GCM with ephemeral key\nKey received once via C2 (deleted after)\nXOR second pass with machine-derived key\nHostname + MAC + install timestamp\nDecrypted PE/shellcode in isolated page\nScrub ciphertext from RAM after decrypt"]
        STG4["Reflect-Load & Execute\nReflective DLL loader (no LoadLibrary)\nFix relocations · resolve imports\nManually map sections (RW then RX)\nCall DllMain / entry point\nPass CTX struct as parameter\nPayload inherits C2 channel\nPayload receives full CTX fingerprint"]
 
        STG --> STG1 --> STG2 --> STG3 --> STG4
    end
 
    %%══════════════════════════════════════════════════════════════
    %% PHASE 12 — DROPPER CLEANUP & HANDOFF
    %%══════════════════════════════════════════════════════════════
    subgraph PH12["⑫ DROPPER SELF-CLEANUP & HANDOFF"]
        direction LR
        CLN["Cleanup &\nHandoff\nSequence"]
        CLN1["Memory Cleanup\nScrub all dropper pages (RtlZeroMemory)\nFree decrypt key material\nFree CTX struct (zeroed first)\nScrub stack frames of dropper\nScrub heap allocations\nUnmap dropper PE from memory\nSelf-overwrite code section"]
        CLN2["Trace Cleanup (if on disk)\nSelf-delete: rename to temp name\nMoveFileEx MOVEFILE_DELAY_UNTIL_REBOOT\nAlternative: open self + delete on close\nClear Prefetch entry if accessible\nClear Amcache entry if accessible\nTimestomp any created files"]
        CLN3["Handoff\nPayload now owns execution\nPayload owns C2 channel\nDropper context fully erased\nPayload signals C2: Stage 2 active\nOperator confirmed: dropper success\nDropper code unreachable in memory"]
 
        CLN --> CLN1 --> CLN2 --> CLN3
    end
 
    %%══════════════════════════════════════════════════════════════
    %% FINAL
    %%══════════════════════════════════════════════════════════════
    FINAL(["Stage 2 Agent Active\nIn memory · No disk artifact\nC2 channel live · CTX handed off\nDropper fully erased"])
 
    %%══════════════════════════════════════════════════════════════
    %% INTER-PHASE SPINE
    %%══════════════════════════════════════════════════════════════
    EP --> S1
 
    S2 --> QC
    QC --> QSAFE
 
    QSAFE -->|"No — obvious sandbox"| QDORMANT
    QDORMANT --> QC
 
    QSAFE -->|"Yes — proceed"| DF
    DF --> DSAFE
 
    DSAFE -->|"No — not a real target"| DDORMANT
    DDORMANT --> DF
 
    DSAFE -->|"Yes — real target"| TSE
    TSE --> EV
 
    EV --> EVSAFE
 
    EVSAFE -->|"No — bypass failed"| EVRETRY
    EVRETRY --> EV
 
    EVSAFE -->|"Yes — defenses down"| C2R
    C2R --> C2SAFE
 
    C2SAFE -->|"No — unreachable"| C2RETRY
    C2RETRY --> C2R
 
    C2SAFE -->|"Yes — comms live"| CFG
    CFG --> MEM
    MEM --> PER
    PER --> STG
    STG --> CLN
    CLN --> FINAL
 
    %%══════════════════════════════════════════════════════════════
    %% STYLES
    %%══════════════════════════════════════════════════════════════
    style EP       fill:#c0392b,color:#fff,stroke:#922b21
    style S1       fill:#e67e22,color:#fff,stroke:#ca6f1e
    style S2       fill:#e67e22,color:#fff,stroke:#ca6f1e
    style QC       fill:#d35400,color:#fff,stroke:#ba4a00
    style QSAFE    fill:#2c3e50,color:#fff,stroke:#1a252f
    style QDORMANT fill:#626567,color:#fff,stroke:#515a5a
    style DF       fill:#d35400,color:#fff,stroke:#ba4a00
    style DSAFE    fill:#2c3e50,color:#fff,stroke:#1a252f
    style DDORMANT fill:#626567,color:#fff,stroke:#515a5a
    style TSE      fill:#8e44ad,color:#fff,stroke:#6c3483
    style EV       fill:#2980b9,color:#fff,stroke:#1f618d
    style EVSAFE   fill:#2c3e50,color:#fff,stroke:#1a252f
    style EVRETRY  fill:#626567,color:#fff,stroke:#515a5a
    style C2R      fill:#2471a3,color:#fff,stroke:#1a5276
    style C2SAFE   fill:#2c3e50,color:#fff,stroke:#1a252f
    style C2RETRY  fill:#626567,color:#fff,stroke:#515a5a
    style CFG      fill:#2471a3,color:#fff,stroke:#1a5276
    style MEM      fill:#1a5276,color:#fff,stroke:#154360
    style PER      fill:#1a5276,color:#fff,stroke:#154360
    style STG      fill:#1e8449,color:#fff,stroke:#196f3d
    style CLN      fill:#616a6b,color:#fff,stroke:#515a5a
    style FINAL    fill:#1a1a2e,color:#eee,stroke:#555
```
 
---
 
## Key architectural improvements over v3
 
**Decision trees inside each phase** — technique selection is now explicit and conditional, not just a list of parallel options.
 
**Privilege-aware branching** in Phase 5 (TSE): SYSTEM vs Medium vs Low integrity lead to fundamentally different technique chains.
 
**EDR-specific bypass routing** in Phase 5 (TSE): the bypass chosen depends on which specific product was detected in Phase 4 — Defender requires only userland patches, SentinelOne with PPL requires a kernel driver first.
 
**Ordered evasion sequence** in Phase 6: BYOVD must run before NTDLL refresh (you need kernel access to cleanly unload hooks), which must run before syscall bypass setup, which must run before memory allocation. Order matters.
 
**Separated pre-flight from deep recon** — Phase 3 runs cheap checks in under 50ms with no network calls. Only if those pass does Phase 4 run the expensive, comprehensive fingerprint. This avoids wasting time and generating noise in obvious sandboxes.
 
**C2 resolution with typed fallback chain** in Phase 7: primary → dead drops → DGA. Each fallback has a different operational signature and is used in order of detectability.
 
**Staging sequence in Phase 11** makes explicit the 4-step chain: download in chunks → verify HMAC + Ed25519 signature → decrypt with ephemeral key → reflect-load. The key is used once and deleted.
 
**Cleanup sequence in Phase 12** separates memory cleanup (CTX struct, dropper pages, stack frames) from disk cleanup (self-delete, timestomping), and ends with an explicit handoff signal.
 
---
 
## Quick Glossary
 
| Term | Explanation |
|---|---|
| **PIC** | Position-Independent Code — executes from any memory address without relocation |
| **Reflective DLL** | A DLL that maps itself into memory without calling `LoadLibrary` |
| **MOTW** | Mark of the Web — `Zone.Identifier` ADS stream flagging a file as internet-sourced |
| **VBA Stomping** | Replacing compiled VBA p-code with a clean stub to deceive static scanners |
| **AMSI** | Antimalware Scan Interface — Windows API enabling AV engines to scan in-memory content |
| **ETW** | Event Tracing for Windows — kernel telemetry pipeline used by EDRs for visibility |
| **Hell's Gate** | Reads raw syscall IDs directly from NTDLL to invoke the kernel without hooked wrappers |
| **Tartarus Gate** | Variant of Hell's Gate that handles already-hooked stubs by detecting the hook pattern |
| **Heaven's Gate** | x86→x64 transition via `far call` to escape WOW64 context and avoid 32-bit hooks |
| **BYOVD** | Bring Your Own Vulnerable Driver — load a signed but exploitable driver for kernel write access |
| **LOLBins** | Living Off The Land Binaries — legitimate Windows binaries repurposed for malicious execution |
| **Malleable C2** | Profile that disguises C2 traffic as a legitimate service (Office365, Amazon, etc.) |
| **JA3 / JA3S** | TLS client/server fingerprint — spoofed to match a real browser's TLS handshake |
| **PPL** | Protected Process Light — kernel-level protection on LSASS that blocks user-mode access |
| **TxF** | Transactional NTFS — Windows feature abused to run code from a rolled-back transaction |
| **Doppelgänging** | Process creation via TxF: execute code that appears to come from a legitimate binary |
| **Pool Party** | Windows 11 injection via thread pool Work Items — bypasses classic injection detection |
| **PPID Spoofing** | Faking a process's parent PID so it appears launched by `explorer.exe` |
| **Call Stack Spoofing** | Inserting synthetic stack frames to hide the true origin of a suspicious API call |
| **Sleep Encryption** | Encrypting the dropper's `.text` section while sleeping to evade memory scanners |
| **Ekko / Foliage** | Sleep obfuscation techniques using ROP chains to encrypt memory during dormancy |
| **Ed25519** | Elliptic-curve signature scheme — used to verify payload authenticity before execution |
| **DGA** | Domain Generation Algorithm — deterministic algorithm producing hundreds of candidate C2 domains |
| **DoH** | DNS-over-HTTPS — hides DNS queries inside HTTPS traffic to a legitimate resolver |
| **CTX struct** | In-memory context object accumulating all recon results, used by downstream technique selection |