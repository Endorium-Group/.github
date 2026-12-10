<p align="center">
  <a href="https://endorium.space">
    <img src="https://raw.githubusercontent.com/Endorium-Group/EndoriumFort-CE/master/assets/logo-full-blue.png" alt="EndoriumFort" height="72">
  </a>
</p>

<p align="center">
  <b>One access. Not a network.</b><br>
  EndoriumFort is a sovereign PAM bastion you host yourself: one audited gateway between your people and your infrastructure,<br>
  for SSH, web apps, RDP, VNC, Kubernetes and file drives, straight from the browser.
</p>

<p align="center">
  <a href="https://endorium.space">Website</a> ·
  <a href="https://endorium.space/docs/">Documentation</a> ·
  <a href="https://github.com/Endorium-Group/EndoriumFort-CE/releases">Releases</a> ·
  <a href="https://github.com/Endorium-Group/EndoriumFort-CE/discussions">Discussions</a> ·
  <a href="https://status.endorium.space">Status</a>
</p>

<p align="center">
  <a href="https://github.com/Endorium-Group/EndoriumFort-CE/releases"><img src="https://img.shields.io/github/v/release/Endorium-Group/EndoriumFort-CE?style=flat-square&label=release" alt="Latest release"></a>
  <a href="https://github.com/Endorium-Group/EndoriumFort-CE/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/Endorium-Group/EndoriumFort-CE/ci.yml?branch=master&label=CI&style=flat-square" alt="CI"></a>
  <a href="https://github.com/Endorium-Group/EndoriumFort-CE/actions/workflows/release-gate.yml"><img src="https://img.shields.io/github/actions/workflow/status/Endorium-Group/EndoriumFort-CE/release-gate.yml?branch=master&label=release%20gate&style=flat-square" alt="Release gate"></a>
  <a href="https://github.com/Endorium-Group/EndoriumFort-CE/actions/workflows/codeql.yml"><img src="https://img.shields.io/github/actions/workflow/status/Endorium-Group/EndoriumFort-CE/codeql.yml?branch=master&label=CodeQL&style=flat-square" alt="CodeQL"></a>
  <a href="https://github.com/Endorium-Group/EndoriumFort-CE/blob/master/LICENSE"><img src="https://img.shields.io/badge/license-source--available-orange?style=flat-square" alt="License"></a>
</p>

---

A VPN puts a remote laptop on your network. EndoriumFort opens one door instead: people
sign in once, pick a server, an application or a drive, and the bastion does the rest. It
injects credentials from its vault, applies your rules, and writes every action to a
hash-chained audit log, so tampering is detectable. No SaaS control plane, no license
server, and it runs fine air-gapped.

- **Admins and providers** get web SSH, RDP in the browser, VNC, Kubernetes shells and an isolated browser for web consoles, without holding a single password.
- **Everyone else** gets the Workspace portal: their drives, web applications and remote computers, one click each, with the same policies and audit.
- **Auditors** get the evidence: session recordings, per-session integrity chains, signed evidence packs and SIEM export.

```bash
docker run -d --name endoriumfort -p 80:80 \
  -v ef-data:/app/data -v ef-recordings:/app/recordings \
  ghcr.io/endorium-group/endoriumfort:latest
```

Then open `http://localhost`: the first sign-in forces a password change and MFA enrollment.
The [quick start](https://github.com/Endorium-Group/EndoriumFort-CE#quick-start) covers Compose
(with the file share service), the signed APT packages, building from source and production setups.

### Activity

<p align="center">
  <a href="https://github.com/Endorium-Group/EndoriumFort-CE/commits/master">
    <img src="https://github-readme-activity-graph.vercel.app/graph?username=NergYR&theme=github-compact&hide_border=true&area=true" alt="Contribution activity" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://github.com/Endorium-Group/EndoriumFort-CE"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Endorium-Group&repo=EndoriumFort-CE&hide_border=true" alt="EndoriumFort CE"></a>
  <a href="https://github.com/Endorium-Group/EndoriumSpace"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Endorium-Group&repo=EndoriumSpace&hide_border=true" alt="EndoriumSpace"></a>
</p>

<p align="center">
  <a href="https://star-history.com/#Endorium-Group/EndoriumFort-CE&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Endorium-Group/EndoriumFort-CE&type=Date&theme=dark">
      <img src="https://api.star-history.com/svg?repos=Endorium-Group/EndoriumFort-CE&type=Date" alt="Star history" width="600">
    </picture>
  </a>
</p>

### The ecosystem

| Project | Role | Status |
|---|---|---|
| **[EndoriumFort CE](https://github.com/Endorium-Group/EndoriumFort-CE)** | The bastion itself: web SSH, HTTP proxy, remote browser isolation, file share drives, Workspace portal, vault, MFA, audit. C++ backend, React console. | Public |
| **EndoriumFort WatchTower** | Browser RDP gateway written in Go with the standard library only, one process per session: clipboard per policy, recording, live observation, RemoteApp. | Enterprise |
| **EndoriumFort Shield** | Direct web access gate: each published application on its own subdomain, opened with a single-use ticket signed by the bastion, with transfer rules and an HTTP journal. | Enterprise |
| **EndoriumFort Keep** | The keep, where files are stored: the hardened file share service behind the web drives, shares, native drives and the file journal. | Included in CE |
| **EndoriumFort PostGuard** | Site relay: calls the bastion from a remote network (no inbound port to open) and carries its sessions to the machines there. | Enterprise |
| **EndoriumFort DrawBridge** | Local Go agent that tunnels native clients (RDP, raw TCP) through the bastion and mounts drives natively, with `endoriumfort://` deep links. | Enterprise |
| **EndoriumFort Bird** | Mobile companion: approve access requests from a push notification, TOTP and passkey authenticator. | In development |
| **EndoriumLearn** | Training platform: guided labs in a simulated console, quizzes and the partner certification. | Private |
| **[EndoriumSpace](https://github.com/Endorium-Group/EndoriumSpace)** | [endorium.space](https://endorium.space): product site, docs, community Q&A, sizing calculator. | Public |
| **[EndoriumStatus](https://github.com/Endorium-Group/EndoriumStatus)** | [status.endorium.space](https://status.endorium.space): public status page (Upptime). | Public |

### Editions

The **Community Edition** is source-available and free for personal, educational, research
and internal non-production use. The **Enterprise Edition** adds browser RDP and VNC,
direct web access, Kubernetes shells, session recording, access requests and just-in-time
access, drive versions and ransomware cut-off, ITDR, SIEM export and HA, with licenses
(Ed25519 + ML-DSA-65) verified fully offline. Enterprise gets one long-term release a year
with 5 years of security fixes; every edition gets the latest release and its fixes. The split is documented in [OPEN-CORE.md](https://github.com/Endorium-Group/EndoriumFort-CE/blob/master/docs/OPEN-CORE.md).

### Also from Endorium

- [EndoriumNetworkingTool](https://github.com/Endorium-Group/EndoriumNetworkingTool): visual configuration for Kea DHCP and BIND DNS
- [EndoriumUtils](https://github.com/Endorium-Group/EndoriumUtils): the small Python library (logging, versions, config) our tools share

### Get involved

Found a bug or want a feature? [Open an issue](https://github.com/Endorium-Group/EndoriumFort-CE/issues/new/choose).
Questions about deploying it go to [Discussions](https://github.com/Endorium-Group/EndoriumFort-CE/discussions).
Security reports go through a [private advisory](https://github.com/Endorium-Group/EndoriumFort-CE/security/advisories/new) or to **security@endorium.space**, never a public issue.
Service status is published at [status.endorium.space](https://status.endorium.space).

For Enterprise licensing, partner trainings or anything else: **contact@endorium.space**

### Team

EndoriumFort is built by its three co-founders: **Louis TREARD**, **Cyril TILAN** and **Brewn DIGONNAUX-LANRELEC** (`firstname.lastname@endorium.space`).

<table>
  <tr>
    <td align="center"><a href="https://github.com/NergYR"><img src="https://github.com/NergYR.png?size=120" width="80" alt="NergYR"><br><b>NergYR</b></a><br><sub>Creator, lead developer</sub></td>
    <td align="center"><a href="https://github.com/BluenessDev"><img src="https://github.com/BluenessDev.png?size=120" width="80" alt="BluenessDev"><br><b>BluenessDev</b></a><br><sub>Releases</sub></td>
    <td align="center"><a href="https://github.com/sohukia"><img src="https://github.com/sohukia.png?size=120" width="80" alt="sohukia"><br><b>sohukia</b></a><br><sub>Contributor</sub></td>
  </tr>
</table>

Want your name here? Start with a [good first issue](https://github.com/Endorium-Group/EndoriumFort-CE/issues) or a pull request.
