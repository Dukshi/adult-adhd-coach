# Adult ADHD Coach — Agent Skill

**v1.1 · Experimental · Instruction-only · Privacy-first**

A portable, non-clinical coaching skill that teaches an AI assistant *how to help*, not merely what ADHD is. It turns goals into concrete actions, helps identify obstacles, supports follow-through, and adapts based on feedback. It works in English and Persian. It does not diagnose, treat, monitor, or replace a qualified professional.

## What it does

- A five-stage coaching loop: understand the goal → locate the barrier → choose a manageable action → support implementation → review and adapt.
- Task initiation, prioritization, realistic planning, time management, transitions, low-capacity days and sustainable routines.
- Optional, consent-based wellbeing check-ins; it never infers a diagnosis from language, frustration, silence or task switching.
- Generic evidence and safety references, a private-profile template, and 18 fictional behavioral evaluation cases. Personal information is not included.

## Quick install: ChatGPT

1. [Download the ready-to-install public beta ZIP](https://github.com/Dukshi/adult-adhd-coach/releases/download/v1.1.0-beta.1/adult-adhd-coach-public-v1.1.zip) from the [release page](https://github.com/Dukshi/adult-adhd-coach/releases/tag/v1.1.0-beta.1). Alternatively clone or download the source, then package the skill folder as shown below.
2. In ChatGPT, open **Plugins → Skills → Add → Upload from your computer**, if available in your account.
3. Choose the ZIP containing `adult-adhd-coach/SKILL.md` and `adult-adhd-coach/references/`. Review the instructions before installing.
4. Ask: “Use Adult ADHD Coach. Help me prioritize these tasks and pick the smallest useful first action.”

**Download via Windows CMD (no Git required):**

```bat
curl.exe -fL -o adult-adhd-coach-public-v1.1.zip "https://github.com/Dukshi/adult-adhd-coach/releases/download/v1.1.0-beta.1/adult-adhd-coach-public-v1.1.zip"
certutil -hashfile adult-adhd-coach-public-v1.1.zip SHA256
```

Expected SHA-256: `be007f1d6d567e8009cd2ee865ce43d6c4fe7b10803a3f9dcede57d7ae8f76d5`. Then upload the ZIP using the ChatGPT steps above. No command execution is needed to run the skill itself.

The availability of Skills and automatic activation depends on product, account and workspace. [Official ChatGPT Skills documentation](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).

## Quick install: Codex CLI (Windows CMD)

Prerequisites: Git (for cloning) and a Codex client that supports Agent Skills. Install in your user-level skill directory; run these lines in **CMD**, not in the agent chat. Do not copy over an existing skill of the same name without reviewing it.

```bat
if not exist "%USERPROFILE%\.agents\skills" mkdir "%USERPROFILE%\.agents\skills"
git clone https://github.com/Dukshi/adult-adhd-coach.git "%USERPROFILE%\.agents\skills\adult-adhd-coach"
```

Open a new Codex session and enter this as a prompt (not a shell command):

```text
$adult-adhd-coach Help me choose one priority and a small first step for today.
```

### Windows PowerShell

```powershell
$skills = Join-Path $HOME '.agents\skills'
New-Item -ItemType Directory -Force -Path $skills | Out-Null
git clone https://github.com/Dukshi/adult-adhd-coach.git (Join-Path $skills 'adult-adhd-coach')
```

### macOS / Linux

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/Dukshi/adult-adhd-coach.git "$HOME/.agents/skills/adult-adhd-coach"
```

For a project-only Codex skill, use its `.agents/skills/adult-adhd-coach` folder instead. See OpenAI's [Agent Skills documentation](https://developers.openai.com/plugins/concepts/skills) and [manual skill directory examples](https://developers.openai.com/api/reference/cli). If a copy is already installed, review differences before updating. There is no installer script, dependency manager, API key, server, hook, or permission escalation.

## Other AI agents and ordinary ChatGPT Projects

The skill follows the [Agent Skills open format](https://agentskills.io/home): a folder with `SKILL.md` and supporting reference files. For an Agent Skills-compatible client, copy the folder named `adult-adhd-coach` into that client's supported skill directory (consult that client's docs). Compatibility and native activation are not guaranteed on every product or plan.

If a platform does not support Agent Skills but supports custom project/agent instructions, copy the body of [SKILL.md](SKILL.md) into its instruction field and upload the five Markdown files in [references/](references/) as knowledge. Ask the agent to read them when applying the workflow. For an available existing custom GPT, follow the platform's existing editor and permissions; do not assume new custom GPT creation is available. The [ChatGPT Projects guide](https://help.openai.com/en/articles/10169521) is a supported alternative.

### Package a local copy for upload (PowerShell)

Run in a directory where the repository has been cloned into a folder specifically named `adult-adhd-coach`. Build a clean ZIP containing the six instruction/reference Markdown files and the MIT license, not Git history or other files:

```powershell
$skill = (Resolve-Path .\adult-adhd-coach).Path
$stage = Join-Path ([System.IO.Path]::GetTempPath()) ("coach-package-" + [guid]::NewGuid())
$dest = Join-Path $stage 'adult-adhd-coach'
New-Item -ItemType Directory -Path $dest -Force | Out-Null
Copy-Item -LiteralPath (Join-Path $skill 'SKILL.md') -Destination $dest
Copy-Item -LiteralPath (Join-Path $skill 'LICENSE') -Destination $dest
Copy-Item -LiteralPath (Join-Path $skill 'references') -Destination $dest -Recurse
Compress-Archive -LiteralPath $dest -DestinationPath (Join-Path $stage 'adult-adhd-coach.zip')
Join-Path $stage 'adult-adhd-coach.zip'
```

## Source map

| File | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Skill metadata, behavioral instructions, and coaching operating loop |
| [references/practical-playbook.md](references/practical-playbook.md) | Practical strategies and examples |
| [references/wellbeing-safety.md](references/wellbeing-safety.md) | Consent, distress check-ins, safety and clinical boundaries |
| [references/private-profile.md](references/private-profile.md) | Blank personalization guidance; no personal history |
| [references/evidence.md](references/evidence.md) | Source links, evidence tiers, limitations, and review method |
| [references/evaluation.md](references/evaluation.md) | 18 fictional acceptance scenarios; not a claim that tests passed |

## Evidence and sources

The [evidence map](references/evidence.md) provides direct sources and distinguishes guidelines, clinical studies, expert references and anecdotal experiences. The following are key starting points:

- [NICE NG87](https://www.nice.org.uk/guidance/ng87): current guideline for clinical assessment and management.
- [Australian ADHD clinical guideline (AADPA)](https://adhdguideline.aadpa.com.au/non-pharmacological/): non-pharmacological approaches and evidence limitations.
- [NIMH: ADHD in adults](https://www.nimh.nih.gov/health/publications/adhd-what-you-need-to-know).
- [WHO: Doing What Matters in Times of Stress](https://www.who.int/publications/i/item/9789240003927).
- [Safren et al., JAMA 2010](https://pubmed.ncbi.nlm.nih.gov/20736471/); [Solanto et al., 2010](https://pubmed.ncbi.nlm.nih.gov/20231319/): clinician-led interventions, not evidence that an AI skill treats ADHD.
- [Prevatt & Levrini, ADHD Coaching, APA 2015](https://www.apa.org/pubs/books/4317376): professional coaching book; [updated 2025 edition](https://www.apa.org/pubs/books/adhd-coaching-second-edition) is available.
- [Oxford Textbook of ADHD, 2018](https://academic.oup.com/book/24517): expert clinical background and functional variation across people and contexts.

Only original summaries and links are included. No textbook PDFs, clinical forms, identifiable cases, private conversations, medical records or third-party project code are redistributed.

## Safety, privacy, and validation status

This is an experimental assistant workflow, **not medical advice, psychotherapy, a screening tool, or a clinical emergency service**. The user controls goals and optional check-ins. Clinical topics require current qualified guidance. No automatic health surveillance, diagnostic scores, medication suggestions or secretly contacting others. Use verified local emergency services for imminent danger. Do not upload personal health information to public repositories, issues, or examples.

Structural and package checks were performed. The behavioral scenarios are acceptance criteria; independent end-to-end testing and clinical validation have not been completed. Report a problem using a fictional or redacted example. No clinical efficacy claim is made.

## Living research log

The [daily research agent protocol](research/README.md) defines a maintained public evidence-review process. See the [dated research entries](research/entries/) for source-linked findings, educational resources, and anonymized practical themes. Entries are review-pending references, not model training data or automatic changes to the operational skill. Important clinical or safety-related claims require qualified review before any release.

## فارسی

این اسکیل برای کمک عملی به بزرگسالان در اولویت‌بندی، شروع و ادامهٔ کارها، شناخت مانع و بازبینی نتیجه ساخته شده است. هدف این نیست که هوش مصنوعی نقش درمانگر یا تشخیص‌دهنده را بگیرد. فایل ZIP را در **Plugins → Skills → Add → Upload** وارد کنید، اگر این قابلیت در حسابتان فعال است. برای Codex در ویندوز، دستورات CMD یا PowerShell بالا را اجرا کنید. در چت خود بگویید: «از Adult ADHD Coach استفاده کن؛ کمک کن فقط یک اقدام مشخص برای شروع کار انتخاب کنم.» نسخهٔ عمومی شامل هیچ اطلاعات شخصی نیست. شیوهٔ همکاری و ترجیحات خود را جدا، خصوصی و با رضایت تنظیم کنید.

---

## License

The original skill and its documentation are licensed under the [MIT License](LICENSE), including the original content in the v1.1 public beta ZIP. You may use, modify, distribute, and sell copies, provided you retain the copyright and permission notice. External sources retain their respective rights; this license does not grant rights to third-party books or articles. The pre-existing beta ZIP and its checksum are unchanged; when redistributing that ZIP, include a copy of the [MIT License](LICENSE) alongside it, or build a new package using the instructions above.
