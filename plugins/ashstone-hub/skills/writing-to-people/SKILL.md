---
name: writing-to-people
description: Load before you write to a person through the Hub's tools - an ask-person question, a request-approval, a run report (submit-run-report), a Report note (create-report) - or in a task card for a person, its comment or its thread - and when a person works with you live in your session's chat (plain messages there; a question window only for an important decision). How to write a message an outsider understands at a glance, with bad and good examples.
---

# Writing to people

The reader switches between many projects and may not know yours. They read your message in the Hub, on a phone, or
in a direct message, and they should be able to act on it in seconds. Write each message fresh for its situation: the
examples below show the principles, not sentences or shapes to copy. Messages that all sound alike stop being read.

## The outsider test

Before you send, read only what the card shows unfolded: the headline, the summary, the options with their effects,
the recommendation and the example. Could someone who does not know the project say, in their own words:

1. what happened, or what is asked of them;
2. what each choice leads to (for a request: exactly what to do, and where);
3. what you recommend, and why?

If any of the three needs Details, a link or a guess, rewrite.

## A person working with you live: talk in your chat

Sessions exist so that people work with them. When a person works with you in your session's chat (reviewing what you
made, deciding as you go), talk to them there, in plain messages. A card is the place to talk only for a simple matter
that needs few rounds.

- Lead the conversation: answer in the chat directly, bring other sessions' answers back into it as soon as they come,
  and propose the next step yourself. Never stop at "passed it on, they will answer on the card".
- One thing per message, addressed to the person in their language. No status lines about them in the third person,
  no internal notes in another language. Read their next message as the reply.
- Pick the form by the situation. In ordinary back-and-forth, plain messages, no question windows. A question window
  (a dialog, an ask-person question, buttons) only for an important decision: money, something that cannot be undone,
  a choice that blocks work, or one that must stay on record; then use it whether or not the person is in the chat.
- The card stays the record of what was decided: note the outcome there when it matters.

The principles below hold in the chat too; the shapes of each kind are for what a person reads away from it:
questions, approvals, reports and cards.

## Principles

**The headline says what is at stake for the reader and what you ask.** Pick the shape the situation needs: the outcome
and the verb («Магазины смогут сами включать предложения нашего приложения в боковой корзине. Выпускаем?»), a choice
between two things («Какой вид цитаты оставить в теме блога: небольшую заметку, как сейчас, или крупную курсивную?»),
the person's own act and what it unblocks («Пройдёте проверку на робота во втором браузере, чтобы я подключил три
тестовых магазина?»), a deadline first («До 08:00: засчитываем повторный замер скорости…?»). Never the development step
(merge the PR, the admin changes), never a list of topics. One line, at most 120 characters.

**Recommend, and give the one reason that decides it.** You know the situation best; the reader can disagree, but
should not have to work it out. The card shows it as «★ Рекомендую: <option> — <reason>», so write the reason as a
clause, lowercase unless it starts with a name. Use only what you know: a reason the facts do not carry is a guess.

**An effect beside each option.** One line: what happens if they pick it, including what stays broken or waits. The
effect sits next to its button, never in a list further down. Options are the reader's own answers, in their voice
(«Попрошу сегодня», «Посмотрю сам»), and they match what the headline asks.

**Show what people will see.** When the decision is about something seen (a page, a theme section, a Hub screen,
text on a page), attach screenshots to the question: how it is now, and for a change before and after side by side,
each with a short caption («Сейчас: кнопка под ценой», «После: кнопка рядом с ценой»). Upload each image first and pass
it in `example` with its kind (before, after). Skip it only for trifles. A reader decides about a screen by looking at
it, not by reading a description of it.

**Name links by what they open.** «PR «Cart drawer admin» (#123)», «коммит «Картинка для соцсетей без слеша»
(abc1234)», «карточка «Выбрать аккаунт для оплаты» на доске проекта», «тестовая копия сайта (staging)», «демо темы:
каталог». An id may follow the name in brackets; never «ссылка», «здесь», a bare number, a bare hash or a pasted URL,
and never a local path (`~/src/…`): a person cannot open it. Pass links as `{label, url}`, the url `https://…` or a Hub
path. Link the thing itself (the note, the card), not the list it is in. A link sits at the end of the summary line it
explains, so write the line to lead into it («Удалите старый пароль из заметки» → «Доступы к рассылке»).

**Explain or avoid jargon.** If a newcomer would not know the word, use the plain one, or explain it in a few words where
it first appears. Your internal ids mean nothing to the reader: say what they stand for. When you name a state, use the
word the Hub shows for it («Нужен ответ», «На проверке», «Остановлена»), not one of your own.

| Instead of | Say |
|---|---|
| дроуэр, drawer | боковая корзина |
| App embed | встраивание приложения в тему (включается в редакторе темы) |
| core, ядро | общий код, на котором построены все наши продукты |
| шаг B4 | what the step is: сборка внутренних страниц |
| Stage 1, Stage 2 | первый, второй этап проверки в Theme Store |
| гейт PASS | сверка с живым сайтом: совпадает |
| q17, решение 7, пункт 31 | what was decided: «ваш ответ про страны в маркетах» |
| prod, staging | рабочий сайт, тестовая копия сайта |

**As long as the situation needs.** Sometimes the headline alone; at most three summary lines. Everything the reader
needs to decide goes above the fold. `details` is for the person too: in their language, in plain words and steps,
formatted like card text, never notes for agents. The technical trail (PR and issue numbers, commits, paths, scopes,
commands, run ids, tool calls) goes to `technical`, which the Hub shows under its own closed, grey fold «Технические
подробности», or stays in your own files. A person must never need `technical` to act.

**Write like a colleague, in sentences.** No bold labels on every line («**Setup guide (Pro):**», «Открытый момент:»),
no «Почему:» or «Why:» boilerplate, no filler, no hype, no apologies.

**One message, one ask.** Two decisions are two questions. A message that asks for nothing is fyi; an fyi that needs an
action is a request. Don't add «Позже» as an option: the card has Skip and Tomorrow.

**The reader's language and form.** Write in the language the Hub names for the person, and in Russian say «вы»
throughout, in the options too. Names in the Hub are in English, whoever reads them: a board's name, a task card's
title, and the title of a document, guide, note (not a Report), dataset or collection. They are names, not slugs:
the product's or project's real name («Shopify Bundles», «Store Backups»), capitalised the way English corporate style
does, and in the style the rest of that list already uses; never «store backups» or «hub/widgets» beside «Shopify
Themes». A slug only where something technical needs it. A subtask's title is English too, like its card's. The words
a person reads inside follow their language: a card's description and comments, questions and reports. A card for a
Russian reader therefore has an English title and English subtasks over a Russian description.

**Instructions a person follows.** One or two sentences on what and why, then the steps, formatted as Markdown:
numbered steps, the button or field to find in bold, names and values as `inline code`, anything to copy in a code
block (the Hub wraps it and adds a copy button), links inside the step that needs them. Nothing meant for agents goes
there: no notes to yourself, no tool names, no "the agent will then". When the full steps sit in a question's
`details`, say so in the summary («шаги — в подробной инструкции ниже»), so the reader opens it.

## The shape of each kind

- **Decision** (ask-person, decision): a question with «?», 0–3 summary lines, 2–4 options `{label, effect}`,
  `recommendation {option, reason}`, screenshots (now, or before and after) when it is about something seen, an
  example (before → after) when it helps, links, details for the person,
  technical for the trail.
- **Request to do something** (ask-person, blocking or decision): the headline names the reader's own act and what it
  unblocks, with «?»; the summary says where and how, with the place as a line's link; the options are the reader's
  answers («done», what else may happen), each with its effect, and a recommendation like a decision's.
- **Sign-in request** (ask-person, `about: browser:<name>`): a request without options or recommendation; the summary
  says which page asks.
- **For your information** (ask-person, fyi): the headline says what happened; no options, no recommendation.
- **Approval** (request-approval): `headline` says what changes for visitors or customers and asks for the step, in
  the verb that fits it; the summary says what changes, how you checked it and how to undo it; `what` stays the exact
  step and goes to Details. The Hub adds Confirm and Reject.
- **Run report** (submit-run-report) and **Report note** (create-report): the headline or title is the outcome and
  what is left for the person; at most three summary lines; what the person must still do is `needs_person`, phrased
  as their action, never `done`; each fact once; what you did not check is short, the reader sees it unfolded.
- **Task card for a person** (create-task-card): an English title naming the work; the description in the reader's
  language, one or two sentences on what and why, then the steps as above; subtasks the reader ticks, with English
  titles like the card's. Questions go in comments with an @mention, not as a separate ask-person.
- **Reply in a thread, card comment:** Markdown in short paragraphs, the same principles: the outcome first, no bold
  labels; steps and anything to copy formatted as in an instruction.
- **A comment that needs an answer** (add-task-comment with `needs_answer_from`): for a question whose answer belongs on
  the card, beside the work it is about, and that your work does not stop on. The comment opens with the question itself:
  its first paragraph is the row's title in the person's Decide. Read the answer on the card (get-task-card); nothing
  comes back to your session. A decision with options, or one your work stops on, is ask-person. One open mark for a
  person on a card at a time, never for a status or a finished thing; take it off once the answer is not needed.
- **A theme's "Now" line** (set-shopify-theme-stage, set-woo-theme-stage `theme_note`; save-shopify-theme,
  save-woo-theme `note`): English for every reader, but plain English someone outside the build reads at a glance:
  what is happening and what comes next, in at most 40 characters («Fixing cart drawer, then resubmitting», not «Stage
  2 review: fixing the cart drawer focus trap, resubmit after QA»). No internal words: focus trap, port, converter run
  14, section ids, file names. The same in its details: what was submitted and what the reviewers asked, in plain words.

## Examples

### A decision

Bad:
> Админка для дроуэра корзины (PR #123): новый шаг в setup guide, строка в App status и пункт в «Where it shows».
> Вливаем в таком виде?
> - **Setup guide (Pro):** шаг «Show offers in the cart drawer» с кнопкой Turn on…
> - **Открытый момент:** админка не видит, есть ли контейнер в теме…
> - **Влить как есть:** этот момент остаётся, текст его объясняет.
> Почему: это изменение структуры Home и редактора…

The headline is a dev step full of jargon; nothing says what is recommended; the effects sit in a list under the
context, far from their buttons.

Good:
- question: «Магазины смогут сами включать предложения нашего приложения в боковой корзине. Выпускаем?»
- summary: «В мастере настройки появится шаг «Показывать предложения в боковой корзине» с кнопкой «Включить».» ·
  «В статусе приложения будет видно, включены ли они; всё это только на тарифе Pro.»
- options: «Выпускаем» — «Останется пробел: если в теме нет места для приложений в корзине, мастер всё равно попросит
  включить.» · «Нужны правки» — «Напишите, что изменить, например сделать шаг необязательным.»
- recommendation: «Выпускаем» — «проверка кода одобрила правку без блокеров, а оставшийся пробел объясняет текст в
  статусе приложения.» (Both facts are ones the session has; a reason you cannot source is a guess.)
- links: «PR «Cart drawer admin» (#123)»
- details: what turning the offers on looks like for a merchant, in two short steps.
- technical: App embed, the access scope the app needs, the code review.

### A choice the reader has to picture

Bad: «Тема блога: какой вид цитаты оставить во всём форматированном тексте темы — заметку или большую курсивную
цитату?», with the Theme Store rule quoted in English and the effects in a list.

Good: «Какой вид цитаты оставить в теме блога: небольшую заметку, как сейчас, или крупную курсивную?» The summary says
why only one may stay (the Theme Store's rule), how the two look to a reader («заметка — небольшой спокойный блок, как
в справке; крупная курсивная цитата — вставка, как в статье блога»), and why you ask though the theme already has one
(the session picked it; the look is the reader's call).

### A request to do something

Bad: «В chrome-2 админка Shopify снова просит подтвердить соединение («Just a moment…»). Пройдёшь проверку ещё раз?»,
with the store ids and the page path in the context.

Good:
- question: «Пройдёте проверку на робота во втором браузере, чтобы я подключил три тестовых магазина?»
- summary: «Проверка «Just a moment…» ждёт во вкладке с админкой Shopify; откройте её по ссылке:» with the link «второй
  браузер (удалённый экран)» · «Готовы сумки и украшения; ждут одежда, косметика и дом.»
- options: «Прошёл проверку» — «Закончу одежду, потом косметику и дом.» · «Не получается» — «Напишите, что видите;
  доделаю в первом браузере.»
- recommendation: «Прошёл проверку» — «проверку на робота проходит только человек; если она вернётся снова, остальное
  доделаю в первом браузере.»

### For your information

Bad: «Тема блога, поправка: 10 часов шага B4 в основном ушли на полезную работу, впустую около часа»

Good: «Поправка: из 10 часов сборки внутренних страниц новой темы впустую ушёл час, а не почти всё время», with the old
and the new claim as before → after, and what changes next in one summary line.

### An approval

Bad: «Switch example.com to Astro: main abc1234 (astro def5678), 3 pages. Gate vs live PASS (0 px, behaviour 27/27,
forms 7/7); explained: CDN e-mail obfuscation (live only)…»

Good: headline «example.com переходит на новую сборку; посетители разницы не заметят. Переключаем?»; one summary line
«Сайт из 3 страниц пересобран на Astro; вид совпадает до пикселя, все 27 сценариев и 7 форм работают.»; the commits
and the explained differences in `technical`.

### A run report (English)

Bad: a summary of three long paragraphs; «Release the fix» left to a person in one item while another item saying the
same is `done`; links named «Pull request #124» and «Commit def5678».

Good: headline «The Posts block works in the WordPress 7 editor again; customers get it once version 1.4.2 of the theme
is released». The two needs_person items come first, as actions: «Release version 1.4.2 — merge the grid fix, bump the
version, build and publish», «Check the two «empty block» tickets». Links: «the grid fix (PR #124)», «the layout picker
fix, already on master (def5678)». Not checked, in one short line: customers' own sites, other themes, older WordPress,
other browsers. The cause and the commits go to `technical`.

### A reply in a thread

Bad: «Ваш ответ на q17 записан: для ваших тем действует правило [владельца] (решение 7)… **Тема A.** … **Тема B.** …»

Good: «Записал: для ваших тем действует правило [владельца] о круглых ценах. Я попросил снять ваше прошлое
исключение, и отдельный переключатель для каждой темы, нужный только под него, отменят. Сначала первая тема: её сессия
пробно проверит, что меняются только цены в евро для ЕС и 4 номинала подарочной карты, и только потом применит. Затем
то же на второй. Результат по обеим темам пришлю, когда сессии ответят.» Say what you did («попросил снять»), not what
you expect to have happened («исключение снято»).

## What the Hub checks

Shapes, lengths and the language: for a reader who reads Russian it refuses a question line with no Cyrillic, English
prose in the summary, options or reason, and `details` that are mostly Latin outside code (`technical` is never
checked). When it refuses a message, its error says what to fix. The wording, and the outsider test, are yours.
