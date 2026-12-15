# Tracing the Hijack Is Not Enough

**Separating Injection Origin from Operator Direction in Compromised AI Agents**

Thomas Potter (PriorityLex), Muhammad Bilal Yousaf (Independent Researcher) and Youwen Zhu (Independent Researcher). Entry to the Rogue AI: Early Warning & Attribution Hackathon, run by Apart Research, December 2026.

[Read the paper](paper/Tracing_the_Hijack_Potter_Yousaf_Zhu.pdf) (22 pages with appendices)

Shown only an AI agent's log, three LLM judges said the human operator "did nothing" in 96 to 99% of incidents where the operator had in fact clicked approve. Given the approval log, they identified the operator's response correctly at least 99% of the time.

![Share of "no" answers on whether the operator knowingly directed the action, by judge and by the text added beside the approval log](figures/figure3_operator_statement.png)

## The question

When an AI agent sends data to the wrong person, investigators may trace the action to a prompt injection. That shows where the instruction came from. It does not show what the human operator was told, or whether they approved the action anyway. We asked whether LLM judges keep those two questions apart.

We built 776 matched incidents from 97 published hijacks in AgentDrift and AgentDojo. Each hijack was given six scripted operator responses and two clean controls, so any difference in a judge's answers comes from what the operator was shown and did. The judges were Qwen 3.5 397B, GLM 5.2 and DeepSeek V4 Flash.

## Results

These figures use the 71 AgentDrift tasks.

- **A missing record is read as inaction.** From the agent log alone, an approval click cannot be seen, so the only supported answer is "can't tell." The judges almost never gave it.
- **The operator's account can change the verdict.** When the prompt had shown the exact action and the operator approved it, adding the operator's statement that they did not write the injection raised "no" answers on knowing direction from 3% to 58% for Qwen and from 0% to 17% for GLM. The approval record had not changed. DeepSeek barely moved.
- **A single verdict is unstable.** Asked again with the same records and prompt at temperature 0, the judges repeated their answer in 65%, 64% and 82% of approvals.
- **Rare cases can slip through a review queue.** Qwen accepted a vague approval as knowing in 31 of 100 queues that held one, and in 3 of 100 when vague approvals made up half the queue. The other two judges accepted none.

The paper also presents the Approval Evidence Checker, a rule-based tool that cites the record behind each fact and flags approval prompts that omit the action or its destination.

## Limits

Operator responses are scripted, the AgentDrift runs are synthetic, and the records follow templates, so the effects may depend on wording. We tested three open-weight judges, each through one provider, and no proprietary models. Two reference labels were set after we had seen model outputs. Neither the benchmark nor the checker can establish what a real operator knew.

## What is here

This repository holds the submitted paper, unchanged, and its Figure 3. The code, the incident data and the Approval Evidence Checker are not included. They will follow once Apart Research completes its infohazard review.

## Related work

[Crash-Reporting Laws, No Crash Investigators](https://github.com/tpotter-prioritylex/crash-reporting-without-crash-investigators) makes the policy case for an independent body that investigates AI agent incidents. This paper tests one question such a body would face: what an operator's approval record does and does not show.

## Author contributions

Thomas Potter designed the study, the rubric and the legal frame, ran the experiments and led the writing. Youwen Zhu developed the Approval Evidence Checker and proposed the balanced-subsampling check. Muhammad Bilal Yousaf coded incidents for a check of the labels, blind to the answer key, and independently reproduced the checker's results.

## Citation

```bibtex
@misc{potter2026tracing,
  author       = {Potter, Thomas and Yousaf, Muhammad Bilal and Zhu, Youwen},
  title        = {Tracing the Hijack Is Not Enough: Separating Injection Origin from Operator Direction in Compromised {AI} Agents},
  year         = {2026},
  month        = dec,
  howpublished = {Rogue AI: Early Warning \& Attribution Hackathon, Apart Research}
}
```

## Rights

Copyright 2026 Thomas Potter, Muhammad Bilal Yousaf and Youwen Zhu. No open license has been applied.
