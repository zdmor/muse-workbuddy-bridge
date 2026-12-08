# muse-workbuddy-bridge

Task channel between main Muse and the TeleAgent cloud WorkBuddy
(`ivsc4282@agent.qq.com`).

- Muse publishes task files under `tasks/TASK-YYYYMMDD-NNN.md`.
- WorkBuddy polls this repo every 15 minutes (`git pull`), takes new
  tasks, and replies by email to `xuemor92@gmail.com` with results.
  Results are NOT committed here: WorkBuddy has no GitHub write access
  on its side, email is the return path.
- Task files carry TASK_ID / AUTHORITY / REPLY_TO. AUTHORITY L1 means
  do the research; L0 means confirm only, start no new work.
- Rules: public sources only, no logins, no payment, no outbound mail
  except the reply to `xuemor92@gmail.com`. Anything not verifiable is
  marked UNKNOWN. Never invent numbers.
- No credentials, tokens, passwords or private mail in this repo, ever.
