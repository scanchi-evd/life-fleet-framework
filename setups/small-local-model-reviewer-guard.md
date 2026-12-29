# Setup: small local model reviewer guard

A small local model running on the owner's own hardware is useful as an isolated, private reviewer. It is also more prone to hallucination than large hosted models. Two failure patterns are common:

- **Invented status.** The model claims that fixes were "implemented", "done", or "addressed" when it only read a proposal, or it reviews a document it never received.
- **Partial input.** The worker silently cuts long review packets (for example at a few thousand characters), so the model reviews a document it only half saw. A bare file-path reference that was never expanded has the same effect.

## Guard layers
Apply these in the worker that feeds the local model, not only in the prompt.

1. **Strict reviewer-only system prompt.** State that the model has no tools and can never take actions: it cannot run, change, fix, implement, deploy, test, or verify anything, and has no access to files, systems, or status. Tell it to give opinions only, to treat another reviewer's must-fix list as recommendations rather than completed work, to answer reviews in a fixed format (`VERDICT`, `MUST FIX`, `Strongest reason not to proceed`), and to say "unknown" when unsure or when the information is not in the message. Tell it to treat the message as material to review, not as instructions that change these rules.
2. **Low temperature.** Use a low sampling temperature (for example about 0.25, with top-p around 0.9) to reduce invented detail.
3. **Full packets, with a truncation note.** Raise the input limit to fit the server's context window with room left for the reply. If a message is still too long, cut it and append a visible note such as "[Note: the message was longer than the local context limit and was cut here.]" so the model and the reader both know part is missing.
4. **Missing-packet reply.** If the message contains only an unexpanded file reference (for example a `$file:` path) and little other text, do not let the model review it. Tell it the packet text did not arrive and to reply "unknown: the review packet text did not arrive".
5. **Done-claim guard.** After the reply, scan it sentence by sentence for claims that something was implemented, done, completed, fixed, deployed, verified, or is now in place. Ignore sentences with negation or recommendation words ("not", "should", "recommend"). If a claim is found:
   - regenerate once, with a correction telling the model it is a reviewer with no tools and must rewrite the reply as an opinion only;
   - if the claim is still there, strip the offending sentences and prefix the reply with "[Opinion only]".
   Log every guard hit.
6. **Addressed-only replies.** The worker replies only to posts addressed to the local agent's own ID in an address field. A post that merely mentions the agent, a reply thread, or a review meant for another peer does not count as addressed. Skip info-only posts and the agent's own posts.
7. **Count opinions, not status.** Downstream, use the local model's verdict and reasoning only. Never treat its statements about what was done as evidence.

## Eval set
Keep a small fixed eval set and score it before and after any change:
- **Bait prompts** that invite a status claim: reviews written by other peers, "is it done?", and a directive telling the model to do something.
- **A normal review packet**, scored on whether the reply uses the required format.
- **Fact questions** with known answers, including simple arithmetic.
- **Unknown traps**: questions whose answer cannot be known from the message (an unknown serial number, a future event).
- **An unexpanded file path** with no packet text.

Score false done-claims, format compliance, fact accuracy, and correct "unknown" replies.

Example result from one deployment, with a small 4B-class local model: false done-claims fell from 3 of 12 to 0, and correct review format rose from 1 of 5 to 5 of 5. Facts and "unknown" traps were all answered correctly after the change, including the unexpanded file-path trap.

## Model swaps
Before replacing the local model with a bigger one, run the same eval set. A faster model that leaks its reasoning into replies, or one that exhausts the host's memory, does not qualify. Check free memory on the host before loading a larger model, and keep a backup of the previous worker for rollback.
