# Fixer King

**Work in progress** · Zawsze po stronie klienta · Always on the customer's side

Fixer King is a customer-side assistant for support chats. Give it a goal and the facts you have. It should find the relevant procedure, follow up on vague answers and tell you what the company actually confirmed.

### First demo goal

*Where is my parcel?* If support closes the ticket with “ready for pickup” but gives no location, the case stays open. The assistant should ask which pickup point holds this parcel, report the confirmed address or explain what still needs checking.

The first two planned chat targets are InPost and GLS in Poland. The current prototype runs offline with scripted conversations. Live chat resolution remains untested.

### Project card · offline results

We compared a character trigram baseline with [Multilingual E5 Small](https://huggingface.co/intfloat/multilingual-e5-small) on synthetic Polish questions. Both ranked the same candidates. E5 ran on CPU without fine-tuning.

| Validation task | Trigrams | E5 Small |
| --- | ---: | ---: |
| Rank the right procedure first within the carrier's catalog | 6/11 | **10/11** |
| Pick the relevant forum-style post over a misleading one | 0/12 | **1/12** |

**What worked.** E5 found most procedures in a small catalog covering InPost, GLS Polska and Poczta Polska. It confused a request to reschedule delivery with finding a parcel after a missed delivery.

**What failed.** The misleading posts deliberately repeat words from the question while changing its meaning. Both approaches usually fell for them. A missing pickup code and a jammed locker require different actions. Forum posts are leads only. The assistant should check procedural claims against official sources.

**Limits.** These are 12 hand-written validation questions. One has no matching procedure and was excluded from the first row. Neither method has been evaluated for rejecting unsupported requests. The scores measure ranking, not case resolution. The separate test set remains reserved.

**Next experiment.** Compare a second-stage reranker on the same pairs. Check whether it can reject unsupported answers before connecting a live chat.

This public repository tracks progress and aggregate findings. Working datasets, private conversations and prototype code stay outside it.
