# Try RAGScape with two fictional reports

Kestrelwood has unpaid customer invoices and unpaid supplier bills. This example checks whether RAGScape picks the right report and calculates the overdue share.

## Run the example

1. Save [Kestrelwood receivables](Kestrelwood-Receivables.txt) and [Kestrelwood payables](Kestrelwood-Payables.txt) as plain text files. On GitHub, open each file and select **Download raw file**.
2. Add just the two text files to RAGScape. Leave this guide out of the index because it contains the answer.
3. Once both files are indexed, ask this question with both reports in scope.

> What share of Kestrelwood's receivables was more than 90 days past due?

## Check the answer and its source

The expected answer is **4.4%** to one decimal place. Open the citation and look for the following rows in [Kestrelwood-Receivables.txt](Kestrelwood-Receivables.txt).

| Row | Amount |
| --- | ---: |
| More than 90 days past due | $5,960.00 |
| Total accounts receivable | $136,113.61 |

Divide the overdue amount by total receivables and multiply by 100. The result is about 4.38%, which rounds to **4.4%**.

If the answer is **0%**, check whether it cites the payables report. That report measures what Kestrelwood owes its suppliers.

These simplified, synthetic reports illustrate a single question from the [full comparison on RAGScape.com](https://ragscape.com/compare/). They do not reproduce the full benchmark.

[RAGScape.com](https://ragscape.com/) · [Windows downloads](https://ragscape.com/download/) · [Send feedback](https://ragscape.com/contact/) · [All guides](../README.md)
