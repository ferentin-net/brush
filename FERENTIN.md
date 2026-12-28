# Ferentin mirror of brush

This is a mirror of [reubeno/brush](https://github.com/reubeno/brush) (MIT).
Ferentin depends on `brush-parser` from it through a pinned git revision in
[ferentin-endpoint](https://github.com/ferentin-net/ferentin-endpoint).

## Why this mirror exists

We use `brush-parser` to parse shell command lines that come from an untrusted
source: the commands AI agents run on a governed device. A malformed or hostile
command line has to come back as an error, promptly. It must not take the
process down or hold the thread that parses it.

## What is changed

`main` is upstream `4730fc3` plus three commits, all confined to `brush-parser`
except the CI change:

| Commit | What it does | Upstream |
|---|---|---|
| `fix(parser): bound the grammar's recursion depth` | Nesting between tokens had no bound, so 5,000 levels of brace groups, `if`, `case`, `[[ ! ]]` and more aborted on a stack overflow. Declines past 32 levels with `ParseError::NestingTooDeep`. | [#1420](https://github.com/reubeno/brush/pull/1420) |
| `Cap CI artifact retention at 7 days` | Keeps this mirror's CI artifacts from filling the org's Actions storage. Mirror only. | never |
| `Let a caller put a deadline on the word grammar` | `word::set_parse_deadline` and `word::parse_deadline_expired`. Bounds the word grammar's remaining superlinear shapes, such as `${x[a[a[...` and unmatched `{a,`, by time, here-document bodies included. Unarmed, the grammar is unchanged. | not yet offered |

Upstream has since fixed the rest of what this mirror used to carry:

- The tokenizer hang on an unterminated here tag, and unbounded `$(...)`
  nesting inside a token: our [#1270](https://github.com/reubeno/brush/pull/1270),
  folded into upstream [#1416](https://github.com/reubeno/brush/pull/1416).
- The two out-of-range numeric panics: our
  [#1271](https://github.com/reubeno/brush/pull/1271), merged.
- The exponential word grammar on unmatched openers inside `$(...)`, which #4
  and #5 here memoized: upstream
  [#1407](https://github.com/reubeno/brush/pull/1407) removed that path, and
  those commits are no longer carried.
- The exponential time of nested `case` clauses with no `;;`, the other half of
  our [#1420](https://github.com/reubeno/brush/pull/1420): upstream
  [#1860](https://github.com/reubeno/brush/pull/1860) gives an item with and
  without a terminator one alternative. It also caches the rules that read
  nested parentheses, subscripts, `$((...))` and extglobs.

The rebuild on `4730fc3` merged with no conflict, and needed two changes that a
textual merge does not show:

- `arithmetic_expression_piece` and `parenthesized_regex_word` read a `(` that
  is never closed as an ordinary token. A `(` that the nesting limit declined
  was read so too, and a run of parentheses just past the limit with one missing
  was accepted. `group_past_the_bound` stops that, and
  `unbalanced_groups_around_the_limit_are_not_accepted` fails without it.
- Upstream's `parse_nested_parens_quickly` nests 40 deep, past
  `MAX_GRAMMAR_NESTING`. Its runs are shortened to stay under the limit.

No new rule needed a deadline check of its own. `substring_offset_text` recurses
once for each `?`, and every step passes through `arithmetic_word_piece`.

The rebuild on `cb5e642` met one upstream change to a rule this set also
edits, and two that need no change here:

- `heredoc_word_piece`: upstream
  [#1730](https://github.com/reubeno/brush/pull/1730) replaces the
  here-document rules with double-quoted text rules shared with prompts and
  nested words. The deadline check moves to their piece rule,
  `quoted_text_piece`, so the grammar's own loop still passes a check.
  `hostile_heredoc_bodies_return_near_the_deadline` covers the path. It
  passes without that check too, because its bodies recurse through the
  parameter rules, which check on their own.
- `brace_expr`: upstream [#1714](https://github.com/reubeno/brush/pull/1714)
  caches it, which makes runs of `{` polynomial. The deadline check stays at
  its entry. Unmatched `{a,` still grows about quadratically, 76 ms at 1,000
  in release.
- Upstream [#1705](https://github.com/reubeno/brush/pull/1705) makes the
  parser's error enums `#[non_exhaustive]`. `NestingTooDeep` is unaffected.

The rebuild on `9435534` met two such changes and kept both sides of each:
`extended_test_expression` (upstream `2d7c912` beside the recursion bound's
counted run of `!`) and `backquoted_char` (upstream
[#1421](https://github.com/reubeno/brush/pull/1421) inside the deadline's
`in_time()` wrapper).

Checked with the comparison below against upstream `4730fc3`, with the deadline
unarmed and armed. The program `Debug` and `word::parse`'s `Debug` are identical
on:

- every script in `brush-shell/tests/cases` (3,739);
- every `[[ ]]` body of up to five tokens from `! -z -n a == =~ && || ( ) ]]`
  (177,155);
- every backquote body of up to six characters from ``\ $ ` a " `` and a space,
  bare and inside double quotes (111,972);
- every here-document body of up to five characters from
  `$ { } ( ) [ " \ - a` and a newline, read alone (177,155);
- what upstream #1860 and #1874 changed: `case` (1,111,110), `for` (597,870),
  runs of parentheses (299,592), `${x...}` (111,110), `$((...))` (66,429) and
  what follows an assignment (111,110), each as every short token sequence.

Around the nesting limit (41,680 inputs, 26 to 39 deep), 36,677 are identical
and this set declines the other 5,003 with `NestingTooDeep`.

## Keeping up with upstream

`main` is the durable ref that ferentin-endpoint pins. It is never rebased or
force-pushed, so every revision the endpoint has ever pinned stays fetchable.

To take a newer upstream, build the new patch set on a branch from upstream
`main`, then land it on `main` as a merge whose tree is that branch's tree:

```sh
git fetch upstream
git checkout -b ferentin/upstream-<sha> upstream/main
# cherry-pick or port each commit in the table above
cargo test -p brush-parser
cargo clippy --workspace --all-targets --all-features -- -D warnings

git checkout -b merge-<sha> origin/main
git merge --no-ff --no-commit -s ours ferentin/upstream-<sha>
git read-tree -u --reset ferentin/upstream-<sha>
git commit
```

Then open a pull request from `merge-<sha>` into `main`.

Look for resolutions a textual merge does not flag. Upstream `8889933` added an
entry point into the `token_parser` grammar, `compound_assignment_value`. It
merged cleanly and then failed to build, because this patch set gives that
grammar a `NestingTracker` parameter. Every new entry point needs a tracker of
its own.

When a commit here lands upstream, drop it on the next update. When upstream
rewrites the code a commit here changes, check whether the problem still
reproduces before porting the commit. The memoization commits were dropped that
way.

## Checking a change to the grammar

Snapshot tests did not catch the two regressions the first version of #1420 had.
A comparison did: parse a large set of inputs with the change and without it, and
compare the full `Debug` output of each result, or its error message, line by
line. Enumerate every short token sequence in the part of the grammar the change
touches, and add every script in `brush-shell/tests/cases`. The #1420 description
lists the sets used.

## Related, not ours

Upstream [#948](https://github.com/reubeno/brush/issues/948) looks related and is
not. It reports the same symptom, a stack overflow abort, but the cause is
runtime recursion through a self-referencing shell function
(`nproc(){ nproc; }` then `echo $(nproc)`), not parse-time nesting.

## License

Upstream is MIT and remains so. `LICENSE` is unmodified. This mirror carries no
additional restriction on the upstream code.
