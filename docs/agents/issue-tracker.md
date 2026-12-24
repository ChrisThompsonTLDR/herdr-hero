# Issue tracker: Gitea (orum-authored, not upstream)

Specs, tickets and wayfinder maps for this repo live as Gitea issues on `orum/herdr-hero`. Every operation is a call to the Gitea MCP (`mcp__plugin_orum_gitea__gitea-issue_write`, `-issue_read`, `-list_issues`, `-search_issues`, `-label_read`, `-label_write`, `-pull_request_write`). Never use the REST API, `tea`, `gh` or the database. If a call fails or the MCP lacks a capability, stop on that step and report the error verbatim; never guess a value, never substitute another route.

## What Gitea gives natively

- **Dependencies: yes.** `issue_write` `add_dependency` / `remove_dependency` (`issue_number`, `dependency_type` `blocked_by` or `blocking`, `related_issue_number`), read with `issue_read` `get_blocked_by` / `get_blocking` (page to the end). An issue with an open blocker cannot be closed: the call fails with "cannot close this issue or pull request because it still has open dependencies".
- **Sub-issues: no.** Gitea has none (go-gitea/gitea#36696 is an unaccepted proposal). The parent link is the first body line `Part of #<parent>` plus a dependency, both defined below. Gitea gives no progress roll-up.
- **Exclusive scoped labels: yes.** A label named `kind/spec` created with `exclusive: true` replaces any other `kind/` label when applied.
- **Issues and PRs share one number space**, so a bare `#42` may be either.
- `list_issues` omits the issue body. To test a body convention (`Part of #n`), read each candidate with `issue_read` `get`.
- Pass a small `perPage` to `list_issues`, or use `search_issues`, so one call never prints a whole backlog; page on when more is needed.

## Labels

Create each missing label once, at conversion, with `label_write` `create_repo_label` (an org label with `create_org_label` serves every repo; ask before adding one for the whole org). Resolve ids with `label_read` `list_repo_labels` (page to the end). The six `chain/` step labels are the exception: they are org labels in the orum org, so never create them as repo labels there; check for them with `label_read` `list_org_labels`, because `list_repo_labels` never returns an org label and Gitea resolves a name against repo labels first, so a repo copy would take every later write. Only a repo outside the orum org gets its own copies (Set the effort's step).

| Label | Exclusive | Meaning |
| --- | --- | --- |
| `kind/spec` | yes | The issue is a spec |
| `kind/ticket` | yes | The issue is a ticket under a spec |
| `chain:ready` | no | The skills' `ready-for-agent`: an implementer subagent of the chain may take it |
| `wayfinder:map`, `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling`, `wayfinder:task` | no | Wayfinder map and its child types |
| `chain/spec`, `chain/tickets`, `chain/build`, `chain/pr`, `chain/merged`, `chain/done` | yes | The effort's step, on its spec only (Set the effort's step); org labels in the orum org, never repo labels there |

Attach with `issue_write` `add_labels` (label names or ids), remove with `remove_label` (`label_id`), swap all with `replace_labels`.

## Role mapping

- **`ready-for-agent` maps to `chain:ready`** wherever `/to-spec` and `/to-tickets` say to apply it. Chain tickets never carry the opencode hand-off label, so `chain:ready` never triggers it. Inside the Chain, `/implement-spec` hands a ticket to opencode only by assigning the Gitea issue to `mender-bot`, after `opencode-eligibility` accepts it; a ticket is a candidate when its body has a `**Files:**` section (`/to-tickets` writes one only on tickets it expects to be small and mechanical). Outside the Chain, handing a ticket to opencode is the deliberate `hand-to-opencode` step.
- `/triage` keeps its own fixed labels and its own `ready-for-agent` hand-off (its Orum adaptation overrides this file). Never put `chain:ready` on an issue through `/triage`.
- Other triage roles are not used by the chain.

## Conventions

- **Create / publish to the issue tracker**: search first (`list_issues` with `labels` and `state` `all`, or `search_issues`); update on a confident match, `issue_write` `create` only when new. A spec found by that search (a `kind/spec` issue) gets a comment with the corrections, never a body or title update (the spec-body rule below). `title` and `body` are required, labels go in `labels`.
- **Read / fetch the relevant ticket**: `issue_read` `get`, then every page of `get_comments`, then `get_blocked_by` and `get_blocking`. Read until a page comes back short.
- **List**: `list_issues` with `labels`, `state`, `page` (and `type` `issues`). Page to the end; a short page is the end.
- **Comment**: `issue_write` `add_comment` (`issue_number`, `body`).
- **Close**: `issue_write` `update` with `state` `closed`. If Gitea refuses because of an open dependency, report that error; do not remove the dependency to get around it.
- **Link text**: write issues as `#<n>` in bodies. In prose to the user, refer by title with the link; never a bare number.

## Spec

- One issue with the exclusive labels `kind/spec` and `chain/spec`, and `chain:ready`, body from the `/to-spec` template.
- **The spec body is not edited after `/to-spec` publishes it.** Corrections go in a comment. The orum mod enforces this (`hooks/spec-body.ts`, with the label read of `hooks/spec-body-labels.py`): it refuses an `issue_write` `update` that sets a `body` or `title` on a `kind/spec` issue, and any `add_labels`, `remove_label`, `replace_labels` or `clear_labels` call that would take `kind/spec` off one (another `kind/` label replaces it); a `chain/` label added by name passes. The only things that change on a spec afterward are its dependencies (tickets added by `/to-tickets`), its `chain/` step label (Set the effort's step), its comments, and its open or closed state.
- A spec is closed only by the post-merge step, once every ticket is closed (see Closing).

## Set the effort's step

An effort's step is one exclusive label on its spec issue, scope `chain` (Gitea takes the scope as the text before the last `/`). This section is the one place the step labels, their meanings, their writers and the order live; a skill names this section and restates none of it.

| Label | Meaning | Written by |
| --- | --- | --- |
| `chain/spec` | spec published; `/to-tickets` next | `/to-spec`, in the `create` call |
| `chain/tickets` | tickets published; `/implement-spec` next | `/to-tickets`, last act |
| `chain/build` | integration branch cut, tickets being built; the integration PR next | `/implement-spec`, when it cuts the branch |
| `chain/pr` | integration PR open; its merge next | `/implement-spec`, right after opening the PR |
| `chain/merged` | integration PR merged; `/retro` next | the dispatcher (orum/claude-config#708); a business-world session's `chain-close` |
| `chain/done` | retro posted; nothing next, the effort is finished | `/retro`, last act |

- **Where the labels live.** In the orum org they are org labels, so every orum repo, a new one included, has them. In a repo outside the orum org the setup skill creates them as repo labels (`setup-matt-pocock-skills`, Orum adaptation). Each label is `exclusive`, so adding `chain/tickets` removes `chain/spec`, and its Gitea description is its Meaning cell without the backticks.
- **Forward only.** The order is spec, tickets, build, pr, merged, done. A spec with no `chain/` label counts as before every step. Before its write a step reads the spec (`issue_read` `get`, `labels`); when the `chain/` label there is already at or past the step's own, the step leaves it alone and says so in one line, naming the label it found. Re-running `/to-tickets` on an effort already building is the common case. Nothing writes a label backward: a wrong label is corrected by hand. A `chain/` label outside the six, or two of them, is an error: stop and report it.
- **The write.** `issue_write` `add_labels` on the spec, with the label's name in `labels`, never its id (the spec-body guard refuses an id it cannot match to one of the spec's labels). `/to-spec` makes no separate write: it passes `chain/spec` in the `labels` of its `create` call.
- **A failed write stops the step.** When the write fails (for `/to-spec`, its `create`), the step stops there and reports the MCP error verbatim; it never reports done while the label is wrong.
- **Read-back.** After every write, `/to-spec`'s `create` included, `issue_read` `get` on the spec, and check that its `labels` hold the new label and no other `chain/` label. A read-back that fails or shows another label stops the step the same way.
- **Close-out marker.** `/retro` posts its findings as one comment on the spec whose first line is exactly `<!-- chain:retro -->`, then sets `chain/done`. Find the marker by reading every comment page (`get_comments`) and matching the first line exactly.
- **Which PR names the spec.** Of an effort's PRs, the integration PR alone carries `Refs #<spec>`, a line of its body; a ticket PR carries `Refs: #<ticket>`. The dispatcher finds the integration PR by that line to set `chain/merged` and close the spec, and a second PR into the default branch with the line stops the close.
- **Proven live.** On 2026-12-11, on the throwaway issue orum/claude-config#768: `create` with `labels` `["chain/spec"]` by name set the org label (id 511), and `add_labels` with `["chain/tickets"]` by name set the org label (id 512) and removed `chain/spec`, each read back with `issue_read` `get_labels`.

## Ticket (make-sub-issue)

A ticket is a child of exactly one spec:

1. Create the issue (`issue_write` `create`) with labels `kind/ticket` and `chain:ready`. The first line of its body is exactly `Part of #<spec>`, then a blank line, then the `/to-tickets` issue template without its `Parent` section and without its `Blocked by` section (the edges are native).
2. Make the spec depend on it: `issue_write` `add_dependency` on the spec with `dependency_type` `blocked_by` and `related_issue_number` the ticket. The spec thus lists every child in its dependency sidebar and cannot close while one is open.
3. For each blocker of the ticket, `add_dependency` on the ticket with `blocked_by` and `related_issue_number` the blocker. Publish tickets blockers first so every blocker already has a number.
4. When the ticket comes from an existing issue, `issue_write` `update` that issue's body with `Part of #<spec>` prepended, and add the labels.

"Do NOT close or modify any parent issue" (the `/to-tickets` rule) is read as: never close, retitle or rewrite the spec, and never change its labels except its `chain/` step; adding the `blocked_by` edge in step 2 and setting the step label (Set the effort's step) are the only allowed changes. Re-running `/to-tickets` to add a ticket is allowed: repeat steps 1 to 3 for the new ticket only.

A ticket that carries two `Part of` lines, or two specs, is an error: remove the second line and its dependency (`remove_dependency`) before continuing.

## Blocking

Edges between tickets are native Gitea dependencies (above), never a `Blocked by:` body line. A ticket is unblocked when every blocker is closed (read the `state` of every entry `get_blocked_by` returns; an empty list, or only closed entries, means unblocked). If a dependency cannot be created, stop and report the error; do not write a body line instead.

## Frontier

The tickets an implementer may start: `list_issues` with `labels` `["kind/ticket"]`, `state` `open`, paged to the end; keep those whose body (read with `issue_read` `get`) starts with `Part of #<spec>`; drop any with an assignee, and any with an open blocker (`get_blocked_by`, paged, entry `state` `open`). The spec's tickets are the ones its dependency list (`get_blocked_by` on the spec) names; use that list to cross-check.

## Integration branch and PR

- The integration branch for a spec is named `spec/<n>-<slug>`: `<n>` the spec's number, `<slug>` its title in lowercase ASCII with runs of other characters turned into single hyphens.
- The integration PR (`pull_request_write` `create`, body from the `pr` skill; the implement-spec skill says when it opens) lists one `Closes #<ticket>` line per ticket and **no closing keyword for the spec**. Name the spec with one line `Refs #<spec>` (the dispatcher finds the PR by it, also after the branch is deleted). Never put `close`, `closes`, `fix`, `fixes`, `resolve` or `resolves` before the spec number.
- When the code repo (the spec's `Code repo: <owner>/<name>` line) is not the tracker repo, qualify every reference in that repo: the PR body uses `Refs <tracker owner>/<tracker repo>#<spec>` and `Closes <tracker owner>/<tracker repo>#<ticket>`, and commit footers use `Refs: <tracker owner>/<tracker repo>#<ticket>`. A bare `#n` there points at the code repo's own issues and is ignored.
- Implementer commits on the integration branch carry a footer `Refs: #<ticket>` (or `Closes #<ticket>`); `chain-close --close-ticket` closes a forgotten ticket only when a commit of the merged PR carries it.
- Gitea closes each listed ticket when the PR merges. It acts on a closing keyword only at a merge into the default branch, so a ticket stays open after its own PR merges into the integration branch. Because a ticket closes only when its blockers are closed, merge order never matters for the PR itself.

## Closing (post-merge step)

A spec closes after its integration PR has merged and every ticket is closed; Gitea refuses the close while a ticket is open. Who closes it:

- **A repo the dispatcher acts on**: the dispatcher sets `chain/merged` and closes the spec at the merge (orum/claude-config#703).
- **A business-world repo**: the session that merged the integration PR runs `chain-close <spec> --pr <owner>/<repo>#<n>`, as the `pr` skill says.

Until orum/claude-config#978 is built, the dispatcher closes a spec only at the merge, so a spec that merges with a rollout ticket open is closed with `chain-close <spec> --pr <owner>/<repo>#<n>` once that ticket closes. A ticket left open because the PR missed its `Closes` line is closed by the same command with `--close-ticket <ticket>`. Report a refusal of `chain-close` as it is printed.

## Pull requests as a triage surface

**PRs as a request surface: no.** (Set to `yes` only if this repo treats external PRs as feature requests; `/triage` reads this flag.) When `yes`, read a PR with `pull_request_read`, list with `list_pull_requests`, and label, comment and close through `issue_write` using the PR's number.

## Wayfinding operations

Used by `/wayfinder`. The **map** is one issue with **child** issues as tickets. Same operations as `wayfinder/issue-tracker-gitea.md`.

- **Map**: one issue labeled `wayfinder:map`, holding Destination / Notes / Decisions so far / Not yet specified / Out of scope, and a task list of its tickets (`- [ ] #<n> <title>`), which Gitea renders with progress. It does not carry `kind/` labels.
- **Child ticket**: an issue labeled only with `wayfinder:<type>` (`research`, `prototype`, `grilling`, `task`); it never carries `kind/` or `chain:` labels. Its body starts with `Part of #<map>`, and the map depends on it (`add_dependency` on the map, `blocked_by` the child), so the map cannot close while a child is open. Claimed = assigned to the driving user (`issue_write` `update`, `assignees`).
- **Blocking**: native dependencies between children, as above.
- **Frontier**: `list_issues` with `labels` of the ticket types, `state` open; keep those whose body names `Part of #<map>`, drop the assigned ones and those with an open blocker; first in map order wins.
- **Claim**: assign the issue as the session's first write.
- **Resolve**: post the answer as a comment, close the issue, tick its line in the map's task list and append a context pointer (gist and link) to the map's Decisions so far.
- **Refer by name**: titles wrap the links; never a bare number.
