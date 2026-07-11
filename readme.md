# Dropper Architecture — Complete Techniques & Mechanisms

## Diagram

```mermaid
flowchart TD

    %%══════════════════════════════════════════════════════════════
    %% PHASE 1 — DELIVERY
    %%══════════════════════════════════════════════════════════════
    subgraph PH1["① DELIVERY & MOTW Bypass"]
        direction LR
        EP["Stage 0\nEntry Point\nPolymorphic · Minimal footprint"]
        D1["Container\nZIP · ISO · IMG · LNK\nHTML Smuggling · SFX\nMOTW Bypass · Zone.ID strip"]
        D2["Malicious Document\nOffice VBA · XLM 4.0\nPDF JS · OneNote embed\nRTF exploit · VBA Stomping"]
        D3["Steganography / Polyglot\nLSB image · IDAT PNG chunk\nID3 audio · EXIF metadata\nAppended EOF · dual-format valid"]
        D4["Legitimate App Abuse\nDLL Sideloading\nCI/CD Pipeline Poisoning\nFake Update · MSI abuse\nZoom / Teams / VPN exploit"]
        D5["Social Engineering\nSpearphishing · BEC · Vishing\nAiTM EvilGinx2 · Modlishka\nBitB · QR Phishing\nOAuth Consent Grant"]
        D6["Physical / HID\nBadUSB · Rubber Ducky\nO.MG Cable · LAN Turtle\nThunderbolt DMA PCILeech\nFireWire IEEE 1394 DMA"]

        EP --> D1
        EP --> D2
        EP --> D3
        EP --> D4
        EP --> D5
        EP --> D6
    end

    %%══════════════════════════════════════════════════════════════
    %% PHASE 2 — OBFUSCATION
    %%══════════════════════════════════════════════════════════════
    subgraph PH2["② OBFUSCATION & PACKING LAYER"]
        direction LR
        DR["Stage 1 — Core Dropper\nPosition-Independent Code (PIC)\nReflective Loader + Plugin Manager\nAPI Hashing · Multi-layer obfuscation"]
        OB1["Packing & Encryption\nXOR · AES-256-CBC · ChaCha20\nVMProtect: proprietary VM bytecode\nThemida · Enigma Protector\nControl Flow Flattening\nJunk code + Opaque Predicates\nPolymorphic Engine: runtime rewrite\nMetamorphic: full binary rewrite\nMulti-stage decrypt strata 1→2→3"]
        OB2["Static Analysis Evasion\nAPI Hashing: djb2 · FNV-1a · CRC32\nString Encryption XOR rolling key\nManual Map: PE load without LoadLibrary\nPEB.Ldr manipulation\nPE Header Wipe post-load\nFake Microsoft Certificate spoofing\nRandomised section names\nResource section as payload container\nAnti-disassembly: overlapping instructions"]

        DR --> OB1
        DR --> OB2
    end

    %%══════════════════════════════════════════════════════════════
    %% PHASE 3 — RECON & ANTI-ANALYSIS
    %%══════════════════════════════════════════════════════════════
    subgraph PH3["③ ENVIRONMENT RECON & ANTI-ANALYSIS"]
        direction LR
        RC["Recon\nAnti-Analysis\nLayer"]
        R1["VM / Sandbox Detection\nCPUID ECX bit 31\nRDTSC timing delta\nMAC: 08:00:27 · 00:0C:29\nGPU: no real 3D acceleration\nRAM < 4 GB · Res. < 1024px\nProcess: vmsrvc · vboxservice\nReg / File VM artifacts\nDisk < 80 GB · Uptime < 5 min"]
        R2["EDR / AV Cartography\nProcess: CrowdStrike · Defender\nSentinelOne · Elastic · ESET\nKaspersky · Sophos · McAfee\nNTDLL hooks scan\nETW providers enumeration\nPPL detect · Minifilter drivers\nKernel callbacks PsSetLoad\nALPC ports enumeration"]
        R3["Machine Context\nIsAdmin · SeDebugPrivilege\nOS Build + KB Patch Level\nDomain AD vs Workgroup\nSoftware: Zoom/Office/Teams/VPN\nHostname patterns: CORP- WKSTN- DC-\nTimezone · Language · Keyboard layout\nLAPS · SCCM · EDR exclusion folders\nUser count · Active sessions"]
        R4["Anti-Debug\nIsDebuggerPresent\nPEB.NtGlobalFlag = 0x70\nNtQueryInformationProcess Cl.7\nDR0-DR3 Hardware Breakpoints\nRDTSC delta timing check\nSEH UnhandledExceptionFilter\nNtClose invalid handle trick\nOutputDebugString error trap\nParent PID = explorer.exe?"]
        R5["Defense Bypass\nIndirect Syscalls SysWhispers2/3\nHell's Gate · Tartarus Gate\nFresh NTDLL Unhooking\nETW patch: mov [addr], C3 ret\nAMSI patch: AmsiScanBuffer\nHeaven's Gate x86→x64 far call\nWDAC / AppLocker bypass\nPPL bypass via BYOVD driver\nHVCI / VBS awareness\nKernelCallbackTable hijacking"]
        R6["User Behavior Analysis\nMouse / KB idle > 5 min?\nBusiness hours: 8am-7pm Mon-Fri?\nClipboard: real content present?\nBrowser history > 100 items?\nDocuments / Desktop non-empty?\nActive windows count > 3?\nRecent files present?\nCrash dumps · Event logs non-empty?"]

        RC --> R1
        RC --> R2
        RC --> R3
        RC --> R4
        RC --> R5
        RC --> R6
    end

    %%══════════════════════════════════════════════════════════════
    %% DECISION + EVASION LOOP
    %%══════════════════════════════════════════════════════════════
    SAFE{"Environment\nSafe?"}
    EVADE["Evasion / Active Dormancy\nAdaptive sleep + crypto jitter\nTime-bomb: date / time / system event\nForked child sleep · Fiber sleep\nLess-detectable fallback payload\nFake positive ACK to C2\nBenign HTTP traffic simulation\nAuto-delete if conditions never met\nZombie mode: wait for external trigger\nMax retry counter → clean self-destruct"]

    %%══════════════════════════════════════════════════════════════
    %% PHASE 4 — C2
    %%══════════════════════════════════════════════════════════════
    subgraph PH4["④ CONFIG & C2 COMMUNICATION"]
        direction LR
        CF["C2 Resolver\nMulti-layer decryption\nDynamic resolution"]
        C1["Transport Encryption\nAES-256-CBC · XOR Rolling Key\nChaCha20-Poly1305 AEAD\nRC4 Custom · Salsa20\nJA3 / JA3S Spoofing\nMalleable C2 Profile\nHTTP/2 · WebSocket · gRPC\nCustom TLS Fingerprint"]
        C2["Dead Drops\nPastebin · GitHub Gist · GitLab\nTelegram Bot · Discord Webhook\nDNS TXT/MX/AAAA covert channel\nBlockchain: ETH OP_RETURN · BTC\nNotion · MS Graph API · OneDrive\nSlack / Teams Webhook\nIPFS · Twitter DMs · RSS feeds"]
        C3["Stealth Networking\nDomain Fronting Azure/AWS/CF\nDGA Domain Generation Algorithm\nFast Flux DNS rotation\nTor Hidden Service\nDNS-over-HTTPS (DoH)\nSMTP / IMAP covert channel\nWireGuard encapsulation\nSSH-over-HTTPS port 443 (sslh)\nGeo-restricted: C2 responds per country"]
        C4["Dynamic Adaptation\nMachine fingerprint → C2 config\nPer-target custom modules\nHuman-in-the-Loop operator validation\nRemote kill switch\nSilent payload auto-update via C2\nAutomatic infrastructure rotation\nRe-beacon if checkin missed"]

        CF --> C1
        CF --> C2
        CF --> C3
        CF --> C4
    end

    %%══════════════════════════════════════════════════════════════
    %% PHASE 5 — MODULE MANAGER
    %%══════════════════════════════════════════════════════════════
    subgraph PH5["⑤ MODULE MANAGER & PLUGIN SYSTEM"]
        direction LR
        MM["Module Manager\nMicro-kernel Plugin System\n100% In-Memory · Encrypted at rest\nSHA-256 per plugin · Auto-rollback"]
        M1["Download Engine\nHTTP/S · DNS tunnel\nSMB Named Pipe · ICMP\nWebSocket stream\nIn-memory stego decode\nHMAC verify before exec\nRollback if hash invalid\nFallback protocol if C2 down"]
        M2["Fileless Execution Engine\nReflective DLL Injection\n.NET Assembly via CLR Hosting\nCLR Hijacking via COM\nProcess Hollowing\nModule Stomping (TxF)\nPhantom DLL Hollowing\nEarly Bird APC Queue Injection\nThread Hijacking\nProcess Doppelgänging\nGhost Writing\nFiber-based Execution\nCallback: EnumWindows abuse\nIFEO Injection · Pool Party W11"]
        M3["Persistence Manager\nRun/RunOnce · Scheduled Task COM\nWMI Event Subscription\nCOM Hijacking InprocServer32\nAppInit_DLL · AppCertDLL\nBITS Job · Print Processor DLL\nPort Monitor · Netsh Helper DLL\nSSP DLL · Active Setup\nScreenSaver SCRNSAVE.EXE key\nOffice / VS Code Add-ins\nService Binary Hijacking\nUEFI Bootkit (firmware level)"]
        M4["Self-Defense Module\nAnti-tamper: DACL deny all\nHandle duplication to lock file\nCall Stack Spoofing\nMemory encrypt idle pages\nAnti-dump: permission swap\nGuardian watchdog thread\nCritical Process flag NtSetInfo\nSelf-encrypted at rest (AES-XTS)"]
        M5["CVE / LOLBins Engine\nDynamic prioritisation from C2\nParams: URL/IP/Shellcode/Key\nVersion check before execution\nParallel multi-vector execution\nEnvironment-based scoring\nAuto-fallback on failure"]

        MM --> M1
        MM --> M2
        MM --> M3
        MM --> M4
        MM --> M5
    end

    %%══════════════════════════════════════════════════════════════
    %% PHASE 6 — EXPLOIT
    %%══════════════════════════════════════════════════════════════
    subgraph PH6["⑥ EXPLOIT & LOLBins LAYER"]
        direction LR
        EX["Exploit\nDispatcher\nC2-prioritised"]
        E1["CVE / Zero-Day Plugins\nPrintNightmare CVE-2021-34527\nEternalBlue MS17-010 (SMBv1)\nZeroLogon CVE-2020-1472\nnoPac CVE-2021-42278/42287\nLog4Shell · ProxyShell / ProxyLogon\nHiveNightmare CVE-2021-36934\nDirtyPipe Linux CVE-2022-0847\nBrowser V8 · PDF · Office RCE\nZoom / Teams / VPN client CVEs\nHypervisor escape (nation-state)"]
        E2["LOLBins Chain\nPowerShell IEX / DownloadString\nMSBuild inline C# task\nRegsvr32 /s /n /i:url.sct\nCMSTP .inf UNC path\nCertutil -decode / -urlcache\nMshta .hta VBScript / JS\nWmic process call create\nRundll32 javascript:\nInstallUtil /logfile=\nMsiexec /q /i http://\nForfiles · Odbcconf\nRegasm · Regsvcs · Xwizard\nMavinject /INJECTRUNNING\n+ 10 more LOLBAS binaries"]
        E3["BYOVD & Native Stagers\nCapcom.sys · gdrv.sys\nRTCore64.sys · DBUtil_2_3\nmhyprot2.sys (Genshin Impact)\nKernel write primitive → kill EDR\nPatch PsLoad callbacks\nCOFF / BOF Beacon Object Files\nGo / Rust minimal stager\nCustom shellcode in C / ASM"]

        EX --> E1
        EX --> E2
        EX --> E3
    end

    %%══════════════════════════════════════════════════════════════
    %% DECISION + RETRY LOOP
    %%══════════════════════════════════════════════════════════════
    OK{"Technique\nSucceeded?"}
    RETRY["Deep Fallback\nNext plugin by C2 priority\nExponential sleep + jitter\nRequest new params from C2\nSwitch execution vector\nExtended stealth degraded mode\nMax retries reached → self-destruct\nC2 log: failure context reported"]

    %%══════════════════════════════════════════════════════════════
    %% PRIVILEGE ESCALATION
    %%══════════════════════════════════════════════════════════════
    PRIVESC["Privilege Escalation\nToken Manipulation / Impersonation\nNamed Pipe: ImpersonateNamedPipeClient\nToken Duplication: DuplicateTokenEx → SYSTEM\nUAC Bypass: fodhelper · CMSTPLUA\nsdclt · eventvwr · wsreset · diskcleanup\nPrintSpoofer · JuicyPotato · GodPotato\nSweetPotato · EfsPotato\nSeImpersonatePrivilege → SYSTEM token\nAlwaysInstallElevated MSI trick\nUnquoted Service Path injection\nService Binary Path Hijacking (SCM)\nDLL planting in auto-elevate process\nLocal privilege CVEs per OS build"]

    %%══════════════════════════════════════════════════════════════
    %% STAGER
    %%══════════════════════════════════════════════════════════════
    STAGER["Stage 2 — Advanced Stager\nIn-Memory Loader · Minimal footprint\nBeacon established · C2 channel live\nEnvironment validated and stable"]

    %%══════════════════════════════════════════════════════════════
    %% PHASE 7 — POST-EXPLOITATION
    %%══════════════════════════════════════════════════════════════
    subgraph PH7["⑦ POST-EXPLOITATION · AD · CLOUD"]
        direction LR
        PF["Stage 3\nPost-Ex Framework\nCobalt Strike · Sliver\nHavoc · Mythic\nBruteRatel · Custom"]
        N1["Discovery & Enumeration\nBloodHound · SharpHound\nLDAP queries · PowerView\nGPO · SPN · Trust mapping\nADCS templates via Certipy\nSCCM · EWS · MAPI · OWA\nShares · Routes · VLANs"]
        N2["Credential Dumping\nMimikatz · Nanodump · Pypykatz\nSilentProcessExit dump trick\nDCSync: DS-Replication-Get-Changes\nNTDS.dit + VSS + secretsdump\nDPAPI master key offline decrypt\nBrowser · Vault / CredMgr\nWDigest ForceUseLogonCredential\nKeePass · .aws · .kube · SSH Keys\nSCCM NAA creds · Wi-Fi profiles\nAutologon registry · VPN configs"]
        N3["Lateral Movement\nPass the Hash (PtH)\nPass the Ticket (PtT) — Rubeus\nOverPass the Hash → TGT\nGolden Ticket: krbtgt forgery\nSilver Ticket: TGS forgery\nWMI · PsExec · DCOM\nRDP Hijack tscon · WinRM\nchisel · ligolo-ng tunnels\nSMB Named Pipe · SCCM Script\nPetitPotam · DFSCoerce NTLM relay\nIPMI / BMC credential reuse"]
        N4["Advanced AD Attacks\nDCShadow: register fake DC via LDAP\nACL Backdoor: WriteDACL / WriteOwner\nSID History injection cross-domain\nSkeleton Key: patch LSASS in memory\nAS-REP Roasting: no-preauth accounts\nKerberoasting: SPN → offline crack\nConstrained Delegation S4U2Proxy\nRBCD: msDS-AllowedToActOnBehalf\nUnconstrained Delegation + printerbug\nADCS ESC1: SAN misconfigured template\nADCS ESC2: Any Purpose EKU\nADCS ESC3: Enrollment Agent abuse\nADCS ESC4: Template ACL write\nADCS ESC6: EDITF_ATTRIBUTESUBJECTALTNAME\nADCS ESC8: NTLM relay to web enroll\nnoPac · ZeroLogon · Forest Trust abuse"]
        N5["Azure / M365 / Cloud\nGolden SAML: ADFS token forgery\nPass-the-PRT (Primary Refresh Token)\nAzure IMDS v1 token theft\nAWS IMDS v1: 169.254.169.254\nGCP metadata: computeMetadata/v1\nOAuth Consent Phishing\nConditional Access MFA bypass\nPTA Poisoning (Pass-Through Auth)\nGraph API abuse · AAD Connect dump\nDevOps PAT · Managed Identity token\n~/.azure/ CLI cache · Storage keys"]
        N6["Container / Cloud Escape\nDocker socket /var/run/docker.sock\nPrivileged container --privileged\ncgroup v1 release_agent exploit\nrunc CVE-2019-5736\nKubernetes RBAC misconfiguration\nK8s SA token /var/run/secrets/\nEtcd API unauthenticated port 2379\nHostPath volume mount abuse\nFalco / Tetragon detection evasion\nContainerd shim breakout"]

        PF --> N1
        PF --> N2
        PF --> N3
        PF --> N4
        PF --> N5
        PF --> N6
    end

    %%══════════════════════════════════════════════════════════════
    %% PHASE 8 — PAYLOADS
    %%══════════════════════════════════════════════════════════════
    subgraph PH8["⑧ FINAL PAYLOADS"]
        direction LR
        PY["Stage 4\nFinal Payloads\nMission objective"]
        PA["Stealer\nCredentials · Cookies · Sessions\nCrypto wallets: MetaMask / Exodus\nSSH Keys · .aws · .kube\nMFA TOTP codes · OAuth refresh tokens\nIn-memory fileless keylogger\nOn-demand screenshots\nClipboard hijack · Form grabber\nBrowser extension data\nDiscord / Telegram local sessions"]
        PB["RAT / Backdoor\nFull-duplex encrypted shell\nWebcam · Microphone activation\nKernel or user-mode keylogger\nScheduled / on-demand screenshots\nBidirectional file browser & transfer\nSOCKS5 pivot · RDP over C2\nVNC over tunnel · Port forward\nProcess / Service / Registry mgmt\nRemote netstat · ARP · ifconfig"]
        PC["Ransomware / Wiper\nRSA-4096 + AES-256-GCM hybrid\nDouble extortion: .onion leak site\nTriple: DDoS + client/media notif.\nWiper: MBR overwrite → unbootable\nMFT destruction: $MFT records wiped\nVSS delete BEFORE encryption\nLateral encryption of network shares\nPartial 10% encryption for speed\nRaaS affiliate commission model"]
        PD["Covert Exfiltration\nDNS covert: TXT/A/AAAA chunks\nHTTPS low-and-slow < 1 Mbps\nOutbound steganography PNG/JPEG\nCloud upload: S3 · GCS · OneDrive\nSlack / Teams covert channel\nOff-hours only: 2am-5am\nAdaptive bandwidth throttling\nFragmentation + C2 reassembly\nzstd compression + AES encryption"]

        PY --> PA
        PY --> PB
        PY --> PC
        PY --> PD
    end

    %%══════════════════════════════════════════════════════════════
    %% PHASE 9 — OPSEC
    %%══════════════════════════════════════════════════════════════
    subgraph PH9["⑨ ANTI-FORENSICS & OPSEC"]
        direction LR
        OP["OPSEC\nFinal Entry"]
        Q1["System Trace Cleanup\nTimestomping: MACE attributes forged\n$MFT direct manipulation\n$LogFile wipe (NTFS journal)\nShellbag: HKCU BagMRU cleanup\nPrefetch: C:\\Windows\\Prefetch\\ wipe\nAmcache.hve execution history\nUSNJrnl $J flush / zero-fill\nEvent Log: wevtutil cl + byte patch\nSysmon driver unload / config tamper\nETW provider patch (ret instruction)\nLNK · JumpList · Thumbcache wipe\nWER error reports · WMI trace logs"]
        Q2["Memory & Infrastructure\nProcess memory scrub before exit\nSelf-delete: rename + MoveFileEx trick\nDelayed delete MOVEFILE_DELAY\nHeap scrub before HeapFree\nVSS: vssadmin delete shadows /all\nwbadmin delete backup catalog\nbcdedit recovery options wiped\nDNS cache: ipconfig /flushdns\nARP cache: arp -d *\nRAM Slack Space cleanup\nNetflow · Firewall log wiping\nBrowser history if used as pivot"]
        Q3["Behavioural OPSEC\nPolymorphic sleep: 1h-24h random\nCall Stack Spoofing: synthetic frames\nPPID Spoof: parent = explorer.exe\nPEB.ImagePathName renaming\nProcess masquerading: svchost · lsass\nC2 mimicry: Chrome UA + headers\nKill switch: auto-destruct on alert\nMinimal disk + network footprint\nPost-mission infrastructure rotation\nBurned C2 domain → new domain\nFinal encrypted report to operator"]

        OP --> Q1
        OP --> Q2
        OP --> Q3
    end

    %%══════════════════════════════════════════════════════════════
    %% FINAL NODE
    %%══════════════════════════════════════════════════════════════
    FINAL(["Persistent Access · Stable C2\nOperator in full control\nInfrastructure ready to pivot"])

    %%══════════════════════════════════════════════════════════════
    %% INTER-PHASE SPINE (vertical connections)
    %%══════════════════════════════════════════════════════════════
    EP --> DR
    DR --> RC
    RC --> SAFE

    SAFE -->|"No — Suspicious"| EVADE
    EVADE --> RC

    SAFE -->|"Yes — Safe"| CF
    CF --> MM
    M5 --> EX

    EX --> OK

    OK -->|"No — Failed"| RETRY
    RETRY --> EX

    OK -->|"Yes — Success"| PRIVESC
    PRIVESC --> STAGER
    STAGER --> PF

    PF --> PY
    PY --> OP
    OP --> FINAL

    %%══════════════════════════════════════════════════════════════
    %% STYLES
    %%══════════════════════════════════════════════════════════════
    style EP      fill:#c0392b,color:#fff,stroke:#922b21
    style DR      fill:#e67e22,color:#fff,stroke:#ca6f1e
    style RC      fill:#d35400,color:#fff,stroke:#ba4a00
    style SAFE    fill:#2c3e50,color:#fff,stroke:#1a252f
    style EVADE   fill:#626567,color:#fff,stroke:#515a5a
    style CF      fill:#2980b9,color:#fff,stroke:#1f618d
    style MM      fill:#2471a3,color:#fff,stroke:#1a5276
    style M5      fill:#f39c12,color:#fff,stroke:#d68910
    style EX      fill:#f39c12,color:#fff,stroke:#d68910
    style OK      fill:#2c3e50,color:#fff,stroke:#1a252f
    style RETRY   fill:#626567,color:#fff,stroke:#515a5a
    style PRIVESC fill:#922b21,color:#fff,stroke:#7b241c
    style STAGER  fill:#1e8449,color:#fff,stroke:#196f3d
    style PF      fill:#1a5276,color:#fff,stroke:#154360
    style PY      fill:#145a32,color:#fff,stroke:#0e4125
    style OP      fill:#616a6b,color:#fff,stroke:#515a5a
    style FINAL   fill:#1a1a2e,color:#eee,stroke:#555
```

---

## Quick Glossary

| Term | Short explanation |
|---|---|
| **PIC** | Position-Independent Code — executes from any memory address without relocation |
| **Reflective DLL** | A DLL that maps itself into memory without calling `LoadLibrary` |
| **MOTW** | Mark of the Web — `Zone.Identifier` ADS stream flagging a file as downloaded from the internet |
| **VBA Stomping** | Replacing compiled VBA p-code with a clean stub to fool static scanners |
| **LSB Steganography** | Hiding data inside the least significant bit of image pixels |
| **AMSI** | Antimalware Scan Interface — Windows API that lets AV engines scan in-memory content |
| **ETW** | Event Tracing for Windows — kernel-level telemetry pipeline used by EDRs |
| **Hell's Gate** | Reads the raw syscall ID directly from NTDLL to invoke the kernel without hooked wrappers |
| **Heaven's Gate** | x86→x64 transition via `far call` to escape WOW64 context and avoid 32-bit hooks |
| **BYOVD** | Bring Your Own Vulnerable Driver — load a legitimately signed but exploitable driver to write into kernel memory |
| **LOLBins** | Living Off The Land Binaries — legitimate Windows binaries repurposed for malicious execution |
| **Malleable C2** | Cobalt Strike profile that disguises beacon traffic as a legitimate website (Amazon, Office 365…) |
| **JA3 / JA3S** | TLS client/server fingerprint — spoofed to look like a real browser |
| **DCSync** | Impersonating a Domain Controller to request password hashes via the DRSUAPI replication protocol |
| **Golden Ticket** | Forged Kerberos TGT using the `krbtgt` hash — grants unlimited domain access |
| **ADCS ESCx** | Active Directory Certificate Services — abuse of misconfigured certificate templates (ESC1–ESC8) |
| **RBCD** | Resource-Based Constrained Delegation — Kerberos delegation configured on the target resource itself |
| **DCShadow** | Registering a fake Domain Controller via LDAP to inject AD objects without normal audit logs |
| **Golden SAML** | Forging a SAML token from ADFS private key material to access cloud services without valid credentials |
| **Pass-the-PRT** | Stealing an Azure AD Primary Refresh Token to obtain other tokens without triggering MFA |
| **Timestomping** | Forging MACE timestamps (`Modified / Accessed / Created / Entry`) on files to mislead forensics |
| **USNJrnl** | Update Sequence Number Journal — NTFS log of every file system change; wiped to hide activity |
| **Opaque Predicate** | Always-true or always-false branch inserted to confuse static disassemblers |
| **Polymorphic Engine** | Rewrites the dropper's code on each execution while preserving its function |
| **Metamorphic** | Full binary rewrite — no stable byte pattern, no stable signature possible |
| **Pool Party** | Windows 11 injection technique via thread pool Work Items — bypasses classic detection methods |
| **PPID Spoofing** | Faking a process's parent PID so it appears to be launched by `explorer.exe` |
| **Call Stack Spoofing** | Inserting synthetic stack frames to hide the true origin of a suspicious API call |