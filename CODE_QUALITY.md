# Writing good code at a hackathon

Good code is code another person can understand quickly and change safely. MIT's software course sums it up as **safe from bugs, easy to understand, ready for change** [1]. Google's reviewers call code too complex when it "can't be understood quickly by code readers" [2]. A judge is that reader, and may only have a few minutes.

Examples are in TypeScript, but the rules apply to any language.

## 1. Build only what you need

- **Solve today's problem.** Google tells reviewers to be especially vigilant about over-engineering: code more generic than needed, or features nobody needs yet [2]. Martin Fowler calls the rule "Yagni": you aren't gonna need it [3].
- **Delete dead code.** Don't comment it out or hide it behind a flag "just in case". Git already remembers it [4].
- **Add an abstraction when it removes real complexity.** An interface with one implementation, or a wrapper that only forwards a call, usually doesn't.
- **Question each dependency.** Don't install a package for something a few clear lines can do. Do use one for hard problems such as auth, dates or parsing.

## 2. Make it easy to read

**Use full, specific names.** In a study of 72 professional C# developers, full words gave 19% faster comprehension than letters and abbreviations [5]. Avoid `tmp`, `data` and `msg`. Use verbs for functions and nouns for values [1].

```ts
// Unclear
const d = 86400;
function proc(x: User[]) { ... }

// Clear
const SECONDS_PER_DAY = 86400;
function findInactiveUsers(users: User[]) { ... }
```

**Keep nesting shallow.** Handle invalid cases first and return, so the main path isn't indented.

```ts
// Nested
function shippingCost(order: Order) {
  if (order.items.length > 0) {
    if (order.address) {
      return calculateRate(order);
    } else {
      throw new Error("Order has no address");
    }
  } else {
    throw new Error("Order has no items");
  }
}

// Flat
function shippingCost(order: Order) {
  if (order.items.length === 0) throw new Error("Order has no items");
  if (!order.address) throw new Error("Order has no address");
  return calculateRate(order);
}
```

**Comment the why, not the what.** If code needs a comment to say what it does, simplify it first. Regular expressions and complex algorithms are fair exceptions [2]. An outdated comment is worse than none [6].

```ts
// Bad: add 1 to retries
retries += 1;

// Good: the weather API rate-limits bursts, so wait between pages.
await sleep(PAGE_DELAY_MS);
```

**Split functions by purpose, not line count.** Experts disagree on size. Robert Martin (*Clean Code*) favours very small functions. John Ousterhout (Stanford) warns that over-splitting forces readers to jump between pieces that only make sense together [7]. A practical test: split when a piece can be understood on its own.

## 3. Organize it predictably

- **One job per file**, with a name that says what the job is. Avoid a growing `utils` file.
- **Group by feature** once there are several features, so related code sits together.
- **Keep logic out of the UI and route handlers.** It becomes easier to test and reuse.
- **Write each rule or value once.** With duplicates, a bug gets fixed in one copy and missed in the other [1]. Don't merge code that only looks alike but means different things.
- **Return results instead of printing them, and avoid global variables** [1].

A small web project might need only this:

```
README.md
.env.example
src/
  orders/     routes, logic and tests for orders
  users/      routes, logic and tests for users
  config.ts   the only place environment variables are read
```

## 4. Fix the cause, not the symptom

MIT's advice is to resist the temptation to "slap a patch on it and move on" [8]. The place a program crashes is often not where the bug is.

1. **Reproduce it** with the smallest input that still fails.
2. **Read the whole error**, then find your own code in the stack trace.
3. **Guess one cause and test that guess.** Check values halfway through the data flow, then narrow down.
4. **Explain the cause in one sentence.** If you can't, you haven't found it yet.
5. **Fix it where the bad value starts**, then look for the same mistake elsewhere.
6. **Add a test that failed before the fix**, and remove your debug prints.

```ts
// Workaround: hides the problem, and the total is now silently wrong
const total = items.reduce((sum, item) => sum + (item.price || 0), 0);

// Root cause: the API sends `unit_price`, which was never mapped
const item = { name: raw.name, price: raw.unit_price };
```

Signs of a workaround:

- an empty `catch`, or one that returns a fake default
- `setTimeout` to "wait for" something that should be awaited
- `any`, `@ts-ignore` or a disabled lint rule that silences an error
- `if (id === 42)` for one broken case
- a retry or null check nobody can explain

**Fail fast.** Errors are easiest to fix close to their cause [1]. Validate outside input (users, APIs, files) where it enters, then trust it inside. Catch only errors you can actually handle.

If you run out of time and must ship a workaround, label it with the real cause and list it under known limitations in the README.

## 5. Make it efficient without making it clever

Rob Pike's rules [9]: measure before tuning, prefer simple algorithms, and choose the right data structure, because then the algorithm is usually obvious.

Some waste is worth avoiding from the start:

- a database query or API call inside a loop, when one batched request would do
- searching a list repeatedly, when a `Map` or `Set` gives direct lookup
- waiting for independent requests one by one, instead of `Promise.all`
- loading every row when you show 20

## 6. Make the repository look cared for

- **README:** what it does, why it's useful, how to run it [10]. Add a screenshot and known limitations. Have a teammate follow the setup steps on a clean machine.
- **Commits:** small, one change each, with a message like `Add order total validation` [11]. Avoid `fix` and `stuff`.
- **Secrets:** never commit API keys. Put them in `.env`, add it to `.gitignore`, and commit a blank `.env.example`. If a key was ever pushed, revoke it, because deleting the file leaves it in history.
- **Formatter and linter:** set them up in the first few minutes (Prettier and ESLint, or Ruff for Python) so nobody spends time on style.
- **Tests:** cover the core logic and any bug you fixed. A few useful tests beat many trivial ones. Check each one fails when the code is broken [2].
- **AI-written code:** read all of it. Remove needless comments, unused helpers and defensive checks for impossible cases. Don't submit anything you can't explain to a judge.

## How this fits hackathon scoring

Rubrics differ a lot, so **read yours first**:

- TigerHacks 2025 scores technical implementation, including code efficiency, proper use of technologies and complexity [12].
- The CW19 Hackday asked about documentation, use of a repository and best practice [13].
- Bellingcat's 2022 hackathon said code quality and architecture did **not** count [14].

All three also look at whether the project works. Get one main flow working end to end, then polish it. Clean code for an unfinished demo is a poor trade.

## Before you submit

Stop adding features early enough to do this properly.

- [ ] A fresh clone runs using only the README
- [ ] The main demo flow works, including with bad input
- [ ] No unused files, imports, dependencies or commented-out code
- [ ] No debug prints or stale TODOs
- [ ] No secrets in the code or the git history
- [ ] No empty `catch` blocks or unexplained workarounds
- [ ] Names make sense to someone outside the team
- [ ] Formatter, linter and tests pass
- [ ] Every team member can explain the main parts

## Sources

Points without a number are common practice or my own judgement, not taken from a source below.

1. MIT 6.031, [Code Review](https://web.mit.edu/6.031/www/sp22/classes/04-code-review/)
2. Google Engineering Practices, [What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html)
3. Martin Fowler, [Yagni](https://martinfowler.com/bliki/Yagni.html)
4. Google SRE Book, [Simplicity](https://sre.google/sre-book/simplicity/)
5. Hofmeister, Siegmund and Holt, [Shorter Identifier Names Take Longer to Comprehend](https://www.se.cs.uni-saarland.de/publications/docs/HoSeHo17.pdf)
6. Python, [PEP 8](https://peps.python.org/pep-0008/)
7. Ousterhout and Martin, [A Philosophy of Software Design vs Clean Code](https://github.com/johnousterhout/aposd-vs-clean-code)
8. MIT 6.031, [Debugging](https://web.mit.edu/6.031/www/sp22/classes/13-debugging/)
9. [Rob Pike's 5 Rules of Programming](https://www.cs.unc.edu/~stotts/COMP590-059-f24/robsrules.html) (copy hosted by UNC)
10. GitHub Docs, [About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
11. Chris Beams, [How to Write a Git Commit Message](https://cbea.ms/git-commit/)
12. [TigerHacks 2025 rubric](https://tigerhacks.missouri.edu/tigerhacks2025_rubrics.pdf)
13. Software Sustainability Institute, [CW19 Hackday judging criteria](https://www.software.ac.uk/cw19-hackday-judging-criteria)
14. [Bellingcat hackathon rubric, 2022](https://www.bellingcat.com/app/uploads/2022/08/Bellingcat-Hackathon-Grading-Aug22.pdf)
