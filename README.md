<!-- ───────────────────────── HEADER ───────────────────────── -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=190&section=header&text=noahwannagohome&fontSize=40&fontColor=e0f7fa&fontAlignY=38&desc=AI%20Platform%20Engineer&descSize=16&descAlignY=58&animation=fadeIn" alt="noahwannagohome"/>
</p>

<p align="center">
  <a href="https://github.com/noahwannagohome">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=2800&pause=900&color=4DD0E1&center=true&vCenter=true&width=620&lines=%24+kubectl+get+pods+-n+llm-serving;gateway-7f9c%E2%80%A6+1%2F1+Running;inference-0%E2%80%A6+1%2F1+Running;%E2%86%92+I+keep+the+tokens+flowing." alt="typing"/>
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/role-AI%20Platform%20Engineer-0f2027?style=flat-square&labelColor=203a43&color=2c5364"/>
  <img src="https://img.shields.io/badge/focus-LLM%20Serving-0f2027?style=flat-square&labelColor=203a43&color=00838f"/>
  <img src="https://img.shields.io/badge/runs%20on-on--prem%20K8s-0f2027?style=flat-square&labelColor=203a43&color=00acc1"/>
  <img src="https://komarev.com/ghpvc/?username=noahwannagohome&style=flat-square&color=26c6da&label=visitors"/>
</p>

<br/>

### `POST /v1/whoami`

```jsonc
// 200 OK · x-served-by: noah
{
  "name": "Noah",
  "role": "AI Platform Engineer",
  "what_i_do": [
    "build & run on-prem LLM serving platforms",
    "own the API gateway in front of the inference engine",
    "write the ops tooling that keeps it observable and boring",
    "ship it all onto Kubernetes"
  ],
  "motto": "fast tokens, quiet pagers",
  "status": "wanna go home 🏠 — but only after p99 is green"
}
```

<br/>

### 🛰️ Where I sit in the request path

```mermaid
flowchart LR
    U([👤 Client / App]) -->|HTTPS| G
    subgraph K8S["☸️ On-prem Kubernetes"]
        direction LR
        G["🚪 API Gateway<br/><sub>auth · rate-limit · routing</sub>"] --> E["🧠 Inference Engine<br/><sub>GPU pods</sub>"]
        O["🛠️ Ops Tooling<br/><sub>metrics · deploy · alerts</sub>"] -. watches .-> G
        O -. watches .-> E
    end
    classDef mine fill:#00838f,stroke:#4dd0e1,color:#fff;
    class G,O mine;
```

<sub>Teal boxes = the parts I build and get paged for.</sub>

<br/>

### 🔒 Why my public repo list looks quiet

> My day job lives on an **air-gapped, self-hosted Git server** inside the company network —
> no commits from there ever reach GitHub, so this graph only shows the small slice I do in public.
> The table below is the rest of the iceberg 🧊

| | Project | What it is | Visibility |
|:-:|---|---|:-:|
| 🚪 | **LLM API Gateway** | OpenAI-compatible entry point for internal LLMs — auth, quotas, routing, streaming | ![](https://img.shields.io/badge/-internal%20Git-37474f?style=flat-square&logo=git&logoColor=white) |
| 🛠️ | **Serving Ops Toolkit** | Dashboards, alerts and runbooks-as-code for the inference fleet | ![](https://img.shields.io/badge/-internal%20Git-37474f?style=flat-square&logo=git&logoColor=white) |
| ☸️ | **K8s Deploy Pipeline** | Manifests / charts and rollout flow for model-serving workloads | ![](https://img.shields.io/badge/-internal%20Git-37474f?style=flat-square&logo=git&logoColor=white) |
| 🗺️ | [**model-diorama**](https://github.com/noahwannagohome/model-diorama) | 그림으로 보는 신경망 구조와 실행 기술 · Neural network architectures and the techniques that run them, illustrated · [Live](https://modeldiorama.vercel.app/) | ![](https://img.shields.io/badge/-public-00838f?style=flat-square&logo=github&logoColor=white) |

<br/>

### 🗺️ Public side project

<p align="center">
  <a href="https://github.com/noahwannagohome/model-diorama">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=noahwannagohome&repo=model-diorama&theme=midnight-purple&bg_color=0f2027&title_color=4dd0e1&icon_color=4dd0e1&text_color=e0f7fa&border_color=2c5364" alt="model-diorama"/>
  </a>
</p>

<br/>

### 🧰 Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=kubernetes,docker,linux,nginx,py,go,ts,prometheus,grafana,githubactions&perline=10&theme=dark" alt="stack"/>
</p>

<br/>

<!-- ───────────────────────── FOOTER ───────────────────────── -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=110&section=footer" alt="footer"/>
</p>
