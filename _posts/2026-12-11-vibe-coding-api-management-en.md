---
layout: post
title: "Who Will Guard the Guardians? API Management in the Age of Vibe Coding"
date: 2026-12-11
lang: en
published: true
tags: [API Management, Agentic AI, DevSecOps]
description: "API Management helps a company keep control of its AI. Yet AI increasingly writes the APIs and their policies, and equips their governance: the guardian is on its way to being built by what it is meant to guard. Where should the line be drawn between what AI does and what humans decide?"
read_time: 11
---

"Who will guard the guardians?" The question is Juvenal's (*Quis custodiet ipsos custodes?*); it is nineteen centuries old, and it has never resonated as much as it does in the age of AI. Popular culture has given it many faces. In *Terminator 2*, to protect humanity from a machine, another machine is sent. In *Blade Runner*, the man who hunts replicants may be one himself. Between the controller and the controlled, the line blurs.

API Management is exactly there. It has become one of the main means by which a company keeps control of its AI: knowing what is exposed, who uses it, what it costs, and being able to say stop. But what the age of AI demands of it exceeds what a team can handle by hand: APIs by the hundreds, agents calling other agents, an identity to verify on every call, a chain of accountability to preserve end to end. To cope with this scale and complexity, API Management has to industrialize far more than it has so far: automate, standardize, everywhere. And only AI industrializes at that pace. Increasingly, it is AI that writes the contracts, the policies and the tests; it is also AI we turn to for reading traffic that no team can follow any more. It tends to build the system, then to watch over it. The guardian, API Management, is gradually being built, and assisted, by what it is meant to guard: AI.

The paradox is real. But what is the alternative, other than being overwhelmed? Rather than asking whether to rely on AI, it is better to set its limits: what we entrust to it, what humans keep for themselves, and which AI we accept to depend on.

## API Management, more necessary than ever

In the age of *vibe coding*, an API is generated in a few minutes: you describe an intent in natural language, and AI writes the code. Some see in this the end of API Management, when in fact its revolution is just beginning: from the design of an API to its retirement, AI is upending every stage.

It acts at both ends of the chain. Upstream, it writes: with *vibe coding*, APIs very quickly number in the hundreds. Downstream, it consumes: calling a model, reading data, triggering an action through an MCP tool, everything goes through interfaces, to the point that agentic AI confirms the omnipresence of APIs in enterprise architecture.

Within API Management itself, AI is involved at every level. *Vibe coding* does not stop at API development: it also produces their governance, from policies to gateway configuration and deployment pipelines, everything that belongs to API Management proper. In production, finally, classification models monitor the traffic.

But AI at every level does not mean AI in command. Between what it does and what humans decide, between what may be probabilistic and what must remain deterministic, a line has to be drawn.

## Before Git, AI acts

That line already exists in every organization that ships software: it is the Git repository.

Upstream, AI can act. It proposes a contract, generates the code and the policies, writes the tests, runs them, reads the errors, fixes, starts again. This is the territory of *vibe coding*. All of it is probabilistic — two runs will not give the same result twice — and we accept that, because nothing it does at this stage has any effect in production. It works within an isolated perimeter.

We expect an API to be secure, traceable, and able to account for itself: who asked for what, with which rights. These requirements are dealt with at design time: this is *shift left*. The practice has been known for a long time, but it demands painstaking work that, for lack of time, was often skipped. AI removes that obstacle: contract, policies, tests, deployment pipeline, it writes everything, for every API.

What crosses the border, on the other hand, is files: a contract, code, policies, tests. We know who committed them and what has changed since the previous version, and we can always roll back. Above all, everything there remains readable: a human can check what comes in, and audit it if necessary. Code is therefore making a strong comeback, and no-code is changing jobs: it is no longer used to write, but to review, because a diagram reads faster than a thousand generated lines. Hence a simple rule, which settles many debates: the source of truth is the code versioned in Git. The prompt only expresses an intent.

One risk remains: a hundred APIs, a hundred ways of doing things. Avoiding that is the role of *platform engineering*, and AI turns out to be a remarkable standardization tool. The platform's rules are recorded in *skills*, plain text files that the assistant applies at generation time; a catalog, which it consults before creating anything, prevents duplicates. One team's API thus looks like the neighbouring team's without an architect having to check everything.

This platform is self-service. Business teams, who know the need, subscribe to what exists and create what is missing, with no ticket to raise and no expert to wait for. They move fast and autonomously, because everything they find in the catalog — APIs, events, AI models, agents, MCP tools — is already governed. That is what reconciles agility and control. The API Management team, for its part, changes jobs: it no longer builds each API, it builds the platform.

## After Git, release approval does not change

Once the code is in Git, AI no longer acts. What is committed follows the same approval channels as today: same stages, same environments, same validations. Automated pipelines, but not agentic ones — replayable, auditable, producing the same result on every run.

This is less conservatism than risk mitigation. The existing compliance framework remains valid, precisely because the agent neither deploys nor approves. No auditor has to rule on the behaviour of a model: they rule, as before, on an artifact and on the pipeline that took it to production.

One serious objection remains: will this approval process, designed for a human pace, hold up against hundreds of APIs? Not as it stands. It has to be strengthened, and AI contributes to that, provided it stays on the right side of the line. It creates the volume problem; it also provides the means to respond. It can produce at low cost what was never written for lack of time: boundary tests, security tests, load tests. And a generated test, once in Git, is code like any other: it returns the same verdict on every run. AI therefore strengthens the approval process without introducing chance into it.

These tests must still not be a mirror of the code they verify. If the same agent writes both from the same misunderstanding, the tests will pass, and the error with them: a deterministic test is not necessarily a correct one. They must therefore derive from the contract, not from the implementation, be produced by a different agent from the one that coded the API, and remain verifiable like everything else. "It is necessary from the very nature of things that power should be a check to power," wrote Montesquieu. That is the best answer to Juvenal: cross-checks and independent controls rather than a chain of watchers. It holds between AIs too.

## In production, it is no longer the same AI

In production, AI is still there, but its role changes: it no longer acts, it watches. It is not needed everywhere, for that matter. Limiting a rate, checking that a call complies with its contract: classic, deterministic APIM policies do that very well without it. It becomes necessary for what cannot be written in advance: an agent that respects all its quotas but slowly siphons off the customer database, a perfectly compliant request that tries to manipulate a model. The task is no longer to check a rule but to read a behaviour, and at this scale no team does that with the naked eye.

Here we meet the initial paradox again, and the suspicion of *Blade Runner*: if the controller is of the same nature as the controlled, it shares its weaknesses. The whole point is to avoid that confusion, and it is possible: it is not the same AI on both sides of the border. Upstream, generative models, which follow instructions — and are therefore open to manipulation, prone to hallucinations and to context poisoning. Downstream, classification and anomaly-detection models, from classic *machine learning*: they generate nothing, follow no instructions, receive data and return a score. They cannot be turned with a sentence hidden in a piece of data. Less vulnerable, then, but not infallible: a classifier makes mistakes, can be evaded, and drifts.

Above all, it does not decide. Blocking an abnormal request is a matter of milliseconds, with no human involved; but the model only scores, and it is a policy that decides: let through, slow down, block, alert. These policies and their thresholds can be written by an AI; but they are versioned like everything else, and it is a human who approves them. The human also keeps a hand on the switchboard: circuit breakers cut off, on their own, an agent that loops or a budget that runs away, and a *kill switch* stops everything. And when a generative model does step in in production, to explain an alert or suggest a fix, it only suggests: a human decides.

## Being able to change models, and to do without them

It remains to be seen which AI we are talking about. If our defences rest on the model of an American or Chinese vendor, the question of sovereignty raises itself. It is less about the choice of model than about the ability to change it.

That ability has to be built. AI writes in standard formats, commits its files to Git, and acts on the platform only through open interfaces: a command line, an API, a protocol such as MCP. Nothing in the platform then depends on any particular model, and everyone brings their own — *bring your own model* — self-hosted or operated by a European provider. Models come and go; what lasts is the rules, the templates, the *skills*. That is the company's real asset, provided it lives at home, in its own Git, in an open format: if it lives in a vendor's tool, the lock has merely been moved.

The Git border has a second virtue here. Should a vendor cut off access overnight, nothing stops on the API side: what runs in production is code, and it belongs to us. As for the classification models used in production, they are small enough to run on our own infrastructure and to be trained on our own traffic.

The risk lies elsewhere. In prices, first: AI will have its oil shocks. Yesterday, we feared the departure of the colleague who knew everything; tomorrow, we will fear a change in a tool's terms of use. That calls for a contingency plan, thought through beforehand. In the ability to fix, next. The day an API written by an AI that has become unavailable needs an emergency patch, there are only two ways: another model, or by hand. The first requires having tried it before the crisis, because models do not all behave the same way. The second requires that someone can still read and write that code. This skill has to be maintained: reviews are done for real, and from time to time a fix is handled without AI, the way one runs a fire drill.

## AI proposes, humans dispose

To sum up, in four principles:

- **One border, Git.** Before it, AI generates: it is probabilistic, what it produces is not. After it, deterministic code is executed.
- **The right AI in the right place.** Generative where a mistake can be caught, classification where it is costly.
- **The freedom to change models**, and if possible to do without them.
- **A human in command.** They set the rules that machines apply, and can check what comes in.

The paradox itself is not resolved: you cannot keep control of your AI without AI. AI is both what has to be mastered and what makes it possible to do so. Everything depends on the rules set for it, and on who sets them.

Today, that is still a human: AI proposes, humans dispose. But their place has changed. Missile defence has shown this for a long time: when interception is a matter of seconds, nobody presses a button. The machine assesses the threat, a rule of engagement decides, and that rule was set by humans, who keep a hand on the switch. That is the pattern of our gateways. The human has not left the loop; they have moved upstream, from the decision to the rule. Nothing guarantees they will stay there. They will still have to understand the rules they approve. Above all, we will still have to want them there. Their approval slows everything down, and it costs money. Juvenal asked who would guard the guardians. Our age asks a more prosaic question: how much longer will we agree to pay them?
