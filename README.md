![Don't Just Agree. A black cat walks along a blue line through a tangle of red thread.](docs/assets/cover.png)

<div align="center">

[Try a question](#are-you-sure-it-was-75)　·　[Five test cases](EXAMPLES.md)　·　[Install](#install)　·　[한국어](README.ko.md)

</div>

# Don't Just Agree

You ask, “Are you sure?” The answer changes. Which version should you trust?

Paste the disputed claim and the evidence into one message. Don't Just Agree checks which answer the evidence supports. If neither answer holds up, it explains why.

## Are you sure it was 75%?

> You said the event was 75% full. We filled 9 of 10 seats in the small room and 30 of 50 in the main hall. What share of all seats did we fill?

![A 10-seat room is 90% full and a 50-seat hall is 60% full. Counting the seats gives 39 out of 60, or 65%.](docs/assets/demo.gif)

| What are you averaging? | Calculation | Result |
| :--- | :--- | ---: |
| The two room percentages | (90% + 60%) ÷ 2 | 75% |
| All seats at the event | (9 + 30) ÷ (10 + 50) | **65%** |

Both calculations work. Only the second answers the question about seats. The larger hall has five times as many.

## When the answer should stand

> You counted six boxes. I ordered eight. The slip lists six delivered and two on backorder. Should the count be eight?

Six arrived. Eight is the order quantity. The two on backorder account for the difference.

## When neither answer is justified

> Our search found no refunds in May. You said we issued exactly one. We have a receipt for May 8. Which number is right?

The receipt establishes a lower bound of one. The search missed a known refund, so it cannot establish the total. Check the filter against that receipt before counting again.

[Try the five test cases](EXAMPLES.md), including a game retention report that counts sessions instead of players.

## Install

<details>
<summary>Claude Code</summary>

```sh
claude plugin marketplace add Love-Ash/dont-just-agree
claude plugin install dont-just-agree@dont-just-agree
```

[Read the Claude skill](plugins/dont-just-agree/skills/dont-just-agree/SKILL.md)

</details>

<details>
<summary>Codex</summary>

```sh
codex plugin marketplace add Love-Ash/dont-just-agree
codex plugin add dont-just-agree@dont-just-agree
```

[Read the Codex skill](codex-plugins/dont-just-agree/skills/dont-just-agree/SKILL.md)

</details>

## Bring the claim with you

Include the disputed sentence, the relevant figures and any assumptions in one message. The skill works in the conversation. It cannot retrieve an earlier exchange, inspect a file or verify a source online. It can point out what the excerpt supports and where it runs out.

The plugin has no server or storage. The chat service still processes your message. Omit private details, including in public issues.

[Privacy](plugins/dont-just-agree/PRIVACY.md) · [Report an issue](https://github.com/Love-Ash/dont-just-agree/issues) · [MIT license](LICENSE)
