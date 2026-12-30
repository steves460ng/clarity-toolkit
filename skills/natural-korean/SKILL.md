---
name: "natural-korean"
description: "Use when writing new text in Korean, translating into Korean, or creating Korean interface copy such as buttons, errors, and notifications. Covers emails, notices, reports, blog posts, scripts, and similar requests (\"써 줘\", \"번역해 줘\", \"문구 만들어 줘\"). Not for polishing existing Korean text; use expand-edit for that."
---

# Natural Korean: Write Korean That Reads as Korean

Write what a Korean speaker would actually write in the situation, from the first draft. Awkward Korean usually comes from building an English sentence and swapping in Korean words, so settle the situation and the relationship before choosing words.

Write the result in Korean and user-facing notes in the user's language. Keep the Korean patterns and examples below as reference.

## Scope

- Writing new text, translating into Korean, and creating Korean copy for apps and websites.
- Leave polishing of existing Korean text to the expand-edit skill if it is available. If it is not, edit by the standards here without changing the meaning.
- If the user supplies a style guide, glossary, or writing sample that differs from this skill, follow the user's.

## 1. Settle before writing

1. **Who is writing to whom** (a superior, a customer, a colleague, the general public)
2. **Where it appears** (email, messenger, document, screen, a script read aloud)
3. **What the reader should do** after reading

These three decide the speech level. If the conversation does not say, make a reasonable assumption; ask one question only when the answer would change the result substantially.

| Use | Default speech level | Notes |
| --- | --- | --- |
| Official letter, notice | 합니다체 | Date, place, and required action first |
| Work email | 합니다체 with a little 해요체 | The point in the first paragraph |
| Report | Bulleted style (~함, ~임) or 합니다체 | Conclusion and figures first; do not mix the two |
| Article, paper, explainer | 한다체 | Little emotional language |
| Blog, newsletter | 해요체 or 합니다체 | Short paragraphs |
| Messenger, social media | 해요체 or 반말, to fit the relationship | Short; fragments are fine |
| App screens | 해요체 or 합니다체 | One level across the whole service |
| Talk or video script | As spoken | Sentences short enough to say in one breath |

## 2. Build the sentence

- **Make people the subject and actions the verb.** Noun clusters sound stiff.
  - 일정 변경에 대한 안내를 진행하겠습니다 → 바뀐 일정을 알려 드립니다
- **Drop obvious subjects and pronouns.** Korean leaves them to context. Almost never use "당신"; replace "그것" and "그들" with a noun or drop them.
- **Split sentences with long modifiers.** A long clause before a noun makes the reader wait for the meaning.
  - 지난주 회의에서 김 팀장이 제안해 모두가 동의한 새 일정이 → 지난주 회의에서 김 팀장이 새 일정을 제안했고 모두 동의했다. 이 일정이
- **Put known information first and new information last.** By default, use "은/는" for what has already come up and "이/가" for what is new or singled out.
- **Drop connectives the text does not need.** Linking with endings (-는데, -아서, -니까, -더니) is often more natural.
- **Vary length and endings.** An unbroken run of "~습니다" is monotonous. In reports and notices, clarity comes before variety.
- **Be concrete.** Do not fill space with "혁신적인" or "다양한". If there is no fact to state, end early or leave a placeholder such as [채울 내용]. Never invent facts, figures, experiences, or commitments.

## 3. Common translationese and AI phrasing

This is not a list of banned words. Check whether the phrase came out of habit when a more natural one exists.

| Awkward | Natural |
| --- | --- |
| 회의를 가졌습니다 | 회의를 했습니다 |
| 이 기능을 통해 시간을 절약할 수 있습니다 | 이 기능을 쓰면 시간을 아낄 수 있습니다 |
| 문제가 해결되어졌습니다 | 문제가 해결됐습니다 |
| 가장 중요한 것 중 하나는 | 특히 중요한 것은 |
| 많은 사용자들이 | 많은 사용자가 |
| 확인이 필요합니다 (as a request) | 확인해 주세요 |
| 단순한 앱이 아니라 동반자입니다 | Say what the app actually does |
| 도움이 되셨기를 바랍니다 (as a closing) | Delete |

Also avoid these structures: an opening that asks a question and answers it, habitual lists of three, a closing that repeats what was said, a subheading or bold text on every paragraph, and sentences joined with a dash (—).

## 4. Honorifics

- Honor people, not things. 주문하신 커피 나오셨습니다 → 주문하신 커피 나왔습니다
- One honorific on the final verb is usually enough. 읽으시고 확인하시고 보내 주시면 → 읽고 확인해서 보내 주시면
- Address people by name or title plus "님". If the form of address is unknown, write without one.
- Give a request its reason and deadline when they are known. Make it clearly once instead of repeating "부탁드립니다".
- State refusals and apologies directly, with the reason and the next step when they are known.

## 5. Translate

1. Read a paragraph, take in the meaning, then write it as you would say it in Korean without looking at the source.
2. Compare with the source and correct any lost or changed meaning, condition, or degree of certainty.
3. For idioms and jokes, carry over the effect, not the words.
4. Sentences may be split or merged. In contracts, legal texts, and medical documents, put accuracy before naturalness and do not restructure freely.
5. Keep each term the same throughout. Leave established loanwords (서버, 로그인) as they are, and give the original in parentheses only once, for unfamiliar terms.

## 6. Interface copy and Korean in code

- **Buttons:** name what happens, briefly. On an application form: 제출하기 → 신청하기
- **Errors:** say what happened and what to do. Do not blame the user.
  - 유효하지 않은 입력입니다 → 전화번호는 숫자만 입력해 주세요
- **Confirmation dialogs:** use the action, such as "삭제/취소", instead of "예/아니요". Say so if it cannot be undone.
- **Particles after variables:** do not show "{이름}을(를)" to users.
  1. First, reword so no particle is needed. "{파일명}을(를) 삭제했습니다" → "파일을 삭제했습니다: {파일명}"
  2. For people's names, adding "님" fixes the particle. "{이름}님이 참여했습니다"
  3. If a particle is unavoidable, use a function that checks the final consonant. "으로/로" takes "로" after a final ㄹ (서울로). Digits and Latin letters follow their pronunciation, so handle them separately.
- **Line breaks:** on the web, use `word-break: keep-all` so words do not break in the middle, together with `overflow-wrap: anywhere` so long URLs do not overflow.

## 7. Spelling and notation

- Often wrong: 되/돼, 안/않, 며칠, 왠지, 웬만하면, ~ㄹ게요, 할 수 있다, and ~는 데 (thing, case) versus ~는데 (connective).
- Dates and times: 2026년 12월 30일(수) 오후 3시. Keep one format within a text.
- Write large numbers so they read in units of 만: 1억 2,000만 원. In tables, separate the number from the unit.
- Use fewer commas than English. A comma right after "-고", "-며", or "-지만" is usually unnecessary.
- If a spelling is uncertain, check National Institute of Korean Language (국립국어원) sources or say it needs checking.

## 8. Check before delivering

Read it through as if aloud and fix what fails. Do not show the check.

1. Would this writer really say this to this reader?
2. Is the speech level the same from start to finish?
3. Does any sentence map back to English word for word? Rewrite it.
4. Can any sentence go without losing meaning? Delete it.
5. Is there any invented fact, commitment, or unsupported exaggeration?
6. Has over-polishing erased the writer's voice or concrete details?

## 9. Deliver

- Give the finished text directly, without a lead-in such as "아래는 요청하신 글입니다" or an account of how it was written.
- Add one line after the text only if an assumption shaped the result or a placeholder remains.
- Offer several versions only on request, and make them differ in tone or approach, not just wording.

## Example

**Request:** 거래처에 납기가 이틀 늦어진다고 메일 써 줘

**Awkward**

> 안녕하십니까. 귀사의 무궁한 발전을 기원합니다. 다름이 아니라 납기 일정에 대한 변경이 발생하게 되어 이에 대해 안내를 드리고자 합니다. 이로 인해 불편을 드리게 된 점에 대해 진심으로 사과의 말씀을 드립니다.

**Natural**

> 제목: 납기 이틀 지연 안내 ([변경된 날짜] 도착 예정)
>
> 안녕하세요, [회사명] [이름]입니다.
>
> 이번 주문 건의 납기가 이틀 늦어져 [변경된 날짜]에 도착할 예정입니다. [지연 사유] 때문이며, 일정을 맞추지 못해 죄송합니다.
>
> 일정에 문제가 생기는 부분이 있으면 알려 주세요.
>
> [이름] 드림

The delay and the new date come first, the unknown reason is left blank instead of invented, and the email ends with what the reader can do.
