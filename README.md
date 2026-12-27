<div align="center">

<a href="https://jumplander.org">
  <img src="https://www.jumplander.org/assets/images/logo/logo-jumplander-v2.png" alt="JumpLander" width="260">
</a>

# JumpLander

### Building AI Agents & Infrastructure

**Independent AI engineering · Specialized agents · Local tools · Applied research**

[![Official website](https://img.shields.io/badge/Website-JumpLander.org-8BC34A?style=flat-square&labelColor=121416)](https://jumplander.org)
[![GitHub](https://img.shields.io/badge/GitHub-Ecosystem-181B1E?style=flat-square&logo=github&logoColor=white)](https://github.com/jumplander-readme)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Models%20%26%20Data-8BC34A?style=flat-square&labelColor=121416)](https://huggingface.co/jumplander)

[Website](https://jumplander.org) · [JX](https://jumplander.org/jx/) · [JumpPedia](https://jumplander.org/fa/pedia) · [Academy](https://jumplander.org/fa/academy) · [Documentation](https://jumplander.org/fa/docs) · [فارسی](#فارسی)

</div>

---

## About JumpLander

**JumpLander** is an independent AI engineering project building an ecosystem of specialized AI agents, developer tools, model research infrastructure and accessible technical knowledge.

Our first agent, **JX**, focuses on software engineering. Rather than starting with a general-purpose assistant that tries to do everything, we are building toward an agent capable of understanding a real project, planning changes, working with controlled tools and verifying its results.

Our broader vision extends beyond coding. The same engineering principles — dependable tool use, persistent context, controlled permissions, measurable costs and meaningful evaluation — can support other specialized agents in the future.

We value working software, reproducible experiments, useful documentation and honest communication about what has actually been implemented.

> This repository introduces the JumpLander ecosystem. Individual applications, models, datasets and research artifacts have their own repositories, version histories, requirements and licenses.

## Ecosystem

| Project | Focus | Development status |
| :--- | :--- | :--- |
| **[JX](https://jumplander.org/jx/)** | AI software engineering agent: repository understanding, change planning, code review and verification. | Active development; an independent local Python execution engine is planned. |
| **[JumpPedia Tools](https://jumplander.org/fa/pedia)** | A local prompt and skill engineering workspace with 17 specialized tools, a prompt library, optional history and personal AvalAI API keys. | Local release candidate 1.0.0-rc.2; public source publication follows license selection. |
| **Model Studio** | A model research and evaluation workspace for developers, researchers and students. | Development and target-environment testing. See the [roadmap](https://jumplander.org/fa/roadmap). |
| **[JumpPedia](https://jumplander.org/fa/pedia)** | Technical knowledge, community content, prompt and skill libraries. | Active development. |
| **[Academy](https://jumplander.org/fa/academy)** | Practical AI engineering education, tutorials and learning resources. | Active development. |
| **[Models & datasets](https://huggingface.co/jumplander)** | Programming, agent workflows, model research and structured data. | Individual artifacts have separate documentation and evaluation status. |

A demo is a demonstration; a release candidate is a testing milestone. Neither is automatically a production-ready agent.

## JX — Software Engineering Agent

JX is the first specialized agent in the JumpLander ecosystem. Its focus is practical software-engineering work, not an unrestricted general assistant.

The local-development direction includes:

- A unified chat and work experience with project-aware context.
- Repository inspection, reviewable patches and controlled file access.
- A local execution engine for commands, linting and tests, with explicit permissions and isolation.
- Browser-based testing in a separate environment, with visible results.
- Persistent conversations and project memory that survive restarts.
- Token and cost management, measured per project and task.
- Scheduled local jobs with bounded budgets, visible outcomes and cancellation.
- A provider-adapter architecture: AvalAI for users in Iran, international providers and compatible local model endpoints, enabled only after compatibility testing.

These are design and development goals for JX Local. The existing public web showcase should not be confused with a completed native Windows execution engine.

Learn more: **[JX project introduction](https://jumplander.org/jx/)**.

## JumpPedia Tools — Prompt & Skill Engineering

JumpPedia Tools is an independent local workspace derived from the JumpPedia tool collection.

Its current release candidate includes:

- 17 specialized text-oriented tools, including prompt building and review, system instructions, agent and skill design, workflow and context design.
- Persian and English interface and offline documentation.
- A local prompt library, project organization, optional history and provider-reported token usage.
- User-provided AvalAI API keys and a configurable model identifier.
- Local structural validation and ZIP export for a limited text-only Agent Skills format.

Seven advanced tools are marked experimental; textual designs are not equivalent to executed code, a running agent, or a verified retrieval system.

The application runs locally, but model inference through AvalAI requires an internet connection and the user's own provider account. A local interface does not mean that every inference is offline.

The project owner reported a successful Windows/AvalAI connection test for rc.1. The rc.2 automated verification includes 32 test groups, 85 tool contract scenarios and browser workflows using controlled mock provider responses. Public distribution under an open-source code license is subject to the owner's license choice.

Learn more: **[JumpPedia](https://jumplander.org/fa/pedia)**.

## Model Studio

Model Studio is a research-oriented workspace for exploring model and dataset workflows. The goal is to support practical experiments, model selection, training or fine-tuning workflows, evaluation, and documentation across different computing environments.

Development emphasizes:

- Clear hardware and runtime requirements.
- Explicit distinction between an illustrative UI and an executed experiment.
- Local or user-authorized model and dataset access.
- Transparent metrics and reproducible evaluation.
- Educational documentation in Persian and English.

Model Studio is still being developed and tested; GPU and provider compatibility depend on the target environment.

## Mission and Vision

### Mission

Make practical AI engineering more accessible through useful agents, independent developer tools, technical documentation and educational resources.

### Vision

Build a sustainable ecosystem of specialized agents and reusable engineering infrastructure. The first step is software engineering; later agents should address distinct real-world problems with their own tools, permissions and evaluation methods.

We aim to support Persian-speaking developers and researchers while making our technical work accessible to an international community.

## Development principles

### Local-first & BYOK

Our product direction prioritizes independently running tools where feasible, rather than unnecessary hosted inference and compute.

For API-based workflows, users should provide their own API keys. Model-provider costs are separate from JumpLander; the software should make model selection, usage, limits and failure states understandable.

The public website presents projects, documentation and demonstrations. Independent runtime downloads are linked when their real repositories and releases are verified.

### Open technical work

We intend to publish selected standalone applications, research artifacts and datasets under clearly defined licenses after review and testing. Public source visibility is not itself an open-source license.

Each product has its own release process. Existing licenses and third-party asset notices must be respected.

### Responsible tool use

- Work within user-authorized projects and access boundaries.
- Keep secrets out of source repositories, logs, prompts and public test fixtures.
- Make file changes and potentially consequential commands reviewable.
- Report actual test results, including errors and skipped checks.
- Distinguish provider-reported usage from estimates.
- Treat generated output as a proposal until validated.

### Knowledge and sustainable value

JumpPedia and Academy provide knowledge and learning resources. Premium prompts, reusable skills and specialist organizational-agent development can be offered independently from the local application runtime. Those activities are separate from hosting a shared AI inference service.

## Applied research

| Research area | Questions we investigate |
| :--- | :--- |
| Agent architecture | How can task planning, tools, permissions and state be integrated without unnecessary complexity? |
| Repository intelligence | How can relevant files and code context be retrieved without sending the entire project? |
| Memory and context engineering | How can conversation history and project knowledge remain useful, scoped and efficient? |
| Token efficiency | How can we reduce wasted model calls while preserving task correctness? |
| RAG and datasets | How can retrieval quality, data provenance and evaluation be measured? |
| Model experiments | How can smaller and accessible models be evaluated for practical workflows? |
| Agent Skills | How can reusable instructions and tool contracts be designed and validated responsibly? |

Our research is guided by reproducible experiments and documented outcomes, not unsupported performance claims.

## Roadmap

### Near-term

- Retest and prepare JumpPedia Tools for independent public distribution.
- Implement JX Local's unified agent runtime, provider adapters and controlled execution tools.
- Complete persistent local history, tool permissions, token accounting and scheduled-task behavior.
- Continue Model Studio target-environment testing and documentation.

### Next-stage milestones

- Evaluate JX on real software repositories with measurable correctness and cost.
- Publish complete installation guides, tests and transparent release notes.
- Expand model and provider compatibility through verified adapters.
- Improve prompt and skill libraries, datasets and educational resources.

### Long-term

- Reuse the reliable agent infrastructure for specialized domains beyond software engineering.
- Expand research in agent systems, context optimization, evaluation and model workflows.
- Develop practical solutions for organizations where the use case and deployment requirements justify them.

The roadmap describes planned work, not guaranteed deadlines or released functionality.

## Getting started

Visit **[jumplander.org](https://jumplander.org)** to explore project introductions, demonstrations and official documentation.

| Resource | Link |
| :--- | :--- |
| Official website | [jumplander.org](https://jumplander.org) |
| JX agent | [jumplander.org/jx/](https://jumplander.org/jx/) |
| JumpPedia | [jumplander.org/fa/pedia](https://jumplander.org/fa/pedia) |
| Academy | [jumplander.org/fa/academy](https://jumplander.org/fa/academy) |
| Documentation | [jumplander.org/fa/docs](https://jumplander.org/fa/docs) |
| Articles | [jumplander.org/fa/blogs](https://jumplander.org/fa/blogs) |
| Roadmap | [jumplander.org/fa/roadmap](https://jumplander.org/fa/roadmap) |
| GitHub projects | [github.com/jumplander-readme](https://github.com/jumplander-readme) |
| Models and datasets | [huggingface.co/jumplander](https://huggingface.co/jumplander) |
| Contact | [jumplander.org/fa/contact](https://jumplander.org/fa/contact) |

Download and installation details belong in each official product repository after its release. Do not use unofficial bundles or commit your API credentials.

## Community and contributing

JumpLander welcomes developers, researchers, students and AI enthusiasts interested in responsible, practical AI engineering.

Useful contributions include:

- Reproducible bug reports, with version information and non-sensitive steps.
- Documentation, accessibility and Persian/English localization improvements.
- Evaluations of model behavior and agent workflows using clear criteria.
- Dataset quality and provenance reviews, prompt or skill improvements.
- Suggestions for specialized tools with a concrete user need.

Explore [GitHub](https://github.com/jumplander-readme), [JumpPedia](https://jumplander.org/fa/pedia) and [Hugging Face](https://huggingface.co/jumplander). Do not publish private API keys, personal files or workspace databases with a report.

## Maintainer

**Akinakes** — Founder & Lead Developer of JumpLander

[Official website](https://jumplander.org) · [Developer GitHub](https://github.com/osodyssey)

## License

The applicable license for this repository is defined in its LICENSE file. Individual tools, models, datasets, documentation, fonts and other assets may have separate terms.

This README does not grant a public license, and a project's public release or open-source status should always be determined from its actual repository license. JumpLander branding and visual assets are separate from a software code license.

---

## فارسی

<div dir="rtl">

### جامپ‌لندر چیست؟

**جامپ‌لندر** پروژه مستقلی برای ساخت ایجنت‌های هوش مصنوعی و زیرساخت مهندسی آن‌هاست. هدف ما توسعه ابزارهای قابل استفاده برای مسائل واقعی، به‌ویژه در حوزه توسعه نرم‌افزار، پژوهش مدل و آموزش مهندسی هوش مصنوعی است.

**JX** اولین ایجنت تخصصی ما برای توسعه نرم‌افزار محسوب می‌شود. در ادامه، یک هسته قابل توسعه با حافظه پروژه، ابزارهای کنترل‌شده، مدیریت مصرف و معیارهای پذیرش می‌تواند زمینه‌ای برای ساخت ایجنت‌های تخصصی دیگر فراهم کند.

### اکوسیستم

- **[JX](https://jumplander.org/jx/):** ایجنت توسعه نرم‌افزار؛ نسخه مستقل محلی در مسیر توسعه است.
- **[JumpPedia Tools](https://jumplander.org/fa/pedia):** کاندید انتشار محلی با ۱۷ ابزار مهندسی پرامپت و مهارت، کتابخانه شخصی، تاریخچه اختیاری و اتصال AvalAI با API کاربر.
- **Model Studio:** محیط پژوهش و آزمایش مدل‌ها، ارزیابی و منابع آموزشی؛ در مرحله تکمیل و تست زیرساخت.
- **[جامپ‌پدیا](https://jumplander.org/fa/pedia):** دانشنامه، پرامپت، مهارت و منابع تخصصی.
- **[آکادمی](https://jumplander.org/fa/academy):** آموزش کاربردی مهندسی هوش مصنوعی و توسعه ایجنت.
- **[مدل‌ها و دیتاست‌ها](https://huggingface.co/jumplander):** منابع پژوهش، داده‌های برنامه‌نویسی و ارزیابی مدل.

### سیاست فنی و عرضه

تمرکز ما اجرای مستقل نرم‌افزار، استفاده از کلید API شخصی، شفافیت در مصرف و انتشار پروژه‌ها با مجوز روشن پس از آزمون است. صفحه‌های وب برای معرفی، دمو و مستندات هستند. مدل‌های آنلاین همچنان به اتصال اینترنت و اعتبار ارائه‌دهنده نیاز دارند.

محتوای تخصصی، مهارت‌ها و پرامپت‌ها و خدمات توسعه ایجنت سازمانی، مسیرهایی جدا از اجرای نرم‌افزار مستقل هستند. قابلیت‌های برنامه‌ریزی‌شده به‌عنوان قابلیت بالفعل معرفی نمی‌شوند.

### ارتباط

- [وب‌سایت رسمی جامپ‌لندر](https://jumplander.org)
- [مستندات](https://jumplander.org/fa/docs)
- [مقالات](https://jumplander.org/fa/blogs)
- [مسیر توسعه](https://jumplander.org/fa/roadmap)
- [GitHub](https://github.com/jumplander-readme)
- [Hugging Face](https://huggingface.co/jumplander)

**Akinakes** — بنیان‌گذار و توسعه‌دهنده اصلی جامپ‌لندر

</div>

---

<div align="center">

**JumpLander — Building AI Agents & Infrastructure.**

<a href="https://jumplander.org">Explore JumpLander</a>

</div>
