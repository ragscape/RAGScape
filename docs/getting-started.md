# Get started on Windows

You can try RAGScape with two fictional reports before choosing any personal files or connecting an email account.

## Install the Preview

1. Visit [Windows downloads on RAGScape.com](https://ragscape.com/download/) to check Preview availability. When the installer is available, download it there and follow the verification instructions on that page.
2. Allow time and disk space for setup to download the local AI model. Model files alone can take several gigabytes. See the [model catalog](../models/README.md) for estimates.
3. Run the installer and review the [license agreement](https://ragscape.com/eula/). For a new installation on one PC, choose **Express Install**. Setup checks your hardware and recommends a model.
4. Complete setup and open **RAGScape Monitor**. You can change models later under **Settings → AI Models → Model Manager**.

## Check your first answer

1. Save the two [Kestrelwood reports](../examples/README.md) in a new, otherwise empty folder.
2. Open **Sources → Add Source → Watched Folder**. Select that folder, include text files, leave **Index existing files now** selected and choose **Activate Source**.
3. In **Files**, check that both reports have finished indexing. Open **Search & Chat**, choose **Search** and use **Docs** for the answer. Leave **Add Web Search** off.
4. Ask *What share of Kestrelwood’s receivables was more than 90 days past due?* Open the citation, then [check the answer and the arithmetic](../examples/README.md#check-the-answer-and-its-source).

## Ask a follow-up

Switch to **Chat** for a conversation. In this separate example, the first question identifies the rocket test. The next question can simply ask about the turbopump speed.

![A conversation in RAGScape about a rocket test. The answer cites the engine test report for a turbopump speed of 30,650 rpm.](../images/test-report-chat.webp)

## If something is missing

| Symptom | First thing to check |
| --- | --- |
| A report is missing from Files | Open **Sources** and check the folder, selected file types and whether existing files were included. |
| The answer comes from an unrelated file | Check the **Scope** bar. Limit the question to the relevant files or folder, then open the citation. |
| The model runs slowly | Open [Model Manager](../models/README.md) and try a smaller model. Compare the same question with the same files. |

For other questions, see the [FAQ](https://ragscape.com/faq/) or [send feedback through RAGScape.com](https://ragscape.com/contact/). If you use **Feedback** in Monitor, remember that diagnostic logs may contain paths, questions or passages from your files. Leave them out if they could expose private information.

[RAGScape.com](https://ragscape.com/) · [All guides](../README.md) · [Connect another source](sources.md)
