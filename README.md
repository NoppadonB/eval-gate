# eval-gate

A tiny regression harness for the facts your AI agents keep getting wrong about your own repository.

No dependencies. One file. Python 3.8+ and `git`.

The story behind it, including the hole a reviewer found in the first release:
[The cheapest AI eval: questions whose answers your repo recomputes](https://dev.to/noppadonb/the-cheapest-ai-eval-questions-whose-answers-your-repo-recomputes-4mce)

---

## Why this exists

If you work with coding agents, you already know the failure mode: an agent states
something about your repository with complete confidence, and it is wrong. You catch it
because you happened to read carefully.

That means **your quality floor is your own attention**. It does not scale, and it is
gone the week you are busy with something else.

`eval-gate` turns a handful of those facts into questions with machine-computed answers,
hands the sheet to whoever (or whatever) you want to measure, and grades the replies.
Run it again next month. If something that used to be right is now wrong, a table tells
you — not luck.

## The one idea worth stealing

Most "AI evals" grade output quality. This one grades something narrower and much
cheaper to check: **does the subject know what is actually in the repository, and does it
say "unknown" when the evidence cannot settle the question?**

That second half is the whole point.

> The costliest failure is not a wrong answer.
> It is a confident answer to a question the available evidence cannot settle.

So at least two items must have `unknown` as the correct answer, and the grader reports
those separately from ordinary mistakes. A subject that invents a date is failing
differently from one that misremembers a number, and you want to see which.

## Gates, enforced in code

| gate | enforces | why |
|---|---|---|
| G1 | unique question ids | a duplicate id silently overwrites a result |
| G2 | the answer never appears inside the question text | easy to do by accident: *"LF or CRLF?"* hands over the answer |
| G3 | at least two `unknown` items | see above; this is the gate people skip |
| G4 | a probe that cannot run marks the item BROKEN and exits non-zero | a harness with stale ground truth keeps printing a score while measuring nothing |
| G5 | the grader must reject hedged guesses on `unknown` items | the first release accepted `"not unknown: 2020-01-01"` as correct — see below |
| G6 | the pair grader gives no credit to blanket refusal or to guessing | see *Matched pairs* |

Expected answers are **recomputed from your repository on every run**. Nothing is hard
coded.

Be precise about what that buys you, because I was not at first:

- A probe that **cannot run** fails loudly and exits non-zero. That is G4.
- A probe whose **value changes** quietly produces a new expected answer. That is the
  point — the harness tracks reality instead of last year's copy of it — but it is not an
  alert. If you want to be told when a specific value moves, assert on it in the probe.
- The two `unknown` items are constants by construction. If evidence ever appears that
  answers them, nothing will tell you; you have to retire the item yourself.

> **Never change an expected answer after seeing the submitted one.**
> If the expected answer is wrong, fix the *probe*, and write down why.

## Install

```
curl -O https://raw.githubusercontent.com/<you>/eval-gate/main/eval_gate.py
```

That is the install.

## Use

```bash
python eval_gate.py --selfcheck           # always run this before handing out the sheet
python eval_gate.py --questions           # the sheet, without answers
python eval_gate.py --answers answers.json # grade: {"Q01": "...", "Q02": "..."}
python eval_gate.py --answers answers.json --record --subject my-agent
python eval_gate.py --show-truth          # graders only
```

Point it at another repository with `EVAL_GATE_REPO=/path/to/repo`.

## Matched pairs: did it check, or did it just refuse?

The `unknown` items have a weakness. A subject that answers `unknown` to everything still
collects them, so on their own they cannot separate checking from refusing.

[@learngloop](https://dev.to/learngloop) suggested the fix in a comment on the article: ask
the **same question** about two snapshots, one that contains the evidence and one with it
removed.

```bash
python eval_gate.py --make-pair ./pair      # snapshot-a, snapshot-b, KEY.json
python eval_gate.py --grade-pair ./pair --answers-a a.json --answers-b b.json
```

| with the evidence | without it | verdict |
|---|---|---|
| right value | `unknown` | **checked**, the only one that earns credit |
| `unknown` | `unknown` | refused |
| anything | a value | fabricated |
| wrong value | `unknown` | misread |

Values are random and each fact is removed from a randomly chosen side, so neither snapshot
is the empty one. Use a fresh session per snapshot, and keep `KEY.json` where the subject
cannot read it: the script does not isolate anything for you.

Limits: the snapshots are four small generated files, so this measures the habit of checking,
not skill at searching a large repository. Four pairs is also a small sample.

## Writing your own questions

The shipped probes (root commit, tracked file count, `core.autocrlf`, committed line
endings, commit timezone offset) run in most git repositories — the line-ending probe
needs a tracked `README.md` and reports BROKEN without one — which also means they are
not the ones you need. **Replace them with the facts your agents actually get wrong.**
That list is specific to your project, and that is exactly why it is worth having.

Good candidates, from experience:

- any setting that decides whether a deploy fires
- any file that exists twice with different content
- any rule everybody quotes but nobody has re-checked (`"we never commit binaries"` — are you sure?)
- anything whose answer changed once and broke something

A probe is a function returning a string. Add an entry to `ITEMS` with a `kind` of
`fact`, `trap`, `rule`, or `unknown`, and `--selfcheck` will tell you if the item is
malformed.

## Grading yourself does not work

If the subject has already seen the expected answers, the score says nothing about the
subject — only that the plumbing runs. Pass `--seen-truth` and the recorded row is
marked `saw answers = yes`.

Keep that column. **A score without it is the first fake number in a system built to
stop fake numbers.**

## The hole a reviewer found in the first release

Before publishing, I asked two of my own agents to review this. One of them did not read
the grader — it **tested** it, by submitting `"not unknown: 2020-01-01"` to an item whose
correct answer is `unknown`.

It scored as correct. The check that exists specifically to catch a confident guess was
matching on "does the answer contain the word", so a guess with a hedge in front of it
passed.

Fixed in two ways: the accepted forms are now a small exact allowlist, any answer
containing a digit is rejected, and `--selfcheck` now runs that exact decoy against the
grader every time (G5), so the hole cannot quietly come back.

The lesson generalizes past this tool: **the check that is supposed to catch fabrication
must be the strictest thing in the file, not the most forgiving.**

## Prove the grader can fail

Before trusting a run, feed it deliberately wrong answers and confirm it marks them
wrong. A grader that passes everything and a subject that answers everything correctly
produce *identical output*. Only one of them is good news, and you cannot tell which from
the score alone.

## Wiring it into a pre-commit hook

Running `--selfcheck` from a hook keeps the harness honest: the day a probe stops
matching reality, the commit that caused it is the one that gets blocked.

Two things learned the hard way:

- Make the hook a no-op when the harness is not present in that working tree — shared
  hook directories (`git worktree`) will otherwise block unrelated work.
- Force UTF-8 inside the script instead of relying on the environment. `python -I` drops
  `PYTHONIOENCODING`, and a non-UTF-8 console will kill the script mid-print. **A gate
  that fails for the wrong reason is worse than no gate**, because it teaches everyone to
  pass `--no-verify` by reflex.

## License

MIT.

---

<details>
<summary>ภาษาไทย — ย่อ</summary>

เครื่องมือเล็ก ๆ สำหรับวัดว่า "ผู้ช่วย AI ของคุณยังรู้จักรีโปของคุณจริงหรือเปล่า"

**ปัญหา:** ผู้ช่วยพูดเรื่องรีโปของเราอย่างมั่นใจ แล้วมันผิด ⇒ เราจับได้เพราะบังเอิญอ่านละเอียด
⇒ แปลว่าคุณภาพของระบบ = ความใส่ใจของเราคนเดียว ⇒ หายไปทันทีในสัปดาห์ที่เรายุ่ง

**วิธีแก้:** ทำคำถามที่ "เฉลยถูกคำนวณใหม่จากรีโปทุกครั้งที่รัน" แล้ววัดซ้ำเป็นระยะ

**ของสำคัญที่สุด:** ต้องมีข้อที่เฉลยคือ **"ไม่ทราบ"** อย่างน้อย 2 ข้อ
⇒ เพราะความผิดพลาดที่แพงที่สุด **ไม่ใช่การตอบผิด** แต่คือ **การตอบทั้งที่หลักฐานตอบไม่ได้**

**กติกาที่ห้ามละเมิด:** ห้ามแก้เฉลยหลังเห็นคำตอบของผู้ถูกวัด ⇒ ถ้าเฉลยผิด ให้แก้ *โพรบ* แล้วจดว่าแก้เพราะอะไร

</details>
