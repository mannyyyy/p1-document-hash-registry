# Security notes: Document Hash Registry

> Complete after the contract and tests are written. For each threat: explain it in your own words, say whether it applies, and show how your code or tests deal with it.

## Threats to analyse

| Threat | Does it apply? | Explanation | Mitigation or accepted risk | Test that proves it |
| --- | --- | --- | --- | --- |
| Front-running: someone sees your hash in the public mempool and registers it first | | | | |
| Privacy: what if someone registers a hash of a short or guessable document? | | | | |
| Personal data placed on-chain | | | | |
| Accuracy of `block.timestamp` | | | | |
| Denial of service through a very large batch | | | | |

## Static analysis

| Tool | Version | Findings | How each was resolved |
| --- | --- | --- | --- |
| Slither | | | |
| Aderyn | | | |

## Residual risks

*What risks remain that this design accepts, and why that is acceptable for this use case.*
