### Kernel & Hardware
- **[pipa-arch](https://github.com/locoholy/pipa-arch)** — mainline Arch Linux ARM (7.3.8 + custom patchset) on Xiaomi Pad 6 (Snapdragon 870 / sm8250): SoC deep sleep, display DSC fix, USB-C DisplayPort, 9V fast charging, audio, sensors.
- **Linux kernel (`linux-arm-msm`, [patch](https://lore.kernel.org/all/6b18147a.0b417f4e.2cb6bc.e17f@mx.google.com/))** — root-caused silicon hard lockups on sm8250 (CMA `reusable` vs hypervisor `qcom_scm_assign_mem` conflict affecting 6 Qualcomm SoCs) and sent the `no-map` fix.

### Open Source (Merged)
- **ethereum/go-ethereum** — [`eth_capabilities` RPC](https://github.com/ethereum/go-ethereum/pull/33886), [`ethclient` filter request fix](https://github.com/ethereum/go-ethereum/pull/33884)
- **vbuterin/messaging-daemon** — [TLS verification for non-local mail servers](https://github.com/vbuterin/messaging-daemon/pull/3)

### Tools & Agent Workflows
- **[mind](https://github.com/locoholy/mind)** — delete-first engineering & refactoring framework for coding agents (question, delete, simplify, accelerate, automate)
- **[DeckTorrent](https://github.com/locoholy/DeckTorrent)** / **[DeckVoice](https://github.com/locoholy/DeckVoice)** — Steam Deck utilities (Transmission + Decky plugin, local Whisper voice input)
- **[torrsearch](https://github.com/locoholy/torrsearch)** — zero-dependency local torrent metasearch (SSE + UDP scrape BEP 15)
- **[smart-web-kit](https://github.com/locoholy/smart-web-kit)** / **[searxng-tor-skill](https://github.com/locoholy/searxng-tor-skill)** — web reading & private Tor search for AI agents
