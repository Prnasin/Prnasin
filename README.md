<!-- STYLE: "Profile as code" + timeline. Your resume as a TypeScript class, plus a Mermaid timeline (GitHub renders Mermaid natively). -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:3178C6,100:E0234E&height=120&text=class%20AparnaSingh&fontColor=ffffff&fontSize=42&fontAlign=50&fontAlignY=55&animation=fadeIn" />
</p>

```typescript
// aparna.ts — the most up-to-date version of my resume 🙂

@Injectable()
export class AparnaSingh implements SoftwareDeveloper {
  readonly education = {
    degree: "B.Tech, Computer Science & Business Systems",
    college: "SoIT, RGPV Bhopal",
    graduating: "May 2027",
  };

  readonly focus = ["Secure infrastructure", "DevSecOps", "Backend systems", "Agentic AI"];

  readonly stack = {
    languages: ["TypeScript", "JavaScript", "Python", "C++"],
    backend:   ["Node.js", "NestJS", "Express", "Next.js", "React"],
    devops:    ["Docker", "Kubernetes", "Terraform", "GitHub Actions", "Jenkins", "AWS", "Nginx"],
    data:      ["MySQL", "MongoDB", "Redis"],
  };

  readonly shipped: Project[] = [
    { name: "Zero Trust Security Engine", wins: ["<50ms policy eval", "3,000+ logs/sec", "100% endpoints"] },
    { name: "DevSecOps Pipeline",         wins: ["-95% vuln noise", "blocks exploited CVEs", "$0 cost"] },
    { name: "Nerd Extension",             wins: ["1-click AI code explainer", "ML code/text detection"] },
  ];

  currentlyLearning(): string { return "DSA in C++"; }
  isOpenToWork(): boolean    { return true; } // → prnasinghh@gmail.com
}
```

## 🗺️ My journey

```mermaid
timeline
    title Aparna's build log
    Oct 2024 : Student Coordinator, The Persona (RGPV)
             : Led content team, 200+ participant events
    Mar 2026 : Nerd Extension
             : AI code explainer + ML detection
    May 2026 : Zero Trust Security Engine
             : NestJS, Redis Streams, risk engine
    Aug 2026 : DevSecOps Pipeline
             : Trivy, EPSS, CISA KEV, Gemini triage
    May 2027 : Graduation 🎓
             : Next stop — SDE role
```

## 🏗️ How my DevSecOps pipeline works

```mermaid
flowchart LR
    A[Push / PR] --> B[Docker build]
    B --> C[Trivy scan]
    C --> D[EPSS + CISA KEV enrichment]
    D --> E{Actively exploited?}
    E -- yes --> F[❌ Block deploy]
    E -- no --> G[✅ Ship]
    D --> H[Gemini AI triage]
    H --> I[Slack alert + fix commands]
```

## 📈 Activity

<p align="center">
  <img width="95%" src="https://github-readme-activity-graph.vercel.app/graph?username=Prnasin&theme=react-dark&hide_border=true&area=true" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/aparna-singh"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:prnasinghh@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://x.com/APARNAsinghaniy"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" /></a>
</p>
