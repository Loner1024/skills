---
name: why
description: |
  Load when the user asks why code is shaped the way it is: "why does X work this way", "why did we
  pick Y", a regression or postmortem whose cause is historical, or a threshold whose origin needs
  evidence. It answers from the record behind the code: the commits and PR discussions that
  introduced the target and each later change, plus other sources when that trail is thin. Cites
  what the authors wrote, marks inferences as inferences, and names what the record does not answer.
  Also load when the user says 为什么这么写 / 这段代码的来历 / 为什么选这个方案 / 设计动因 /
  历史原因 / 这个阈值怎么来的.
  Not for runtime behavior (how) or for finding what a change breaks (blast-radius).
---

# Why

Answer from the record, not the code: read the commits and PR discussions that introduced the target and each later change, and other sources if the trail is thin. Cite what the authors wrote, mark your own inferences as inferences, and say what the record does not answer.
