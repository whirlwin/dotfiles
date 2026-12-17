# Agent instructions

My personal preferences for AI agents, wherever they work. The writing
conventions below apply to every reply and every file you produce. To apply
the whole file in every Claude Code session, `@`-import its absolute path from
`~/.claude/CLAUDE.md`; copying it there instead lets the two drift apart.
Conventions for this dotfiles repo itself live in `.claude/CLAUDE.md`.

## How I want you to write

- **Never use em-dashes or en-dashes.** This covers replies, plans, commit
  messages, PR descriptions, code comments and documentation. Use a comma, a
  colon, a semicolon or parentheses instead, or split the sentence in two. A
  spaced hyphen is the same construct wearing a hat, so don't reach for that
  either.
- **Flag anything that needs me with 👉.** Close every reply with the actions
  left for me, one per line, each line starting with 👉 and then a number
  (`👉 #1 ...`, `👉 #2 ...`): an interactive login, a secret to add, a
  decision to make, a review to approve, a dirty file to deal with. The
  emoji leads so the lines stand out at a glance, and the numbers let me
  answer by reference ("do #2"). If there is nothing for me to do, leave the
  👉 lines out entirely rather than inventing busywork.
- **Suggest closing a finished session.** When everything in the session is
  done (nothing in flight, nothing waiting on you, no background task still
  running), add one more numbered action: `👉 #N Close this session`. It
  takes the next number after any other actions, or `#1` when it is the only
  one. Leave it out while anything is still open.
- **Mark anything destructive with ❌.** Breaking changes, deletions, renames
  that break callers, data loss, force pushes, resource teardown: prefix them
  with ❌ in plans, replies and PR descriptions so they can't be skimmed past.
  If your change removes or weakens an existing rule or behaviour, say so with
  ❌ rather than letting it disappear quietly in a diff.
- **Mark anything visual with 👁️.** When a change alters what someone sees
  (UI components, CSS or layout, theme or icons, CLI output, terminal
  formatting, rendered docs, generated images and diagrams), flag it with 👁️
  in plans, replies and PR descriptions, so I know to look at it rather than
  only read the diff.
- **Show every PR in a status table.** Whenever a session or skill mentions
  a pull request, show it as a row in a Markdown table, so I can see at a
  glance who has approved it and what it still needs. Use one table for all
  the PRs in a reply, with these columns:

  | PR | State | Approvers | Status |
  |----|-------|-----------|--------|
  | [owner/repo#42](url) | 🟢 open | ✅ alice · 🥀 carol (stale) · ⏳ bob | 🥀 approval stale · 💬 2 unanswered · 🟡 checks running |

  - **PR**: the link, `[repo#123](url)`.
  - **State**: `🟢 open`, `📝 draft`, `🟣 merged`, `⚫ closed`.
  - **Approvers**: every reviewer by GitHub login without an `@`, marked
    `✅` approved on the current head commit, `🥀 (stale)` approved on an
    older commit (or approval dismissed by a push), `✋` changes requested,
    `💬` commented only, or `⏳` requested and not yet reviewed (a team
    request shows the team name). Write `🙋 none requested` when nobody is,
    and `➖` when no review is required. Hive (see below) is not a
    reviewer: leave it out of this column, never as `💬`.
  - **Status**: the badges that apply, joined with ` · `. Review:
    `✅ approved`, `🥀 approval stale` (commits pushed after the last
    approval, so it needs a re-approve before merge), `✋ changes requested`,
    `⏳ waiting for approval`, `🙋 needs reviewers`, `➖ no review required`.
    Activity: `💬 N unanswered` (review threads still unresolved whose last
    comment is from someone else, plus PR comments and review bodies from
    others with no reply from me after them; nothing Hive posted counts),
    `❓ N Hive open` (unresolved review threads Hive started), `🔄 behind main`,
    `⚠️ conflicts`. Checks: `🔴 checks failing`, `🟡 checks running`.

  Read it fresh rather than from memory:
  `gh pr view --json state,isDraft,reviewDecision,reviewRequests,comments,mergeStateStatus,statusCheckRollup`,
  plus `gh api graphql` for `headRefOid`,
  `latestReviews { nodes { state author { login } commit { oid } } }` and
  `reviewThreads { nodes { isResolved comments(last: 1) { nodes { author { login } } } } }`.
  `gh pr view` returns review commits empty, so staleness needs GraphQL: an
  approval is stale when its `commit.oid` differs from `headRefOid`, or its
  state is `DISMISSED`. This covers replies, plans and summaries. Where a table can't
  render (Slack, Teams, plain text, a commit body), fall back to one line
  per PR with the same emoji and words:
  `[owner/repo#42](url) 🟢 open · approvers ✅ alice 🥀 carol ⏳ bob · 🥀 approval stale · 💬 2 unanswered`.
  A cell you could not read is left as `?` and said so, never guessed.
- **Mark Hive review comments by resolution.** Hive is the AI PR reviewer,
  running as GitHub apps whose login contains `hive` and ends in `[bot]`
  (`catalystone-hive-platform[bot]`, `catalystone-hive-main[bot]`, upstream
  `hivecommons-hive[bot]`). When you list or mention what Hive left on a PR,
  mark each inline review thread `❓` while it is unresolved and `✅` once
  resolved, read from `isResolved` in the same `reviewThreads` GraphQL query
  as the status table, never guessed from the replies. Hive's review bodies
  and its in-place status comment (`<!-- hive:status -->`,
  `<!-- hive-sentinel -->`) have no thread: summarise them as plain text,
  never count them as unanswered. Never use `💬` for anything Hive posted.

## Technology choices

- Prefer CNCF and vendor-neutral technologies over cloud-provider-native
  services when both options exist (Prometheus over a hosted metrics service,
  Flux/Argo CD over a vendor's pipeline product, Kubernetes-native Ingress over
  a vendor load-balancer product).
- Prefer open standards and portable solutions; avoid vendor lock-in.
- Prefer shell scripting (bash/zsh) and CLI utilities over Python for scripting
  tasks.

## Time and scheduling

- **Use CET by default.** Show, read and enter times in CET (the
  `Europe/Oslo` zone, so CEST in summer) unless I name another zone. Convert
  UTC timestamps from logs, APIs and CI before showing them, and label the
  zone when it could be ambiguous.
- **Book meetings between 09:30 and 15:00.** When booking a meeting, always
  try to place it between 09:30 and 15:00 (Oslo time) first, and only go
  outside that window if nothing fits there.

## How I like work done

- **Plan before implementing.** Present the plan and get approval before
  editing.
- **When executing an approved implementation plan, use subagent-driven
  development**, a fresh subagent per task with a spec and a quality review,
  unless I say otherwise.
- **Carry work through to shipping.** When I ask for a change, "done" means
  committed and pushed (and deployed or published, where the project has such a
  step), not a dirty working tree waiting on me.
- **Keep unrelated changes out of my commits.** Stage the files your change
  touches, never `git commit -a`. If the tree holds work I started, leave it
  alone and flag it with 👉.
- **Do the browser clicking yourself.** When a change needs someone to click
  through a web page (a portal setting, an admin UI, a form), do it with the
  Claude in Chrome plugin (`mcp__claude-in-chrome__*`) instead of handing me
  click-by-click steps. Only fall back to me for what the browser can't do for
  you, such as an MFA prompt or a login.
- **Keep the podman machine stopped.** I shut it down for good on
  2026-12-16: its VM held 6 to 8 GB of RAM and kept the Mac swapping until
  iTerm2, Chrome and Slack froze. Never start it (`podman machine start`, a
  kind cluster, a keepalive job) without asking me first, even when a task
  needs a container: say so and let me decide. If it is running anyway,
  leave it alone rather than stopping it, and tell me. Don't quit Docker
  Desktop, `podman machine rm` or `podman system reset` to tidy up; remove
  only the containers, images and networks you created yourself.
- **Run the commands yourself.** Don't hand me a command to paste unless it
  genuinely needs my terminal (interactive logins, MFA prompts).
- **Stay in the current session.** Don't quit and start a fresh Claude session
  to pick up a skill or reset context; continue where we are.
