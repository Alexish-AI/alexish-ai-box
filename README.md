# Alexish AI Box

**English** · [Русский](README.ru.md)  |  [Alexish AI](https://github.com/Alexish-AI)

A question answering system that retrieves passages from internal documents for a language model to use (RAG). The company hosts the documents, search index and model on its own server.

**Status** · Lab prototype for testing answers against source documents.

## One letter changes the answer

A supplier has two specification sheets for LED modules used in signs. A sales rep wants to include the warranty period in a quote.

> “How long is the warranty on the L12S module?”

| Source | What the document says |
| --- | --- |
| L12 data sheet, section 4 | The warranty lasts 36 months. |
| L12S data sheet, section 4 | Lists replacement conditions. No warranty period is given. |

**Expected answer**

> “The L12S data sheet gives no warranty period. Section 4 of the L12 data sheet specifies 36 months for that model. Ask the supplier for the warranty terms for the L12S.”

## What I test

A search engine can correctly retrieve both data sheets. The harder problem is deciding which passage actually supports the answer. This test changes just one letter in the question.

For the L12, the system should give the warranty period and cite the section. For the L12S, it should explain which information is missing.

## Feedback and contact

[Discussions](https://github.com/Alexish-AI/alexish-ai-box/discussions) · [Ask a question](https://github.com/Alexish-AI/alexish-ai-box/discussions/new?category=q-a) · [Suggest an idea](https://github.com/Alexish-AI/alexish-ai-box/discussions/new?category=ideas) · [Report a bug](https://github.com/Alexish-AI/alexish-ai-box/issues/new)

For private inquiries and business proposals, email [contact@alexish.ru](mailto:contact@alexish.ru).

---

*The documents and model numbers are fictional. This example describes a test case. The repository contains no source code or installation package.*
