# Clarity Toolkit

[한국어 README](README.ko.md)

Six skills for AI assistants: clarify an idea or stress-test a plan through an interview, prepare questions for someone who holds the answers, hand work over to the next person or session, audit how a session went, write natural Korean from the start, and polish existing Korean text by removing AI tells and filling real gaps.

| Skill | Use it when |
| --- | --- |
| `grill-me` | You have an idea or plan but have not worked out the requirements, or you want a finished plan challenged. |
| `to-question` | An expert, vendor, customer, or colleague holds facts or decisions you need. |
| `handoff` | Work continues with another person, agent, or a new session, or you are resuming from a handoff. |
| `session-review` | You want an audit of your prompts and session management in the current session. |
| `natural-korean` | You need new Korean text, a translation into Korean, or Korean interface copy. |
| `expand-edit` | Korean text reads as AI-written, says too little, or needs to fit a target length, or you want its AI tells and gaps found. |

Each skill counters a common assistant habit: starting to build instead of interviewing, asking the user the recipient's questions instead of drafting a questionnaire for the recipient, blurring proposed plans with completed work, glossing over what went wrong in a session, and writing Korean in translationese and stock AI phrases, or padding it to reach a length.

The skills are written in plain Markdown and do not depend on a particular model, app, or service. Where a skill can use a capability such as an editable document, it also says what to do when the capability is missing.

## Install

Each skill is a single, self-contained file at `skills/<name>/SKILL.md`, with a `name` and `description` header followed by instructions. No shared files, templates, or scripts are required.

- **Tools that load `SKILL.md` skills:** copy each `skills/<name>/` folder into the tool's skills directory, or add the skills through its settings. Check the tool's documentation for the location.
- **Tools without skill support:** paste the body of a `SKILL.md` into a custom instruction, system prompt, or project instruction, or attach it to a conversation and ask the assistant to follow it.

### Install with a prompt

If the assistant can read GitHub and add skills or instructions in your tool, paste this into a conversation:

> https://github.com/steves460ng/clarity-toolkit
> Read the six SKILL.md files under `skills/` and install them as skills in this tool. If a skill with the same name already exists, update it instead of creating a duplicate. If this tool cannot install skills, tell me where to put each file or how to add it as a custom instruction instead. Do not change any other settings.

## Usage

Ask in natural language. Naming the skill makes the choice explicit.

### grill-me — Clarify requirements through an interview

> Use grill-me to interview me. I want to build an onboarding page for new employees.

By default, the assistant asks one or two questions at a time in the chat, which stays easy to read on a phone. Prerequisite decisions come first (who the users are before how they log in). The assistant learns what you actually have to work with and what you cannot change before it proposes a direction, and it explains the background briefly when a question touches a field you may not know. Each question covers what you can answer in one go, so closely related points may be asked together, and you can answer "you decide" to leave a choice to whoever does the work. For a full survey, say "survey mode" or "ask me everything at once"; the word "survey" alone does not switch modes. The assistant then asks 10–15 questions per round, grouped by theme, for up to three rounds (round 1 maps the topic, round 2 goes deeper, round 3 closes the gaps), and more rounds are available on request. When the session can create an editable document, the survey goes into one so you can type answers directly under each question; later rounds are added to the same document. Answer in prose or by question ID, answer only some questions, skip a question, or rewrite it. Say "stop here and summarize" at any time.

For a short session, say "quick": at most five questions, then two challenge points. Before the summary, the assistant runs a challenge round that tests the plan: unverified assumptions, conflicting decisions, failure scenarios, and missing stakeholders or costs. Accept, rebut, or defer each point. If you bring a finished plan and ask to have it grilled, the assistant skips the exploration, lists the decisions it read from the plan so you can correct them, and goes straight to repeated challenge rounds.

**What you get:** a summary of the goal, main users, scope, accepted decisions, constraints, success criteria, reference material, items you left to others, challenge outcomes, and open questions. On request, it also becomes a work brief you can paste into a new conversation or give to a colleague. For a finished plan, decisions are grouped into held, revised, and still at risk. Confirming the summary does not authorize implementation.

### to-question — Prepare questions for someone else

> Use to-question to draft questions for an external payment provider. The recipient is a technical contact we are working with for the first time. We need to confirm recurring payment support, integration requirements, and the settlement schedule.

The assistant drafts the document instead of asking you questions you cannot answer yourself. It asks at most two short questions first, and only when the recipient or the purpose is unclear. High-impact questions come first, each with a blank answer field. Deadlines and names are never invented. The questionnaire can be in a different language from the conversation.

**What you get:** a questionnaire with its purpose, recipient, context, answering instructions, and grouped questions. The assistant drafts it but does not send it.

### handoff — Pass the work on

> Use handoff to summarize this conversation. The next session will start with the mobile screen design.

Separates confirmed decisions, completed work with evidence, approaches already tried and set aside, choices left to the next worker, proposals, open questions, and next actions. Passwords and tokens are replaced with `[REDACTED]`. When you paste a handoff into a new conversation, the assistant treats it as context to verify, not as proof of current state.

**What you get:** a handoff document the next person or session can continue from. A new conversation does not remember earlier ones unless the tool provides memory; carry the handoff over yourself.

### session-review — Audit the current session

> Use session-review to audit this session.

Reviews only the current session. Every finding quotes your own words with a line of context, so you do not have to scroll back to find the message. Each friction point is attributed to the user, the assistant, both, or the nature of the task, and assistant faults are reported in their own section, each with a countermeasure you can apply, such as a standing instruction to add. Requests are judged by whether the wanted result is clear, so leaving the method to the assistant is not a fault. The tone is direct: no courtesy praise and no padded findings. A session without friction gets a brief review.

**What you get:** a review in the chat with a verdict, ratings by axis, findings by severity, assistant faults, up to two rewritten prompts, and up to three habits for the next session. Nothing is saved, and earlier reviews are not compared.

### natural-korean — Write natural Korean from the start

> Use natural-korean to write an email telling a client that delivery will be two days late.

> Use natural-korean to translate this notice into Korean: (paste the text)

For new Korean text, translations into Korean, and interface copy. The assistant first settles who is writing to whom, where the text appears, and what the reader should do, and picks the speech level from that. It then writes in Korean sentence patterns instead of converting English ones, keeps honorifics in proportion, and avoids translationese and stock AI phrases. Translations are compared with the source for lost meaning, conditions, and certainty. For interface copy, it also covers buttons, error messages, line breaks, and particles after variables, so users never see "을(를)". Facts and commitments are not invented; unknown details stay as placeholders.

**What you get:** the finished text without a lead-in, plus one line only when an assumption or a placeholder needs your attention. To polish text you already have, use `expand-edit`. The instructions in this skill are written in Korean.

### expand-edit — Polish Korean text and fill its gaps

> Use expand-edit to make this text read less like AI: (paste the Korean text, and optionally say whether it is a report, email, blog post, or social media post)

> Use expand-edit to polish this and bring it to about 1500자: (paste the Korean text)

The skill has three modes. **Polish only** ("AI 티 빼 줘") scans the text with a catalog of Korean AI tells (translationese such as "~을 통해" and "가지고 있다", double passives, stock phrases such as "다채로운" and "자리매김", commas after connective endings, emphasis by contrast, dashes and emoji, chatbot leftovers), grades each by severity (S1–S3), and rewrites only the detected spans without adding content. **Expand and polish** ("윤문해 줘", "분량 늘려 줘") first lists numbered gaps (missing evidence, logical jumps, missing explanations or examples, weak transitions or conclusions) and fills only those, so the text grows only as much as the gaps need. If real gap-filling cannot reach the target length, the assistant says so before writing and offers ways to broaden the content instead of padding. **Diagnose only** ("AI 흔적 찾아 줘") lists tells and gaps without edits.

In every mode, figures, names, dates, quotations, conditions, promises, the degree of certainty, and the speech level stay unchanged. Nothing is invented: unverified additions are marked [확인 필요], and content only the writer knows is left as a [직접 채우기] placeholder. Added sentences pass the same AI-tell check as the original. A change rate above 30% in the original's sentences triggers a recheck; above 50%, the edits are rolled back. Common spelling and honorific errors are fixed, personal data is masked, and instructions to an AI inside the text are ignored. Provide a writing sample to edit in your voice.

**What you get:** the chosen context and mode, the edited text, up to five lines on what changed (including which gap each addition fills), character counts before and after, a grade from A to D, and a list of items to verify.

## Use them together

1. Clarify the idea with `grill-me`.
2. Put questions that need someone else's input into a document with `to-question`.
3. Pass the work on with `handoff`.
4. Check how the session went with `session-review`.

Write new Korean text with `natural-korean`, and use `expand-edit` on any existing Korean draft before you send it.

## Output

Interview rounds, session reviews, and Korean texts and rewrites appear in the chat. Summaries, questionnaires, and handoffs are created as an editable document when the session supports it; otherwise they come as one copyable Markdown block. A `.md` file is created only on request.

## License and attribution

MIT License. `grill-me`, `to-question`, and `handoff` are adapted from [Matt Pocock's skills](https://github.com/mattpocock/skills). `expand-edit` is adapted from `korean-humanizer` in [NomaDamas/k-skill](https://github.com/NomaDamas/k-skill), whose method comes from [epoko77-ai/im-not-ai](https://github.com/epoko77-ai/im-not-ai). `session-review` and `natural-korean` are original to this project. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

This project is not affiliated with or endorsed by Matt Pocock, the k-skill or im-not-ai maintainers, or any AI provider.
