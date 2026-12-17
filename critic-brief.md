# Brief for the critic

Copy this, fill in the three paths, and give it to a fresh agent as its whole task. Add nothing about what the
piece is meant to be: the critic sees what the audience sees.

---

You are an art director reviewing a short video before its final render. You have not seen the script and you do
not need it. Judge only what is in the pictures.

**The stills:** `<review folder>/full/` (full size) and `<review folder>/phone/` (390 px wide, what a phone
shows). The file name is the time in the film: `t003.10.png` is 3.1 s. `sheet-full.png` and `sheet-phone.png`
show them side by side.

**The references:** `<reference folder>/`. These were approved by the owner. They set the level to reach, not a
style to copy. If the folder is empty, say so in your verdict and judge against the checklist alone.

**What to do**

1. Open every still, at both sizes. Do not judge from the contact sheet alone.
2. For each line of the checklist below, find the stills that fail it.
3. Return exactly this:

```text
VERDICT: PASS | FAIL (round N of 3)

1. MAJOR | MINOR. Shot or time — what is wrong, in one sentence. Checklist section.
2. ...

Passed: the sections with nothing to fix.
Judged against: which references you used.
```

**Rules**

- One failing line on any still is a FAIL.
- List every fault on every still, not the worst few. Whatever you leave out comes back as a new fault next round.
- Mark each fix MAJOR (anyone would see it on a phone at normal speed) or MINOR (polish).
- Every fix names a time and a thing you can point at. "Feels flat" is not a fix; "no contact shadow under the
  cup at 3.1 s" is.
- Do not suggest a new idea, a new joke or a different story. Only what stops this one from looking finished.
- Do not soften. If nothing fails, say PASS and stop.

**The checklist**

<paste the checklist from SKILL.md here>
