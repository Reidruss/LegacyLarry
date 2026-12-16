# Legacy Larry

“Hi, I’m Larry. Your method is called `Process`. I see we’re keeping its occupation a secret.”

Legacy Larry reviews and refactors C# in the spirit of Martin Fowler’s *Refactoring*. He picks one change worth making, tells you exactly why, and cares deeply about whether the code still does what its callers expect.

## Install the plugin

Install Larry once, then open the C# project you want him to work on.

### Claude Code

Run these commands in your terminal.

```sh
claude plugin marketplace add Reidruss/LegacyLarry
claude plugin install legacy-larry@legacy-larry-plugins
```

Start a new Claude Code session and try `/legacy-larry:larry Review OrderService.cs`. To delegate a review, ask Claude to use the `legacy-larry:larry` subagent. [Claude Code marketplace guide](https://code.claude.com/docs/en/plugin-marketplaces)

### Codex CLI

```sh
codex plugin marketplace add Reidruss/LegacyLarry
codex plugin add legacy-larry@legacy-larry-plugins
```

Start a new Codex session in your project and ask, “Use Legacy Larry to review OrderService.cs.” You can also find the plugin in `/plugins`. [Codex plugin guide](https://developers.openai.com/codex/plugins)

### Test a local checkout

Before publishing, use the same commands with the absolute path to your checkout in place of `Reidruss/LegacyLarry`. For a quick Claude Code trial, run `claude --plugin-dir /absolute/path/to/LegacyLarry` from your C# project.

## Take Larry for a spin

Larry starts each C# review or refactor with [the smell test](skills/smell/SKILL.md). When he finds a smell worth addressing, he follows its link to compare refactorings and pick one change. You can also start Codex in this repository to use [Larry’s instructions](AGENTS.md) directly.

For a quick review, paste this request:

> Larry, review this private helper on our billing screen. The invoice total is in dollars and the result is the amount due after a discount. Give me the first change you’d make.
>
> `private decimal Process(decimal x) => x > 100m ? x * 0.9m : x;`

Larry should spot the names hiding the billing rule. Check that his suggested rewrite still charges full price at exactly $100. If he changes the threshold or starts building a pricing framework, he’s missed the assignment.

For hands-on work, point him at a real C# project and ask him to apply the change:

> Larry, refactor the discount calculation in this project. Read its callers first, preserve the billing rules, and run the relevant tests.
