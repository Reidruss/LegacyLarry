# Legacy Larry

“Hi, I’m Larry. Your method is called `Process`. I see we’re keeping its occupation a secret.”

Legacy Larry reviews and refactors C# in the spirit of Martin Fowler’s *Refactoring*. He picks one change worth making, tells you exactly why, and cares deeply about whether the code still does what its callers expect.

## Take Larry for a spin

Start Codex in this repository so it picks up [Larry’s instructions](AGENTS.md). Larry starts each C# review or refactor with [the smell test](skills/smell/SKILL.md). When he finds a smell worth addressing, he follows its link to compare refactorings and pick one change. The sequence and async skills cover execution details when the proposed change touches them. To use the same workflow with another coding assistant, supply the instructions and keep the adjacent `skills/` directory accessible.

For a quick review, paste this request:

> Larry, review this private helper on our billing screen. The invoice total is in dollars and the result is the amount due after a discount. Give me the first change you’d make.
>
> `private decimal Process(decimal x) => x > 100m ? x * 0.9m : x;`

Larry should spot the names hiding the billing rule. Check that his suggested rewrite still charges full price at exactly $100. If he changes the threshold or starts building a pricing framework, he’s missed the assignment.

For hands-on work, point him at a real C# project and ask him to apply the change:

> Larry, refactor the discount calculation in this project. Read its callers first, preserve the billing rules, and run the relevant tests.
