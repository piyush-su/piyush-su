<div align="center">

# Piyush Aggarwal

**Security tooling · Systems programming · AI-native developer tools**

[![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev)
[![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org)
[![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)](https://en.wikipedia.org/wiki/C_(programming_language))
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![Qt](https://img.shields.io/badge/Qt-41CD52?style=flat-square&logo=qt&logoColor=white)](https://qt.io)

</div>

---

I build tools at the intersection of security and developer experience — things that surface what manual testing misses, and systems that have to be correct under adversarial conditions.

---

## Featured

### [Spillcheck](https://github.com/SuperUnlimited/spillcheck) — find the gaps in your VPN before your users do

Adversarial probe suite + AI-written audit report. Points a live VPN connection at simulated real-world failures and tells you exactly what leaked, why, and how to fix it.

**Catches:** DNS leaks · IP exposure · WebRTC/STUN · routing gaps · local network leaks · disruption events (tunnel kill, DNS hijack, interface change)

**AI analysis:** Claude runs three sequential passes over probe results — generates unique DNS labels per session to defeat caching, correlates signals across before/during/after disruption windows, produces plain-English remediation steps with severity verdict.

```sh
go install github.com/piyush-su/leak-tester/cmd/spillcheck@latest
spillcheck run --disrupt all --report
```

---

## Stack

| Domain | Tools |
| --- | --- |
| Systems | Go · Rust · C |
| Networking | WireGuard · OpenVPN · DNS-over-HTTPS |
| Desktop | Qt 5 · QML · CMake |
| Mobile | Swift · Kotlin |
| AI tooling | Claude API · Anthropic SDK |
| Build | CMake · Ninja · Cargo |

---

<div align="center">

![GitHub stats](https://github-readme-stats.vercel.app/api?username=piyush-su&show_icons=true&hide_border=true&theme=default&count_private=true&include_all_commits=true)

</div>

---

<div align="center">

[piyush.aggarwal@superunlimited.com](mailto:piyush.aggarwal@superunlimited.com)

</div>
