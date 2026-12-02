# Business summary: Home Credit scoring v1

The model ranks applicants from riskiest to safest by their predicted chance of payment difficulties. Changing the cut-off changes how many we approve. For example, approving only applicants below a 10% predicted risk would approve about 72% of applicants, and about 4.9% of them would run into trouble, compared with 8.07% if we approved everyone.

A tighter cut-off is safer but has an opportunity cost: we turn away more good applicants. A looser one approves more but lets in more risk.

| Cut-off (predicted risk below) | Approved | Bad rate among approved |
|---|---|---|
| 5% | 39.7% | 3.1% |
| 8% | 62.2% | 4.2% |
| 10% | 72.2% | 4.9% |
| 15% | 86.7% | 6.1% |
| 20% | 94.2% | 7.0% |

Approving everyone gives an 8.07% bad rate. Scorecard results on the validation set.

**How it could be used:** pick the cut-off that suits the risk appetite, and send borderline applicants for manual review.

**What this doesn't say:** no profit or loss figures. The data flags early lateness, not actual losses. To choose the best cut-off in money terms we'd need the loss per bad loan and the margin per good loan.