---
title: Read a session in the Session Log Viewer
description: Open a session's log in the extension's Session tab, in the Session Log Viewer or as a file, and find the command, the question, the model call and the result that matter.
kind: how-to
area: how-to
date: 2026-11-20
---

# Read a session in the Session Log Viewer

This guide reads the log of a [session](../concepts/sessions.md): every line typed, every line that CodeLead wrote, every model call and every result. You read it to find why a command stopped, what a model was asked, or what you answered. Three tools show the same log: the Session tab in VS Code, the Session Log Viewer, and any text editor.

**In short**
- In VS Code, select a session in the **Sessions** view. The **Session** tab shows the commands and the events as cards.
- The Session Log Viewer is a desktop app. It opens a zip from [`/session --export`](../chat-commands/session.md), or a project's sessions folder.
- The log itself is `.codeleadsessions/<session>/session.jsonl`: one JSON event on each line.
- The events that matter most are `command.completed`, `user.input`, `model.request`, `model.response` and `model.error`.

## Before you begin

- The project has a session. Every chat and every [`codelead interactive`](../cli/codelead-interactive.md) session writes one.
- For the Session Log Viewer: the app on your machine, and a zip from [Export a session](export-a-session.md), or access to the project folder.

> [!NOTE]
> **New to this?** A *prompt* is the text that CodeLead sends to a model. A *response* is what the model answers. The log keeps both, each in its own file under `model/`.

## Open the session

Choose one tool.

- **In VS Code**: open the **Sessions** view in the CodeLead side bar, and select a session. The tab `Session <time>` opens. From a chat, select **Session log** in the chat's header. See [The Sessions view](../extension/sessions-view.md).
- **In the Session Log Viewer**: select **Open zip file**, and choose the zip. Or select **Browse folders**, go to the project folder, and select **Open this folder**. The viewer shows the sessions, then the commands, then the timeline of the command that you choose.
- **As a file**: open `.codeleadsessions/<session>/session.jsonl` in a text editor.

Both views show five kinds of card, each with its label. In VS Code, the labels are **CodeLead → You**, **You → CodeLead**, **CodeLead → Model**, **Model → CodeLead** and **System / Other**. The Session Log Viewer says **User** in place of **You**. Filter chips show or hide each kind, and a search keeps the matching cards. Every card has a raw JSON view.

## Find the command that stopped

1. In the list of commands, find the command and its mark. A command that failed has the mark ✖.
2. Select it. The timeline scrolls to it.
3. Read its last card: the result, with the outcome, the headline, the facts and the way on.

In the file, the result is the `result` field of the `command.completed` event. In a terminal, find every result of a session:

```console
grep '"command.completed"' .codeleadsessions/session-2026-11-20T07-38-24-341Z/session.jsonl
```

```output
{"type":"command.completed","timestamp":"2026-11-20T07:38:24.562Z","commandId":"cmd-001","status":"failed","durationMs":200,"summary":"Processed validate command.","result":{"outcome":"failed","headline":"Validation failed: type check exited 2","facts":["Failed command: type check (exit 2)","Scope: repo root","Ran: 1 of 2 commands passed before it"],"next":["/repair","Or fix it by hand, then /validate"],"detail":{"block":"validation"}}}
{"type":"command.completed","timestamp":"2026-11-20T07:38:24.563Z","commandId":"cmd-002","status":"exited","durationMs":1,"summary":"Exited interactive session.","result":{"outcome":"done","facts":[],"next":[]}}
```

In PowerShell, use `Select-String -Path <the file> -Pattern command.completed`.

## Read what you answered

Each answer to a question is a `user.input` event with `"inputKind":"prompt_response"`. It keeps the question, what you typed, the answer that CodeLead recommended, and what Enter gives:

```output
{"type":"user.input","timestamp":"2026-11-20T07:38:17.978Z","commandId":"cmd-001","inputKind":"prompt_response","input":"y","prompt":"Run these commands? [Y/n]","emptyAnswer":"y","recommended":"y"}
```

An empty `input` means that you pressed Enter, so the answer was `emptyAnswer`. See [Prompts and recommended answers](../concepts/prompts-and-recommended-answers.md).

## Read a model call

1. Find the **CodeLead → Model** card of the call. Its event is `model.request`, with the `agent` (the part of CodeLead that called), the `role`, the `provider` and the `model`.
2. Select it. The view loads the prompt from `promptPath`, for example `model/chat-prompt-001.md`.
3. Read the **Model → CodeLead** card that follows. It is `model.response`, with the answer in `responsePath`, and `servedModel`: the model that really answered.
4. When the call failed, the card is `model.error`, with a `kind`, a `class` and the message. The `class` says whose failure it was: `reply` when the model itself wrote something unusable, else `request`, `wait`, `refusal` or `unknown`. See [A part whose model writes no usable answer](../cli/codelead-rebuild-run.md#a-part-whose-model-writes-no-usable-answer). For example, a server that did not answer. Its `unreachable` names the provider and the address that CodeLead could not reach:

   <!-- described, not captured -->
   ```output
   {"type":"model.error","timestamp":"2026-11-20T07:30:45.079Z","commandId":"cmd-003","agent":"chat","promptPath":"model/chat-prompt-001.md","kind":"provider_error","class":"unknown","message":"Could not connect to lmstudio at http://127.0.0.1:9/v1.\nIf this is LM Studio, make sure it is open and the Local Server is running.","unreachable":{"provider":"lmstudio","address":"http://127.0.0.1:9/v1"},"provider":"lmstudio","role":"deep"}
   ```

   A server that answered with no answer text has `answer` in place of `unreachable`. See the next section.

## Read a failed answer

Sometimes the model server answers, but the answer has no answer text. A reasoning model writes its thinking in a separate channel, the reasoning. It can end with all of its text there. The session log keeps what came back, so you can read why.

1. Find the `model.call.retry` event. CodeLead writes it before it asks a second time. `first` holds the first answer. `change` says what CodeLead changed in the request:

   <!-- described, not captured -->
   ```output
   {"type":"model.call.retry","agent":"preflight","promptPath":"model/preflight-prompt-001.md","why":"empty_answer","first":{"shape":"ended-in-reasoning","words":"the model ended its answer inside its reasoning (5,641 tokens) and wrote no answer text","finishReason":"stop","usage":{"promptTokens":9612,"completionTokens":5641,"reasoningTokens":5641},"capSent":26000,"reasoningTokens":5641,"reasoningTokensFrom":"server","contentChars":0,"reasoningChars":22104,"textLimit":4000,"content":"","reasoning":"The user wants to rebuild the POST action …"},"change":"the least deliberation the server offers (reasoning effort low, thinking off)","line":"The preflight call: …"}
   ```

2. Read what follows. A `model.response` means that the second answer had text, and the command went on.
3. When the second answer had no answer text either, the event is `model.error`. Its `answer` holds the second answer, and `retry.first` holds the first. Its `responsePath` names a file beside the prompt, such as `model/preflight-response-001.md`. That file holds the counts and both texts, the reasoning and the answer text.
4. When the second call failed in another way, such as a 400 or a timeout, the event is `model.error` too. Its `answer` then holds the first answer, and `retry.failed` holds the words of the second call's failure. Its `kind` stays `empty_response`, the first answer's.

The `shape` says what happened:

| `shape` | What happened | What CodeLead does |
|---|---|---|
| `ended-in-reasoning` | The model ended by itself (`finishReason` is `stop`) and wrote no answer text. | Asks once more with the least thinking that the server offers. |
| `limit-in-reasoning` | The reply ended on its output limit (`finishReason` is `length`) after some reasoning, and with no answer text. | Asks once more with the least thinking, and with twice the limit when the model's window has room. |
| `nothing` | Nothing came back: no answer text and no reasoning. A reply that ended on its limit with no tokens at all is this shape too. | Does not ask again. Nothing tells what to change. |

CodeLead asks once more at most once per call, and only on an OpenAI-compatible server. It never sends the same request again: the same request gives the same answer. When CodeLead considered a second call and did not make it, `retry.why` in the `model.error` says why.

Some failed calls have no `retry` at all, because CodeLead never asks them once more. These are the calls that write code, the advice after a failure, and a call made during the patch path's own second ask. Their `model.error` still holds the `answer`. The patch, the patch retry and the repair have their own way of asking again: the `model.empty_answer_retry` events show their asks.

## Know the events that matter

| Event | What it tells you |
|---|---|
| `session.started`, `session.ended` | When the session began and ended, and why it ended, such as `user_exit`. |
| `session.parameters` | The providers, the models, the roles and the `CODELEAD_*` switches of the session. |
| `user.input` | A command that you typed (`inputKind: "command"`), or an answer (`"prompt_response"`). |
| `command.started`, `command.completed` | The start and the end of a command. `command.completed` holds the `status` and the `result`. |
| `codelead.output` | A block that CodeLead wrote, word for word. |
| `model.request`, `model.response`, `model.error` | Each model call: who called, on which role, provider and model, and the files of the prompt and the response. |
| `model.call.completed` | The call's time, its thinking tokens and its `usage`: the tokens, and `costUsd` when the cost is known. It also names the role, the provider and the model of the call. `emptyAnswerRetry` says that the call answered when it was asked once more. |
| `model.call.retry` | An answer with no answer text, and the changed request that CodeLead sends once more. See [Read a failed answer](#read-a-failed-answer). |
| `model.call.fallback` | The model server refused the fields that ask for the least thinking, with a 400 error. CodeLead sends the same call again in another way. `refused` and `next` name the two ways (`pair`, `switch`, `effort-none`), and `words` holds the server's words. When every way was refused, the call's `model.error` holds `thinkingFieldsRefused`. |
| `model.prompt_budget` | The size of a patch, retry or repair prompt, its budget, and each part that was cut to fit. |
| `model.reply_cut` | A reply that stopped at its cap. |
| `validation.scope_chosen` | In a run with nobody to ask: the validation scope that CodeLead took because it recommends it, out of how many, and the row of the answer table. An unattended run writes it instead of the `user.input` answer for this question. |
| `validation.result` | Each command of the gate, with its status, its exit code and the start of its output. |

A new app's build adds its own events, such as `increment.started`.

## Check that it worked

- You found the command, its result and its way on.
- For a model call, you read the prompt and the response, and you know which model answered.
- The counts in the view match `summary.json`: the commands by status, and the model calls.

## Details

- **The folder.** `.codeleadsessions/session-<start time>/` holds `session.jsonl`, `summary.json` and `model/`. An `/implement` adds `implement/state.json`, and a new app adds `greenfield/`.
- **The format.** Each line is one JSON object with `type` and `timestamp`. The events of one command share its `commandId`. The schema is `codelead.session-log/1`.
- **Secrets.** The log writes no password of a connection string that you typed as an answer. CodeLead never writes a key into the log. That holds for a failed answer too: every text passes the same cleaning before CodeLead keeps it.
- **A failed answer's cost.** `model.call.completed` is only for a call that answered. A call that failed with no answer text keeps its `usage` in `model.error` (`answer.usage`) or in `model.call.retry` (`first.usage`). A rebuild run's paid calls count it.
- **A failed answer's size.** An event keeps up to 4,000 characters of each text: the first 1,000 and the last 3,000. The response file beside the prompt keeps up to 64,000 of each. A text cut to fit says how many characters were left out. `contentChars` and `reasoningChars` give the whole sizes.
- **Another folder.** `CODELEAD_SESSIONS_DIR` moves the sessions folder.
- **Not committed.** CodeLead adds the sessions folder to `.gitignore`.

## See also

- [Sessions](../concepts/sessions.md)
- [The Sessions view](../extension/sessions-view.md)
- [Export a session](export-a-session.md)
- [`/session`](../chat-commands/session.md) and [`codelead sessions`](../cli/codelead-sessions.md)
- [Session protocol](../reference/session-io-protocol.md)
- [Fix a stop](fix-a-stop.md)
