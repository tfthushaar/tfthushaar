<img src="https://capsule-render.vercel.app/api?type=rect&color=0:000000,60:3D0010,100:FF003C&height=170&section=header&text=K%20N%20THUSHAAR%20RANGAN&fontSize=38&fontColor=FFFFFF&fontAlignY=42&desc=developer%20%2F%2F%20bangalore&descAlignY=66&descSize=15&animation=fadeIn" width="100%" alt="K N Thushaar Rangan, developer, Bangalore" />

<div align="center">

**[LinkedIn](https://linkedin.com/in/k-n-thushaar-rangan-4668352300)** &nbsp;|&nbsp; **[thushaarrangan@gmail.com](mailto:thushaarrangan@gmail.com)** &nbsp;|&nbsp; open to full-time &amp; freelance

**60,000+ downloads** &nbsp;|&nbsp; **3 mods shipped on Nexus** &nbsp;|&nbsp; **6 deployments live**

</div>

Full-stack and applied-AI engineer building finance and ERP systems for Indian businesses, with production deployments. The domain is the hard part: RERA escrow entitlement, GST and TDS exposure, Indian payroll and income tax, multi-company ledgers, Tally reconciliation. I model it into a schema, put a tested API over it, build the interface people actually use, and run the infrastructure it sits on. I also build real-time systems and machine learning from first principles, which accounts for the rest of the work below.

---

## Featured Projects

<table>
<tr><td width="100%">

### `01` &nbsp; [Cyberbane](https://github.com/tfthushaar/CyberBane)
**60,000+ downloads** | [Nexus Mods](https://www.nexusmods.com/cyberpunk2077/mods/35847) | v2.9.2 | expansions: [MADMAX](https://github.com/tfthushaar/CyberBane-MADMAX), [Corpo](https://github.com/tfthushaar/CyberBane-CORPOCUNT)

A reputation system that grew into a faction simulation, then into a platform other mods build on. Reputation travels on witnesses and each district makes up its own mind about you, so killing everyone means nobody learns who did it, and whoever escapes returns as a named Rival with a rank, the scars from how you hurt them and bodyguards of their own. Every gang holds turf earning it money daily, so you can back a side, set two gangs on each other with a lie, or buy your way out, and anyone you walk up to answers in the game's own voices, with V's replies cut from the shipped story audio. Rivals you spare twice can be recruited into a crew you arm, train and name, who guard your building, run jobs, and go to war for a district that then flies your colours and pays you a daily tax. 4.8 MB of Redscript across 196 files, two game versions from one download, and a versioned API that add-ons compile against instead of its internals, guarded so they degrade to nothing against a missing or older base. Two expansions now ship on it: MADMAX, which takes the game to the Badlands with four Nomad Nations, convoy raids and a code to keep, and Corpo, which turns five corporations into institutions that keep a file on what you cost them and hire you accordingly, each richer with the other installed.

Redscript, RED4ext / Codeware, PowerShell

</td></tr>
<tr><td>

### `02` &nbsp; Vera ERP, *major contributor*
**three companies in production** | veraenterprises.in | *source private*

A multi-company ERP running three legal entities off one database, every record company-scoped behind a switcher. Built as a custom Frappe app extending ERPNext and HRMS without touching core, with the Frappe desk sealed off so staff only ever meet the React SPA: hiring and a candidate pipeline, leave and expense approvals, live attendance from Jibble, a CRM pipeline with stage approvals, and a quotation studio that turns site measurements into a priced document. A local Ollama model runs the assistant, insights and Tally enrichment, so nothing leaves the box. Self-hosted on bare metal behind nginx, gunicorn and a Cloudflare tunnel.

TypeScript, Python, ERPNext / Frappe, React, MariaDB, Redis, Ollama, nginx

</td></tr>
<tr><td>

### `03` &nbsp; [Lekhara](https://github.com/tfthushaar/lekhara)

Tells a Karnataka builder what they can legally draw from their RERA escrow account today, prepares the architect's, engineer's and CA's certificates, and catches the GST and TDS traps before they turn into bills. Books arrive from Tally read-only, bank statements and GSTR-2B reconcile without counting the same rupee twice, and every figure traces back to its source document. Nine engines, one per obligation.

Python, FastAPI, PostgreSQL, SQLAlchemy, Next.js, Docker

</td></tr>
<tr><td>

### `04` &nbsp; [Trading Engine](https://github.com/tfthushaar/trading-engine-mvp)
**live** | [trading-engine-mocha.vercel.app](https://trading-engine-mocha.vercel.app)

Every layer, backward pass and optimiser written from scratch in NumPy: LSTM and GRU with backpropagation through time, dilated causal convolutions, multi-head attention. Proven correct twice over, by finite differences against a deliberately broken control that has to fail, and by matching PyTorch to 1e-10 on every parameter gradient. Accuracy lands at 55.2% against a 55.1% base rate, so the product sells the ranking instead, and a better-calibrated model that ranked worse was measured and then left unshipped.

Python, NumPy, PyTorch, Next.js, FastAPI

</td></tr>
<tr><td>

### `05` &nbsp; [HRMS](https://github.com/KernelLex/hrms), *major contributor*
**live demo** | [hrms-amogh24.vercel.app](https://hrms-amogh24.vercel.app)

An HR module where every fact is dated, so you can read anyone's pay, position or address as it stood on any past date, and a correction applies from the day it took effect without erasing what came before. Indian payroll and income tax with Form 16, leave accrual ledgers, approval routing across four roles, and WCAG 2.1 AA checked on every change. 3.3 MB of TypeScript.

TypeScript, Next.js, Drizzle, SQLite

</td></tr>
<tr><td>

### `06` &nbsp; [Metakai Trainer](https://github.com/tfthushaar/Metakai-Trainer)
[coach console](https://metakai-coach.vercel.app) | [member app](https://metakai-train.vercel.app)

Coaching software a gym runs under its own brand. A gym registers with its name, colours and logo, sends one link or prints a QR for the front desk, and members land in an app wearing the gym's identity with nothing to install; each trainer gets their own link, so whoever joins through it is theirs. The coach console ranks who needs attention today, the members who have gone quiet, missed sessions, stopped logging or drifted from their goal, each with an AI brief of their last few weeks beside the weight, macro and session charts, and workouts built from 876 exercises appear in the member's app on the day they are scheduled.

TypeScript, React Native (Expo), React, Supabase, PostgreSQL

</td></tr>
<tr><td>

### `07` &nbsp; [Calibrated Autonomy for Financial Reconciliation](https://github.com/tfthushaar/CAPSTONE)
[research paper](https://github.com/tfthushaar/CAPSTONE/blob/main/PAPER.md) | [results](https://github.com/tfthushaar/CAPSTONE/blob/main/docs/RESULTS.md)

Research into where a language model earns its place when the ground truth is arithmetic. A deterministic resolver settles everything arithmetic can at 20,513 tx/sec and the model sees only the residual. On phrasing neither reader was tuned for, the best keyword rule I could write asserts a fee the text explicitly denies in 38.3% of judgements, against 0.2% for the model. 619 tests, and every figure reproduces without an API key.

Python, TypeScript, Docker, pytest

</td></tr>
<tr><td>

### `08` &nbsp; [Biodiversity Monitoring](https://github.com/tfthushaar/biodiversity), *team project*
[live dashboard](https://biodiversity-ecru.vercel.app) | [API docs](https://biodiversity-4xvo.onrender.com/docs)

Tracks invasive species across six national parks on three continents, identifying them from photos and mapping where they concentrate against 31 peer-reviewed papers, each claim carrying a verbatim quote. Deliberately narrow where it counts: GBIF contributes only preserved specimens that trace back to a collection, and the two statistical questions refuse to answer until the data clears stated minimums.

Python, FastAPI, PostGIS, GraphQL, React

</td></tr>
<tr><td>

### `09` &nbsp; [Hotswap](https://github.com/tfthushaar/HotSwap)
[Nexus Mods](https://www.nexusmods.com/cyberpunk2077/mods/37634) | v1.2.1

Five complete builds for V, swapped from the inventory in one click, covering cyberware, quickhacks, weapons, mods, perks and attributes. A switch replays a respec in the right order and puts V back intact if any piece fails to go on. Ask a slot for suggestions and it assembles five archetypes out of the gear you actually own, spending limited cyberware capacity where it counts and taking the silenced pistol over the louder one for a stealth build. One source tree ships to two game versions through a build step that rewrites it into the older layout.

Redscript, RED4ext / Codeware, PowerShell

</td></tr>
<tr><td>

### `10` &nbsp; [Iconic Arms](https://github.com/tfthushaar/Mantis-Blades-Byakko)
[Nexus Mods](https://www.nexusmods.com/cyberpunk2077/mods/36332) | v1.8.1 | [demo video](https://youtu.be/HXAbBZSZKQc)

Sixteen iconic melee weapons' real stats, selectable per cyberarm across Mantis Blades and Gorilla Arms. Each profile is read out of the game's own records when you equip the arm rather than hardcoded, with a hand-written fallback and a diagnostic key that tells you which of the two you are looking at, and the iconic's actual ability is lifted off the hidden mod the game fits to it instead of being reimplemented. Several effects track live state: Scalpel while a Sandevistan runs, Jinchu-Maru and Cocktail Stick under Optical Camo, the Byakko's burst on a kill, Sihil's window on a dash. Every speed effect is clamped under the animation ceiling so the light-attack chain keeps alternating arms.

Redscript, PowerShell

</td></tr>
</table>

---

## Tech Stack

<table>
<tr>
<td><code>LANGUAGES</code></td>
<td>

Python, TypeScript, C++, Kotlin, Redscript, SQL

</td>
</tr>
<tr>
<td><code>FRONTEND &amp; MOBILE</code></td>
<td>

React, Next.js, React Native (Expo), Capacitor, Tailwind

</td>
</tr>
<tr>
<td><code>BACKEND &amp; DATA</code></td>
<td>

FastAPI, ERPNext / Frappe, PostgreSQL, Supabase, MariaDB, Redis, SQLAlchemy, GraphQL, nginx

</td>
</tr>
<tr>
<td><code>ML</code></td>
<td>

PyTorch, NumPy, pandas, scikit-learn, Ollama, Hugging Face Transformers

</td>
</tr>
<tr>
<td><code>INFRA</code></td>
<td>

Docker, GitHub Actions, AWS, Vercel, Cloudflare, Linux

</td>
</tr>
</table>

Also used: PostGIS, Three.js, Streamlit, Jupyter, Flask, Terraform, Ansible, Jenkins.

---

## Currently

Taking [Lekhara](https://github.com/tfthushaar/lekhara) to its first builders in Bengaluru, and shipping [Cyberbane](https://github.com/tfthushaar/CyberBane) and [Hotswap](https://github.com/tfthushaar/HotSwap) against whatever the Nexus bug reports bring in. Always up for building something with people who care about the thing they are making.

**[thushaarrangan@gmail.com](mailto:thushaarrangan@gmail.com)**

<div align="center">

<img src="https://streak-stats.demolab.com/?user=tfthushaar&hide_border=true&background=0D0D0D&stroke=FF003C&ring=FF003C&fire=FF003C&currStreakNum=FFFFFF&sideNums=FFFFFF&currStreakLabel=FF003C&sideLabels=FFFFFF&dates=8B8B8B&excludeDaysLabel=8B8B8B" alt="Contribution streak" />

</div>
