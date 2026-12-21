# Optimizing a bank loan portfolio

A four-borrower loan decision that shows why the highest-profit borrower is not always part of the best loan book.

**Takeaway:** picking borrowers one by one by highest expected profit can miss the best answer. The best loan book maximizes total expected profit across the whole portfolio under the loan cap and the expected-loss cap together.

## Scenario

You have $40,000 to lend to four borrowers. Each asks for a one-year loan at a different interest rate. Choose any number of borrowers to fund.

| Borrower | Business | Asks | Expected profit | Expected loss |
|---|---|---|---|---|
| A | Delivery startup | $22,000 | $3,700 | $1,000 |
| B | Coffee shop | $16,000 | $3,400 | $700 |
| C | Grocery store | $10,000 | $1,700 | $420 |
| D | Tailor shop | $5,000 | $950 | $100 |

Rules:
- Total loans at or under $40,000.
- Total expected loss at or under $1,500.
- Maximize expected profit.

## Answer

- A+C is the best pair that includes A: $32,000 lent, $5,400 expected profit, $1,420 expected loss.
- A+B fits the loan cap ($38,000) but breaks the loss cap at $1,700.
- A+C+D stays under the loan cap ($37,000) but breaks the loss cap at $1,520.
- B+C+D is optimal: $31,000 lent, $6,050 expected profit, $1,220 expected loss. It earns $650 more than A+C while lending $1,000 less, and leaves $9,000 unused.

## Files

- `question-card.html`: landscape 1350x1080 hook image with the scenario, rules, and question only.
- `question-card.png`: rendered card. The image carries no answer.
- `caption.md`: the post caption with the answer and hashtags.

## Render the card

From this folder:

```bash
google-chrome --headless --disable-gpu --no-sandbox --hide-scrollbars \
  --screenshot=question-card.png --window-size=1350,1080 \
  "file://$PWD/question-card.html"
```

Expected output: `question-card.png`, 1350x1080.

**Status:** post scheduled for publishing.
