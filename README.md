# Multi-agent collaboration patterns

This repository reserves a place to compare how several agents might divide a task. It currently contains this note and the [MIT license](LICENSE). There is no agent runtime, prompt collection, benchmark or package to install.

## A question for a first comparison

Imagine two people reviewing a revision to a shared document. One person checks citations and the other edits for clarity. What happens when a claim is rewritten after its citation was checked?

Two possible arrangements are worth distinguishing.

- In a **handoff**, the writer completes a draft and the reviewer checks the final wording. The checks happen in order.
- In a **parallel review**, both reviewers read the same draft. A final editor has to reconcile conflicting changes and decide which claims need another citation check.

This is a design example. Neither arrangement has been implemented or measured here.

A useful first contribution would include a small source document, the exact work assigned to each role, the messages exchanged and the final revision. Keeping the same document and acceptance criteria across arrangements would make it possible to compare errors and coordination costs.
