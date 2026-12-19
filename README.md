# eval-gate

A tiny regression harness for the facts your AI agents keep getting wrong about your own repository.

No dependencies. One file. Python 3.8+ and `git`.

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

## Four gates, enforced in code

| gate | enforces | why |
|---|---|---|
| G1 | unique question ids | a duplicate id silently overwrites a result |
| G2 | the answer never appears inside the question text | easy to do by accident: *"LF or CRLF?"* hands over the answer |
| G3 | at least two `unknown` items | see above; this is the gate people skip |
| G4 | a probe that cannot run marks the item BROKEN and exits non-zero | a harness with stale ground truth keeps printing a score while measuring nothing |

Expected answers are **recomputed from your repository on every run**. Nothing is hard
coded. When the repository changes, either the answer changes with it or the probe fails
loudly.

> **Never change an expected answer after seeing the submitted one.**
> If the expected answer is wrong, fix the *probe*, and write down why.

## Install

```
curl -O https://raw.githubusercontent.com/NoppadonB/eval-gate/main/eval_gate.py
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

## Writing your own questions

The shipped probes (root commit, tracked file count, `core.autocrlf`, committed line
endings, commit timezone offset) work in any git repository, which also means they are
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
