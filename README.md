# Rust Skills

Three portable [Agent Skills](https://agentskills.io/specification) for Rust projects. Use them independently or combine them when an optimization changes ownership or concurrency. All three consist of Markdown instructions and references. They install no hooks, MCP servers or Rust dependencies.

| Skill | Use it when | Expected result |
| --- | --- | --- |
| [rust-best-practices](skills/rust-best-practices/SKILL.md) | Implementing Rust code, handling errors, choosing idioms or writing tests | A focused change with caller impact and verification |
| [rust-expert](skills/rust-expert/SKILL.md) | Designing a crate, changing a public API, reviewing async, unsafe or FFI code | An ownership model, a concrete failure path and a regression check |
| [rust-performance-expert](skills/rust-performance-expert/SKILL.md) | Investigating a slow service, high RSS, lock contention or a benchmark regression | A reproducible comparison, correctness checks and a decision with uncertainty |

## Install for multiple agents

Use Node.js with npx. The examples pin the [skills CLI](https://github.com/vercel-labs/skills) version used for installation tests. Review the source before installing. Choose one scope to avoid duplicate entries.

### Keep an existing pinned installation

If you already maintain a local `rust-best-practices`, skip the full installation commands below. Use this command for installation and updates. Keep the same two names when removing skills. Avoid a second copy under a different scope.

```sh
npx --yes skills@1.11.0 add dyxushuai/rust-skills \
  --skill rust-expert rust-performance-expert \
  --agent codex claude-code antigravity pi --global --yes
```

### Global installation for all four clients

Run once for your user account.

```sh
npx --yes skills@1.11.0 add dyxushuai/rust-skills \
  --skill rust-best-practices rust-expert rust-performance-expert \
  --agent codex claude-code antigravity pi --global --yes
```

Start a fresh session in each client. The table shows the default Unix paths for the four-client installation. Custom client homes may differ.

| Client | CLI agent ID | Global skill directory | Project skill directory | Try it |
| --- | --- | --- | --- | --- |
| Codex | `codex` | `~/.agents/skills/` | `.agents/skills/` | `$rust-expert Review this public API.` |
| Claude Code | `claude-code` | `~/.claude/skills/` | `.claude/skills/` | `/rust-expert Review this public API.` |
| Antigravity CLI | `antigravity` | `~/.gemini/config/skills/` | `.agents/skills/` | `Use rust-expert to review this public API.` |
| Pi | `pi` | `~/.agents/skills/` | `.agents/skills/` | `/skill:rust-expert Review this public API.` |

Use `rust-best-practices` for idiomatic implementation or `rust-performance-expert` for profiling or benchmark work. In a shared installation the CLI can link client directories to the same source. A single-client install can use a direct copy. Clients that scan the same directory may discover a skill even if omitted from the agent list.

### Project installation for a team

From the Rust repository root, omit `--global`. Review the generated files and links before committing them. Keep relative links and their targets together.

```sh
npx --yes skills@1.11.0 add dyxushuai/rust-skills \
  --skill rust-best-practices rust-expert rust-performance-expert \
  --agent codex claude-code antigravity pi --yes
```

### One client or one skill

Use any agent ID from the table. This example installs only the performance skill for Claude Code.

```sh
npx --yes skills@1.11.0 add dyxushuai/rust-skills \
  --skill rust-performance-expert --agent claude-code --global --yes
```

### Manual or offline installation

Transfer a reviewed checkout to the target computer. Copy all three complete skill folders, including `references/`, into the directories in the table. For example, from the checkout on a Unix host with default paths, use the following for a fresh global installation. It stops before replacing an existing skill.

```sh
(
  set -eu
  for root in "$HOME/.agents/skills" "$HOME/.claude/skills" "$HOME/.gemini/config/skills"; do
    for skill in rust-best-practices rust-expert rust-performance-expert; do
      test -f "skills/$skill/SKILL.md"
      if test -e "$root/$skill" || test -L "$root/$skill"; then
        echo "Already installed at $root/$skill" >&2
        exit 1
      fi
    done
  done
  for root in "$HOME/.agents/skills" "$HOME/.claude/skills" "$HOME/.gemini/config/skills"; do
    mkdir -p "$root"
    cp -R skills/rust-best-practices skills/rust-expert skills/rust-performance-expert "$root/"
  done
)
```

For another Agent Skills client, copy each folder into its documented skill directory. Keep the folder names unchanged. Invocation syntax and automatic selection depend on that client.

## Verify and maintain

1. Run `npx --yes skills@1.11.0 list --global` for a global CLI installation. Omit `--global` for a project. This checks installation only.
2. Start a new session. Check the skill picker or ask the agent to quote the first sentence of each installed skill's description. Compare with the linked files above. If a skill is missing, check custom homes, disabled skills, project trust and broken links.
3. Run a [behavior check](CHECKS.md). A model account and any profiling tools are separate from the skill files.

To update, review upstream changes and repeat the original installation command. For a reproducible revision, check out a specific commit and replace `dyxushuai/rust-skills` with the absolute path to that checkout. Pinning the CLI alone does not pin the skills.

To remove the four-client global CLI installation, run the following. Match your original scope and agent list. Other clients sharing these directories may lose access too.

```sh
npx --yes skills@1.11.0 remove rust-best-practices rust-expert rust-performance-expert \
  --agent codex claude-code antigravity pi --global --yes
```

For manual copies, remove only the folders you installed after checking for local edits. Restart the clients.

## Example requests

- Design a Rust library with a synchronous parser and an optional Tokio adapter. Show which crate owns the bytes and how to test a downstream build without Tokio.
- Review shutdown while the consumer is blocked on a full queue. Give a deterministic test for the most serious failure.
- Investigate a p99 regression after batching. Keep offered load fixed and include dropped requests and memory retained after bursts.

[MIT license](LICENSE). The best-practices bundle includes [BeautifulRust](skills/rust-best-practices/LICENSE) and [Apollo](skills/rust-best-practices/LICENSE-apollo) notices.
