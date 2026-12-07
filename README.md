# Gustavo Puerta

### Technical Product Owner · Data Science & AI

I turn business problems into data and AI products that reach production. 10+ years across business, data and technology, with clients and teams in 11 countries across the Americas: banking and loyalty, telecom, logistics, healthcare, agribusiness and the public sector. With an M.Sc. in Data Science from Pontificia Universidad Javeriana Cali (thesis defended in December 2026), I prioritize with a business lens and build side by side with engineering and data teams.

📍 Cali, Colombia · [LinkedIn](https://www.linkedin.com/in/gustavopuerta) · [gustavop627@gmail.com](mailto:gustavop627@gmail.com) · Open to Product Owner, Product Manager and data roles, remote or relocation

## Featured work

### 🩺 Thyroid nodule malignancy from ultrasound · M.Sc. thesis

A reproducible ML pipeline, built in a team of three, that estimates whether a thyroid nodule is malignant from its ultrasound images. It combines texture radiomics (GLCM), ACR TI-RADS features computed with OpenCV and a unified expert criterion from three radiologists (Dawid–Skene), and benchmarks 11 models, from logistic regression to TabPFN and a ResNet-18 CNN, across 5 evaluation scenarios.

- **Statistical rigor:** bootstrap confidence intervals, permutation tests, Benjamini–Hochberg correction across every run, and Grad-CAM to check where the network actually looks.
- **Engineering:** a reproducible Google Colab pipeline with resumable checkpoints and 28 tracked versions with a change log.

Code in a private repository shared with co-authors and advisor\
`Python` `PyTorch` `scikit-learn` `XGBoost` `LightGBM` `TabPFN` `Optuna` `OpenCV`

### 📄 AI form-filling assistant · *Diligenciador de formularios*

Every customer sends its own supplier-registration form, in Excel or PDF. This tool recognizes the layout, pre-fills what the company already knows, asks each department only for what is missing, validates every value and returns the customer's original file filled in, with audit trail and process metrics.

- **Impact:** 67–72% of each form filled on upload in tests. Designed to take a form from ≈3.6 h to ≈0.6 h of work (−83%, reference times).
- **AI only where it adds value:** the LLM reads a new layout once; deterministic, tested code does the rest (22 API routes, 54 automated checks).
- **One app, two platforms:** a Microsoft 365 edition (Copilot Studio, Power Automate, SharePoint, Azure Functions) and a twin edition in Claude.

**[Showcase repository →](https://github.com/GustavoAPuerta/diligenciador-formularios-ia)** · full product in a private repository\
`Python` `Azure Functions` `Copilot Studio` `Power Automate` `SharePoint` `JavaScript` `Claude`

### 🎙️ Project-aware meeting copilot · in development

A copilot that joins your meetings already knowing the project: backlog, decisions, documents and past meetings. Before the call it prepares a briefing. During the call it brings up the right context card when a topic comes up. After the call it drafts decisions and action items and writes them back to the project tools, with your approval.

- **Building now:** the real-time core, with pre-generated context cards, embedding-based retrieval and a private teleprompter-style panel.
- **Next:** connectors to the project ecosystem (issue tracker, documents, repositories, calendar).

**[Product brief and architecture →](https://github.com/GustavoAPuerta/meeting-copilot)**

## Track record

- **Claro Video modernization** · took over a project 6+ months behind schedule and shipped it to production in 4 months.
- **Loyalty and travel rewards for banks** · Product Owner for BAC Credomatic in six Central American countries, Banco Pichincha (Ecuador) and Banco Ficohsa's Mastercard Rewards.
- **Comprehensive Medical Claims Model (Coomeva EPS)** · co-led a project that saved more than COP 1.3 billion (≈ USD 350K).
- **Report automation (Incauca)** · consolidation cut from 1.5 h to 25 min, saving 96 overtime hours a month.
- **Container-loading optimization (Grydd)** · product side of an ML model that picks the best container combination by cargo type, stacking and cost.
- **Spec-driven development (Nubiral)** · introduced GitHub Spec Kit and built AI agents that draft specs and documentation.

## Toolbox

- **Product** · Scrum, Kanban, backlog and roadmap, user stories and acceptance criteria (Gherkin), spec-driven development, KPIs and OKRs, UAT, Jira, Azure DevOps
- **Data and ML** · Python (pandas, scikit-learn, PyTorch, XGBoost, LightGBM, Optuna), SQL, R, statistics, OpenCV, Power BI, Tableau
- **AI and automation** · Claude, ChatGPT, Gemini, GitHub Copilot, Cursor, NotebookLM, Copilot Studio, Power Automate, agent design
- **Cloud and engineering** · AWS (Lambda, serverless), Azure Functions, SharePoint and Microsoft Graph, microservices and APIs, JavaScript, GitHub Actions

## Education and certifications

- **M.Sc. in Data Science** · Pontificia Universidad Javeriana Cali · thesis defended December 2026
- **B.Sc. in Industrial Engineering** · Universidad Icesi
- **Scrum Product Owner (SPOPC) and Scrum Master (SMPC)** · CertiProf
- **Languages** · Spanish (native), English (B2, EF SET), Portuguese (basic)

<details>
<summary><b>🇨🇴 En español</b></summary>

<br>

**Technical Product Owner · Ciencia de Datos e IA** · Cali, Colombia

Convierto problemas de negocio en productos de datos e IA que llegan a producción. Más de 10 años entre negocio, datos y tecnología, con clientes y equipos en 11 países de América. Magíster en Ciencia de Datos de la Pontificia Universidad Javeriana Cali (tesis sustentada en diciembre de 2026).

- 🩺 **Tesis:** predicción de malignidad en nódulos tiroideos a partir de ecografías e IA, en equipo de tres · código privado, compartido con coautores y directora
- 📄 **Diligenciador de formularios con IA** para Microsoft 365 y Claude · [vitrina](https://github.com/GustavoAPuerta/diligenciador-formularios-ia)
- 🎙️ **Copiloto de reuniones conectado al ecosistema del proyecto**, en desarrollo · [visión y arquitectura](https://github.com/GustavoAPuerta/meeting-copilot/blob/main/README.es.md)

Disponible para roles de Product Owner, Product Manager y datos, en remoto o con reubicación.

</details>
