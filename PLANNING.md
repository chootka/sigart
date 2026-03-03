# SIGART — Planning Document

## What is SIGART?

SIGART is a practice that unites signal art, protocols, networking, web development, electronics, and critical thinking — through the lens of art and culture. It's not just technical. It's about learning these skills in order to reimagine and redesign. To interrogate systems. To trust your instincts.

The curricula, the book, the tools, the projects — they're all expressions of the same practice.

---

## Structure

```
SIGART
├── the practice (art + infrastructure + critical thinking)
├── the book
├── the curricula (teaching the practice)
├── the tools + projects (artifacts of the practice)
└── the site (home for all of it)
```

---

## Curricula

Four curricula, each an entry point into the same world:

| Curriculum | SIGART domain | Core question |
|---|---|---|
| **Homegrown Tools & Self-Hosted Infra** | Infrastructure, autonomy, self-sufficiency | What does it mean to own your tools? |
| **Signal Art** | Radio, protocols, mesh, esoteric communication | How do we communicate differently? |
| **Radical Networks** | Networking, p2p, decentralization | How do we connect differently? |
| **Critical AI Studies** | Interrogating the machine, counter-practices | Who builds these systems and for whom? |

These overlap intentionally. Meshtastic shows up in both homegrown infra and signal art. Self-hosted AI shows up in both homegrown infra and critical AI. The curricula are entry points, not silos.

### Critical AI as a thread

Critical AI is both a standalone curriculum AND a thread woven through every other curriculum:

- **Homegrown infra** — self-hosting AI as an act of refusal. What does it mean to run your own model vs. using OpenAI's API?
- **Signal art** — AI and communication systems. Who controls the protocol? Esoteric/adversarial approaches to machine learning as art practice
- **Radical networks** — federated/decentralized AI, data sovereignty, community-owned models

### Per-curriculum package (the repeatable formula)

Each curriculum ships with:

| Component | Format | Notes |
|---|---|---|
| **Syllabus** | Markdown + PDF export | Week-by-week breakdown, learning objectives, prerequisites |
| **Disk image** | `.img` for Raspberry Pi / `.ova` for VM | Pre-configured env with all tools installed |
| **Tutorials** | Markdown (exportable to PDF) | Step-by-step walkthroughs, one per topic |
| **Cheat sheets** | Single-page PDFs | Quick reference |
| **Readings** | Annotated bibliography | Links + notes on why each reading matters |
| **Sample apps** | Code in subdirectories | Working examples students can clone and run |
| **Notes** | Markdown | Lecture notes, discussion prompts, context |
| **Video series** | 1 per week, ~15 min | Hosted on PeerTube + optionally YouTube |

---

## Curriculum Details

### Homegrown Tools & Self-Hosted Infrastructure

Existing repo: `homegrown-tools-self-hosted-infrastructures`

| Module | Topics |
|---|---|
| Weeks 1-2 | Command line basics, terminal, bash scripting, automation, cron |
| Weeks 3-4 | Self-hosted web server, YunoHost, DNS, deploying apps |
| Weeks 5-6 | Mesh networking, LoRa, Meshtastic, MQTT, resilient design |
| Weeks 7-8 | Self-hosted AI, Ollama, local LLMs, API integration, prompt design |
| Weeks 9-10 | P2P and local-first tools, IPFS, content addressing, Obsidian |
| Weeks 11-12 | Integration, Raspberry Pi deployment, documentation, sustainability |

Existing resources: slides (week 1-2), CLI cheat sheet, sample apps (pinguin, upcheck, ascii-shader, network-waves), scaffold script, YunoHost/Pi tutorials.

### Signal Art

| Module | Topics |
|---|---|
| Radio fundamentals | HF, LoRa, JS8, radio as medium |
| Meshtastic deep dive | MQTT server, mesh over HF, Meshtastic tel mod |
| Protocols as art | Patchwork protocol (as a quilt), chemical protocol, esoteric protocols |
| Esolangs & weird tools | Weird compilers, interpreters, esolangs, CLI tools |
| Building your own | Own protocol design, Delinquent Daemons |
| JS8 & web | JS8 interface for web, radio-internet bridges |

Hardware: RPi 5 for radio control, Mac Air as radio computer.

Disk image: RPi 5 with radio control software, Meshtastic, JS8Call, custom tools.

### Radical Networks

*(To be developed — draw from existing dWeb curriculum and networking materials)*

### Critical AI Studies

| Module | Topics |
|---|---|
| History & context | From cybernetics to GPT, Turing, military origins, corporate capture |
| Politics of data | Training data, consent, bias, Mechanical Turk, ghost labor |
| How models actually work | Demystifying: tokenization, embeddings, attention, inference — hands on |
| Self-hosted AI | Ollama, local models, what "open" actually means (weights vs training vs governance) |
| Environmental cost | Energy, water, hardware supply chains |
| Surveillance & control | Facial recognition, predictive policing, automated borders |
| Counter-practices | Adversarial ML, data poisoning as art, model auditing, building your own tools |
| Imagination | What would AI look like if communities built it? Speculative/artistic approaches |

Disk image: Ollama + small models, Jupyter, auditing tools, datasets for bias investigation, sample adversarial art projects.

---

## The Book

**Working title:** SIGART (or Signal Art)

The book and the curricula feed each other. Teaching reveals what matters. The book gives the curricula their theoretical backbone.

### Outline

| Chapter | Focus | Draws from |
|---|---|---|
| Ch 1 | History of the conference | SIGART history, context, how this started |
| Ch 2 | Theoretical chapter | The "why" — autonomy, critical infrastructure, art as methodology |
| Ch 3 | Interrogating systems, even how we count | Esolangs, esoteric protocols, chemical protocol, binary, critical AI |
| Ch 4 | Describing what you can't describe yet | Signal art as practice, trusting instinct, art beyond explanation |
| Ch 5? | AI, labor, refusal | Critical AI, self-hosting as resistance, who builds and who benefits |

Key themes: encoding, encryption (these really interest people).

---

## Projects

Standalone tools and experiments that emerge from the practice:

- **Patchwork Protocol** — "as a quilt"
- **Delinquent Daemons**
- **Meshtastic MQTT over HF**
- **Esoteric protocols / chemical protocol**
- **Esolangs** — weird compilers, interpreters
- **JS8 web interface**
- **Meshtastic tel mod**

---

## Delivery & Infrastructure

### Site

Static site (Hugo), deployed to:
- **YunoHost** — practice what you preach
- **Hetzner VPS** — reliability + reach

### Disk images

Two targets per curriculum:
- **Raspberry Pi** — `.img` files built with pi-gen
- **VM** — `.ova` files built with Packer

### Video series

- 1 video/week, ~15 minutes, focused tutorials
- Hosted on PeerTube (self-hosted) and optionally YouTube for reach
- Terminal recordings with asciinema for embeddable demos
- Each video maps to a curriculum module

### Office hours

- 2x/week: one structured Q&A, one open co-working/troubleshooting
- Booking via Cal.com or self-hosted equivalent
- Schedule posted on site

---

## Phased Rollout

| Phase | What | Output |
|---|---|---|
| **1. Foundation** | Set up site repo, Hugo, deploy pipeline to YunoHost + Hetzner | Live site with landing page |
| **2. First curriculum** | Migrate homegrown-infra into new structure, write syllabus, organize resources | First curriculum live |
| **3. Disk images** | Pi-gen + Packer configs for homegrown-infra | Downloadable .img and .ova |
| **4. Video series** | Start recording homegrown-infra, 1/week | Episodes on site |
| **5. Office hours** | Set up booking, announce schedule | 2x/week live sessions |
| **6. Signal art** | Build out syllabus + resources, RPi 5 radio image | Second curriculum live |
| **7. Critical AI** | Build out syllabus + resources, AI disk image | Third curriculum live |
| **8. Book** | Flesh out outline, start drafting alongside teaching | Drafts in repo |
| **9. Radical networks** | Build out using dWeb materials + networking notes | Fourth curriculum live |

---

## Directory Structure

```
sigart/
│
├── PLANNING.md                    # this file
│
├── about/                         # the practice, artist statement
│
├── book/                          # the SIGART book
│   ├── outline.md
│   ├── drafts/
│   └── references/
│
├── curricula/
│   ├── _template/                 # reusable skeleton for any new curriculum
│   │   ├── syllabus-template.md
│   │   └── resource-template.md
│   │
│   ├── homegrown-infra/
│   │   ├── syllabus.md
│   │   ├── disk-images/
│   │   │   ├── pi/
│   │   │   └── vm/
│   │   ├── resources/
│   │   │   ├── tutorials/
│   │   │   ├── cheat-sheets/
│   │   │   ├── readings/
│   │   │   ├── sample-apps/
│   │   │   └── notes/
│   │   └── videos/
│   │
│   ├── signal-art/
│   │   ├── syllabus.md
│   │   ├── disk-images/
│   │   │   ├── pi/
│   │   │   └── vm/
│   │   ├── resources/
│   │   │   ├── tutorials/
│   │   │   ├── cheat-sheets/
│   │   │   ├── readings/
│   │   │   ├── sample-apps/
│   │   │   └── notes/
│   │   └── videos/
│   │
│   ├── radical-networks/
│   │   ├── syllabus.md
│   │   ├── disk-images/
│   │   ├── resources/
│   │   └── videos/
│   │
│   └── critical-ai/
│       ├── syllabus.md
│       ├── disk-images/
│       │   └── vm/
│       ├── resources/
│       │   ├── tutorials/
│       │   ├── cheat-sheets/
│       │   ├── readings/
│       │   ├── sample-apps/
│       │   └── notes/
│       └── videos/
│
├── projects/
│   ├── patchwork-protocol/
│   ├── delinquent-daemons/
│   ├── meshtastic-mqtt-hf/
│   ├── esoteric-protocols/
│   ├── esolangs/
│   └── js8-web-interface/
│
├── office-hours/
│
├── site/                          # Hugo site (to be set up)
│
└── videos/                        # index across all curricula
```

---

## Open Questions / TODO

- [ ] Domain name — sigart.org? something else?
- [ ] Review existing `__sigart__` curriculum docs and `dWeb-curriculum` for material to migrate
- [ ] Radical networks curriculum — what exists already?
- [ ] Video recording setup — what tools?
- [ ] Office hours platform — Jitsi (self-hosted)? BigBlueButton?
- [ ] Licensing for curricula — MIT? Creative Commons?
