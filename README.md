<div align="center">

<a href="https://portfolio-liart-iota-mxs8wauefa.vercel.app/">
  <img src="./assets/hero.svg" width="100%" alt="Harshit Singh — Full-Stack Developer · AI Builder"/>
</a>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2600&pause=800&color=22D3EE&center=true&vCenter=true&width=800&lines=%3E+booting+harshit.dev+...;%3E+Full-stack+apps+with+Next.js%2C+Node+%26+PostgreSQL;%3E+Real-time+systems+with+Socket.IO;%3E+Applied+AI+with+FastAPI+%2B+Scikit-Learn;%3E+Shipping+products+that+actually+work." alt="Typing intro"/>

<br/>

<a href="https://portfolio-liart-iota-mxs8wauefa.vercel.app/"><img src="https://img.shields.io/badge/PORTFOLIO-LAUNCH_%E2%86%97-22D3EE?style=for-the-badge&logo=vercel&logoColor=white&labelColor=020617"/></a>
<a href="https://www.linkedin.com/in/harshit-singh-dev/"><img src="https://img.shields.io/badge/LINKEDIN-CONNECT-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=020617"/></a>
<a href="https://leetcode.com/u/harshit_singh2007/"><img src="https://img.shields.io/badge/LEETCODE-166%2B_SOLVED-FFA116?style=for-the-badge&logo=leetcode&logoColor=white&labelColor=020617"/></a>
<a href="mailto:harshit971897@gmail.com"><img src="https://img.shields.io/badge/EMAIL-PING_ME-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=020617"/></a>
<a href="https://portfolio-liart-iota-mxs8wauefa.vercel.app/resume.pdf"><img src="https://img.shields.io/badge/RESUME-PDF-A855F7?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=020617"/></a>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=harshitsingh2007&style=for-the-badge&color=22D3EE&label=PROFILE+VIEWS&labelColor=020617" alt="Profile views"/>

</div>

<img src="./assets/divider.svg" width="100%"/>

## `> whoami`

```ts
const harshit = {
  role:       "Full-Stack Developer",
  education:  "BCA @ Geeta University (CGPA 8.05) — final year",
  location:   "Panipat, Haryana, IN",
  shipping:   ["SwasthFlow (HMS + AI)", "CODE-CRAFTS", "NEXTNOVA"],
  focus:      ["DSA & C++", "System Design", "Backend Architecture", "AI-Powered Apps"],
  experience: ["Software Services and Solutions — Intern", "Geeta Technical Hub — Intern"],
  status:     "🟢 Available for internships & engineering roles",
};
```

<img src="./assets/divider.svg" width="100%"/>

## `> ls ./tech-stack`

<div align="center">

| Layer | Stack |
| :---: | :---: |
| **Languages** | <img src="https://skillicons.dev/icons?i=cpp,c,js,ts,py,postgres&theme=dark" height="44"/> |
| **Frontend** | <img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,vite,html,css&theme=dark" height="44"/> |
| **Backend** | <img src="https://skillicons.dev/icons?i=nodejs,express,fastapi,prisma&theme=dark" height="44"/> <img src="https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white" height="44"/> |
| **Data & AI** | <img src="https://skillicons.dev/icons?i=mongodb,postgres,sklearn&theme=dark" height="44"/> <img src="https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white" height="44"/> |
| **Tools** | <img src="https://skillicons.dev/icons?i=git,github,vscode,postman,vercel&theme=dark" height="44"/> |

</div>

<img src="./assets/divider.svg" width="100%"/>

## `> ./deploy --featured`

### 🏥 SwasthFlow — Hospital Management System with AI &nbsp; ![LIVE](https://img.shields.io/badge/●_LIVE-22C55E?style=flat-square&labelColor=020617) ![FLAGSHIP](https://img.shields.io/badge/FLAGSHIP-A855F7?style=flat-square&labelColor=020617)

> Multi-tenant clinical queue & AI wait-time platform — coordinates patient triage, doctor desks, front-desk kiosks and admin telemetry with Socket.IO queues and FastAPI wait-time prediction.

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor':'#0f172a','primaryTextColor':'#e2e8f0','primaryBorderColor':'#22d3ee','lineColor':'#a855f7','fontFamily':'monospace'}}}%%
flowchart LR
    P([🧑 Patient Portal]):::c --> GW
    D([🩺 Doctor Desk]):::c --> GW
    K([🖥️ Front-desk Kiosk]):::c --> GW
    A([📊 Admin Telemetry]):::c --> GW
    GW{{Express API + JWT<br/>tenant isolation}} --> Q[[Priority min-heap queue<br/>Socket.IO rooms]]
    GW --> DB[(PostgreSQL · Prisma)]
    Q --> ML[🤖 FastAPI · Scikit-Learn<br/>wait-time prediction]
    ML --> Q
    classDef c fill:#020617,stroke:#22d3ee,color:#e2e8f0
```

<p>
<a href="https://swasthflow.me/"><img src="https://img.shields.io/badge/LIVE_SITE-swasthflow.me-22C55E?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=020617"/></a>
<a href="https://github.com/harshitsingh2007/hospital-management-webside"><img src="https://img.shields.io/badge/SOURCE-CODE-22D3EE?style=for-the-badge&logo=github&logoColor=white&labelColor=020617"/></a>
</p>

`React 18` `Vite` `Tailwind` `Node.js` `Express` `Socket.IO` `PostgreSQL` `Prisma` `JWT` `FastAPI` `Scikit-Learn` `Nodemailer`

<table>
<tr>
<td width="50%" valign="top">

### 🛒 CODE-CRAFTS &nbsp; ![LIVE](https://img.shields.io/badge/●_LIVE-22C55E?style=flat-square&labelColor=020617)

Full-stack e-commerce marketplace — 50+ product MERN storefront, JWT cart auth, Cloudinary media uploads, admin CRUD dashboard and AI recommendations.

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD
    UI[React Storefront] --> API[Node · Express REST]
    Admin[Admin Dashboard] --> API
    API --> DB[(MongoDB)]
    API --> CDN[Cloudinary]
    API --> AI[AI Recommendations]
```

<a href="https://code-crafts-frontend.vercel.app"><img src="https://img.shields.io/badge/LIVE-22C55E?style=for-the-badge&logo=vercel&logoColor=white&labelColor=020617"/></a>
<a href="https://github.com/harshitsingh2007/codeCrafts-frontend"><img src="https://img.shields.io/badge/SOURCE-22D3EE?style=for-the-badge&logo=github&logoColor=white&labelColor=020617"/></a>

</td>
<td width="50%" valign="top">

### 🤖 NEXTNOVA &nbsp; ![LIVE](https://img.shields.io/badge/●_LIVE-22C55E?style=flat-square&labelColor=020617)

AI-powered adaptive learning platform — AI tutor, adaptive roadmaps, live Socket.IO multiplayer quiz battles, XP streaks and student analytics.

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD
    S[Student Dashboard] --> AI[AI Tutor · Roadmaps]
    S --> Q[Quiz Arena · Socket.IO]
    Q --> XP[XP · Streaks · Leaderboards]
    AI --> DB[(MongoDB)]
    Q --> DB
```

<a href="https://next-nova-main.vercel.app"><img src="https://img.shields.io/badge/LIVE-22C55E?style=for-the-badge&logo=vercel&logoColor=white&labelColor=020617"/></a>
<a href="https://github.com/harshitsingh2007/NextNova"><img src="https://img.shields.io/badge/SOURCE-22D3EE?style=for-the-badge&logo=github&logoColor=white&labelColor=020617"/></a>

</td>
</tr>
</table>

<img src="./assets/divider.svg" width="100%"/>

## `> cat impact.log`

<div align="center">
  <img src="./assets/dashboard.svg" width="100%" alt="Impact dashboard"/>
</div>

<img src="./assets/divider.svg" width="100%"/>

## `> git log --stats`

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=harshitsingh2007&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github&include_all_commits=true&bg_color=020617&title_color=22d3ee&icon_color=a855f7&text_color=e2e8f0" height="175"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=harshitsingh2007&layout=donut&theme=tokyonight&hide_border=true&langs_count=6&bg_color=020617&title_color=22d3ee&text_color=e2e8f0" height="175"/>

<img src="https://streak-stats.demolab.com?user=harshitsingh2007&theme=tokyonight&hide_border=true&background=020617&ring=A855F7&fire=22D3EE&currStreakLabel=22D3EE" width="80%"/>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=harshitsingh2007&theme=tokyonight" width="100%"/>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=harshitsingh2007&theme=tokyonight" width="32%"/>
<img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=harshitsingh2007&theme=tokyonight" width="32%"/>
<img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=harshitsingh2007&theme=tokyonight&utcOffset=5.5" width="32%"/>

</div>

## `> leetcode --live`

<div align="center">
  <a href="https://leetcode.com/u/harshit_singh2007/">
    <img src="https://leetcard.jacoblin.cool/harshit_singh2007?theme=dark&font=JetBrains%20Mono&ext=heatmap&border=0&radius=12" width="80%" alt="LeetCode stats"/>
  </a>
</div>

## `> render --3d contributions`

<div align="center">
  <img src="https://raw.githubusercontent.com/harshitsingh2007/harshitsingh2007/output/profile-night-rainbow.svg" width="100%" alt="3D contribution calendar"/>
  <br/>
  <img src="https://raw.githubusercontent.com/harshitsingh2007/harshitsingh2007/output/github-contribution-grid-snake-dark.svg" width="100%" alt="Contribution snake"/>
</div>

<img src="./assets/divider.svg" width="100%"/>

## `> history --timeline`

<div align="center">
  <img src="./assets/timeline.svg" width="100%" alt="Mission log timeline"/>
</div>

<div align="center">

<img src="https://img.shields.io/badge/🏅_TOP_15-NATIONAL_HACKATHON_·_GNDEC-A855F7?style=for-the-badge&labelColor=020617"/>
<img src="https://img.shields.io/badge/🏅_TOP_15-INTERNAL_HACKATHON-22D3EE?style=for-the-badge&labelColor=020617"/>
<img src="https://img.shields.io/badge/⭐_4_STAR-HACKERRANK_C%2B%2B-22C55E?style=for-the-badge&labelColor=020617"/>
<img src="https://img.shields.io/badge/🛡️_CERT-CYBERSECURITY_FUNDAMENTALS-F472B6?style=for-the-badge&labelColor=020617"/>

</div>

<img src="./assets/divider.svg" width="100%"/>

<div align="center">

## `> ./connect.sh`

**Got an idea or a role in mind? Let's build something that ships.**

<a href="https://portfolio-liart-iota-mxs8wauefa.vercel.app/#contact"><img src="https://img.shields.io/badge/OPEN_A_CHANNEL-22D3EE?style=for-the-badge&logo=rocket&logoColor=white&labelColor=020617"/></a>
<a href="https://www.linkedin.com/in/harshit-singh-dev/"><img src="https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=020617"/></a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&height=140&color=0:22d3ee,50:a855f7,100:020617&section=footer&text=END%20OF%20TRANSMISSION&fontSize=18&fontColor=e2e8f0&fontAlignY=72" width="100%"/>

</div>
