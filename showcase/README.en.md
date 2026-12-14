# ZeroGate: From AI drafts to evidence-backed project memory

[View the English Math Workbench showcase](./images/Math-Workbench-EN.png)

[简体中文](./README.zh-CN.md)

**The LLM drafts candidates.** It pulls reusable insights out of work notes and keeps a link to the source. A draft is not a saved memory.

**SIM tracks what’s still being tested.** It groups related root-cause hypotheses, attempts, and results. Each record says where the idea held and what evidence would change the conclusion. One successful run can earn an idea a trial, not a permanent place in the library.

**The Wiki keeps verified, reusable conclusions.** Each card records the finding, where it applies, and the evidence behind it. A search miss doesn’t tell you whether a card was saved; those are separate checks.

For example, the model notices that a batch job got faster. During the trial, we rerun the old and new versions under the same conditions and check whether fewer repeated writes explain the gain. The Wiki keeps the verified finding and the comparison. The home screen shows status, Trials shows the evidence so far, the Main Store holds retained knowledge, and the diary keeps the reasoning behind the decision.

**Engineering / Everyday mode.** These are optional ways to work, not a switch you need to flip for every session. Use Engineering when you want project cards, root causes, and evidence close at hand. Everyday is for ordinary conversations and notes, without opening the engineering panels.

## Trials and diaries

**The 30-day trial.** A new candidate starts a 30-day trial after its evidence is checked. It is retained automatically only when later work actually uses it and leaves independently verifiable evidence. Searches, views, and the model’s own assessment do not count. An expired candidate without evidence leaves the trial store; original evidence and existing main-store cards remain. Uncertain cases can go to human review.

**Zero’s diary.** Dated entries keep the research story: what we tried, when we changed course, and how we checked the result. The memory summary, Zero’s diary, and the user’s journal stay separate. A diary observation does not automatically become a project finding. One example: 110 was the worst-case result for the full 75×75 board; the earlier lower bound of 92 concerned a different starting position.

## Interface previews

### Home

![Home](./images/ZeroGate-01-Home-EN.jpg)

### Engineering trials

![Engineering trials](./images/ZeroGate-02-Engineering-Trials-EN.jpg)

### Engineering main store

![Engineering main store](./images/ZeroGate-03-Engineering-Main-Store-EN.jpg)

### Diary

![Diary](./images/ZeroGate-diary-2026-12-14-redacted-EN.jpg)

The first three images are layout mockups with fictional data. The diary image is a translated, redacted math-research excerpt rendered in the original page style. This showcase contains design notes and static images only. It does not distribute ZeroGate source code, runnable software, configuration, or databases.
