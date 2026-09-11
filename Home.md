# koha-ai-contributor-guide

A working proposal for the discipline an AI-assisted contributor should hold themselves to when filing patches to [Koha](https://koha-community.org/), and the mechanical tooling that enforces it.

This is **not** an adopted community standard. It is one shop's attempt to codify the review, disclosure, and pre-submit rigor an AI-heavy workflow needs so that Koha QA reviewers don't spend rounds catching things a mechanical gauntlet could have caught first. If the community picks up any of it, that's welcome. If they push back on parts of it, we'd rather find out here than in the Bugzilla queue.

The guide sits on top of the community's own contributor documentation:

- [Coding Guidelines](https://wiki.koha-community.org/wiki/Coding_Guidelines)
- [Commit messages](https://wiki.koha-community.org/wiki/Commit_messages)
- [Sign off on patches](https://wiki.koha-community.org/wiki/Sign_off_on_patches)
- [How to QA](https://wiki.koha-community.org/wiki/How_to_QA)
- [QA Test Tools](https://wiki.koha-community.org/wiki/QA_Test_Tools)
- [Unit Tests](https://wiki.koha-community.org/wiki/Unit_Tests)
- [Development workflow](https://wiki.koha-community.org/wiki/Development_workflow)
- [Interface patterns](https://wiki.koha-community.org/wiki/Interface_patterns)
- [Database updates](https://wiki.koha-community.org/wiki/Database_updates)

Where this guide differs from those, the wiki is the community's authority; the guide is the position one contributor is taking, with reasoning.

## What is here

- **`AGENTS.md`** — the contribution rules an AI-assisted contributor should follow when preparing a Koha patch. Named `AGENTS.md` for cross-agent discovery ([Claude Code](https://claude.com/claude-code) auto-loads `CLAUDE.md`, [Codex CLI](https://developers.openai.com/codex/cli/) reads `AGENTS.md`, [Gemini CLI](https://cloud.google.com/gemini/docs/codeassist/gemini-cli) reads both). Consumers symlink `CLAUDE.md → AGENTS.md`.
- **`tools/koha-presubmit.sh`** — a seven-step gauntlet a contributor runs against a commit before generating a Koha patch attachment. Wraps `misc/devel/tidy.pl`, `koha-qa.pl`, `prove xt/`, and a set of content-shape greps for AI-silent-violator patterns (Modern::Perl, atomicupdate rules, syspref triplet, US-English glossary, TT filter, commit-message shape, cross-family reviewer diversity).
- **`tools/ai-review-prompt.md`** — the base prompt handed to an LLM asked to perform a cross-family review round on a patch. Agent-family- and vendor-neutral; the caller substitutes project references and the diff.

## How to use

Drop into a Koha working tree of your own:

```bash
git clone https://github.com/cnighswonger/koha-ai-contributor-guide.git ~/koha-ai-contributor-guide
cd /path/to/your/koha
ln -sf ~/koha-ai-contributor-guide/AGENTS.md AGENTS.md
ln -sf AGENTS.md CLAUDE.md   # so Claude Code auto-loads it too
```

Run the gauntlet against the current commit before you attach:

```bash
export KOHA_REPO=$PWD
export KOHA_CONTAINER=kohadev-koha-1   # your koha-testing-docker container name
~/koha-ai-contributor-guide/tools/koha-presubmit.sh 1
```

Hand a diff to a cross-family reviewer using the template:

```bash
# whatever CLI wrapper you use for the second LLM
<cli> --prompt "$(cat ~/koha-ai-contributor-guide/tools/ai-review-prompt.md; echo; git show HEAD)"
```

## Contributing / disagreeing

If you're a Koha community member and something here is wrong or wants nuance, open an issue or a pull request on this repo — that's the right place to argue about the guide. The Koha `koha-devel` list is the right place to argue about the *underlying* community rules the guide sits on top of.

If the community adopts any of this, the repo will link to the wiki page(s) that supersede the corresponding sections here.

## License

GPL-3.0-or-later. Matches Koha itself; nothing here should require relicensing if any of it moves upstream to the community wiki or `docs/` tree.
