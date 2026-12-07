## Luca Borruto

**DevOps / Platform Engineer, based near Geneva.**<br>
<sub>Archamps, France · on the Geneva border · French national, eligible for Swiss G permit · French (native), English (fluent)</sub>

[luca-borruto.com](https://luca-borruto.com) · [CV](https://luca-borruto.com/luca-borruto-cv.pdf) · [LinkedIn](https://www.linkedin.com/in/lborruto/) · [Notes](https://docs.luca-borruto.com)

At [Agicap](https://agicap.com) I own the internal platform and IT infrastructure: ~800 users
across 8 offices in Europe and the US, and the network of four of them. I run projects end to end,
from scoping the need to go-live, and I mentor an apprentice. The platform runs on Kubernetes (GKE,
AKS), Terraform applied through Atlantis, GitOps with ArgoCD, Vault, Prometheus, Grafana and Loki,
along with the tools I build for it. Before that, six years in IT: system administration,
infrastructure projects on a SEVESO-classified industrial site, and technical support.

<table>
  <tr>
    <td align="center" width="25%"><b>8 yrs</b><br><sub>in IT</sub></td>
    <td align="center" width="25%"><b>31</b><br><sub>apps on the platform</sub></td>
    <td align="center" width="25%"><b>&lt; 90 s</b><br><sub>to roll back</sub></td>
    <td align="center" width="25%"><b>2,871</b><br><sub>Okta resources in Git</sub></td>
  </tr>
</table>

### At work

- **Kubernetes platform with GitOps CI/CD.** GKE with Terraform, Atlantis, ArgoCD and Vault.
  Rollback went from ~2 h to under 90 s, and every infrastructure change is reviewed by pull request.
- **Kubernetes operator for Okta.** Accounts, groups and applications are declared in Git and
  applied by the operator, with guards against mass deletion and a preview environment.
- **Alfred, an LLM IT-support bot on Slack.** Claude with RAG over the Notion knowledge base, now
  the single entry point to IT for the whole company: 4,389 messages from 439 people and 823 tickets
  opened through it over the last 90 days.
- **Telephony migration on a SEVESO high-threshold site** (Elkem Silicones). VoIP for 570
  employees, with no safety-related downtime.

The full case studies are on [luca-borruto.com](https://luca-borruto.com).

### Side projects

- **[Kelvin](https://github.com/lborruto/kelvin)**: self-hosted control for Cozytouch electric
  radiators: rooms, weekly schedules, Linky energy history and what it costs on your tariff, with a
  read-only MCP server for Claude. Python, PWA, Docker.
- **[indexof](https://github.com/lborruto/indexof)**: a file server for the home network: nginx's
  "Index of /" plus login, uploads, search, zips and direct play. nginx, Shell, Docker.
- **[jackstream](https://github.com/lborruto/jackstream)**: a Stremio addon backed by Jackett. One
  20 MB Go container.
- **[mcp-leclerc-drive](https://github.com/lborruto/mcp-leclerc-drive)**: an MCP server that fills an
  E.Leclerc Drive cart from Claude, through a real Chrome. Hardened continuation of an unmaintained
  project. TypeScript.

<details>
<summary><b>For fun</b></summary>

- **[sims2-ds-hd](https://github.com/lborruto/sims2-ds-hd)**: The Sims 2 for the Nintendo DS played
  like a console game: one widescreen window, a controller, and every touch-screen menu redrawn in
  HD from the game's memory. Bring your own game. C++, SDL2, melonDS.
- **[Pokémon Fulldex](https://github.com/mamesj/pokemon-fulldex)** (contributor): the Pokémon DS and
  GBA games in widescreen at 60 fps, on PC, Mac, handhelds, phones and Switch. French ROM support:
  tested on the original seven DS games, added the missing weather functions. C++.
- **Black Ops II Zombies mods** (Plutonium T6): [Magmagat for Mob of the Dead](https://github.com/lborruto/t6_motd_magmagat)
  and [Dead Frequency](https://github.com/lborruto/t6_dead_frequency), a new Easter egg for TranZit.
  GSC.

</details>

### Toolbox

<table>
  <tr><td><b>Cloud &amp; platform</b></td><td>Kubernetes, GCP, Azure, AWS, Docker, vSphere</td></tr>
  <tr><td><b>IaC &amp; delivery</b></td><td>Terraform, Atlantis, ArgoCD, Helm, GitHub Actions</td></tr>
  <tr><td><b>Observability</b></td><td>Prometheus, Grafana, Loki, ELK</td></tr>
  <tr><td><b>Identity &amp; security</b></td><td>Okta, Vault, Intune, Apple Business Manager, FreeRADIUS</td></tr>
  <tr><td><b>Languages</b></td><td>Go, Python, TypeScript, Bash</td></tr>
</table>
