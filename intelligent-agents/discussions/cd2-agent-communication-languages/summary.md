# Key points: Collaborative Discussion 2 — Agent Communication Languages

Notes for Igor, not assessed text. Written 29 November 2026 from the Moodle threads. Classmates are named by first name only. Their posts are paraphrased, not copied.

**Question.** What are the advantages and disadvantages of an agent communication language such as KQML, compared with method invocation in Python or Java? (Units 5–7.)

**Forum:** [Collaborative Discussion 2](https://www.my-course.co.uk/mod/forum/view.php?id=1434004)  
**Igor's thread:** [d=403104](https://www.my-course.co.uk/mod/forum/discuss.php?d=403104)

## Igor's main arguments

In the [initial post](initial-post.md) (22 Nov), the difference between KQML and a method call is semantics, not mechanism: both can deliver a request (modern agent protocols often run on RPC), but a method call obliges the receiver, whereas a KQML message is a request the receiver may decline. Wooldridge's line is the hook: "Objects do it for free; agents do it because they want to."

Three advantages: intent is explicit (speech-act performatives such as tell, ask-if, achieve); content is decoupled from the message (a separate content language, a named ontology, facilitator routing), so agents from different teams can interoperate (Finin et al., 1994); and dialogue can preserve autonomy and privacy — Payne and Tamma (2014) had agents reach about 95% of the optimal alignment while disclosing on average only 16.76% of their correspondences.

Three disadvantages: KQML never had agreed formal semantics, which is why FIPA ACL largely superseded it; Singh (1998) goes further and would read messages as social commitments rather than mental states. Guarantees are weaker — a tell does not secure belief (Austin). And an ACL adds interpretation cost (parse, map to an ontology, decide whether to comply) on top of ordinary remote-invocation cost.

KQML itself, Igor argued, is of limited practical relevance now. A2A (v1.0) handles transport and discovery more practically and keeps refusal (a REJECTED task state) but has no typed performatives, so the receiving model must infer intent. LLMs may sidestep much of the ontology problem by reading terms in context, at a cost in precision: a misunderstanding can look like a plausible wrong answer. The working conclusion: method invocation belongs inside an agent; an agent protocol (today A2A rather than KQML) belongs between agents, with the boundary of autonomy deciding which applies.

In the [peer response to Mark](peer-response-mark.md) (29 Nov), Igor added three points to a thread that had already covered FIPA ACL and open vs closed systems: (1) the cost of alignment rounds can be cut by Payne and Tamma's threshold and by storing an agreed alignment for reuse; (2) "agreement without disclosure" is really limited disclosure, and the 16.76% revealed could itself be sensitive, so each bank's agent needs a hard rule about what it may never reveal; (3) a method's name and parameters are public, but what it does and knows need not be — the real difference is the dialogue (assert, accept, reject), not how the messages travel. Those moves could even be sent as method calls.

In the [peer response to Mariam](peer-response-mariam.md) (29 Nov), he agreed that a small message set is often enough, then offered a fix for each of her three disadvantages: add a refuse message so "would not" is not sent as an error (KQML's sorry; FIPA's refuse / failure / not-understood); name the vocabulary on each message and use not-understood, or negotiate mappings (Payne and Tamma, 2014); and use messages only where an agent must be free to decide — inside an agent, method calls stay cheaper and easier to test. A small set still needs agreed semantics.

## Points raised in reply

- **Mariam** (24 Nov, on the initial post): agreed that the real difference is who decides, and that method calls belong inside an agent and a small set of clear message types between agents. She picked up the A2A/LLM risk that a misunderstanding appears as a plausible wrong answer, and argued this makes human oversight more important — for example confirming an LLM controller's plan before it runs, as in HuggingGPT (Shen et al., 2023). She asked whether a confirmation step belongs in the protocol or in the application.
- **Stelios Sotiriadis** (25 Nov, on the initial post): called the post sophisticated and well argued. He praised the "who decides" point and the Wooldridge quote, the use of speech-act theory, the KQML-to-FIPA shift, Singh's critique, Austin on perlocution, the Payne and Tamma figures, and the link to A2A and LLM tool calls. Suggested improvements: add a short KQML example next to a method call; tighten the length, especially the A2A section; qualify claims such as "LLMs sidestep much of the ontology problem" and KQML's "limited practical relevance"; complete the references (DOI or link for Payne and Tamma, page numbers for quotes).
- **Agnieszka** (26 Nov, on the initial post): agreed that the difference is who may decide, not the delivery mechanism. She argued that method invocation can itself be extended to carry sender, interaction state and protocols (Baldoni, Boella and van der Torre, 2007) and to allow delay or rejection (Braubach and Pokahr, 2011), so method calls can support agent-like interaction. Semantics, she suggested, can stay implicit in closed systems that share design assumptions, but must be explicit (protocols, roles, commitments) in open systems. She asked whether Igor's inside/between recommendation applies equally to both.
- As of the 29 Nov capture, there were no replies to Igor's peer responses on Mark's or Mariam's threads.

## What Igor took from it

The [summary post](summary-post.md) (29 Nov) keeps the central "who decides" point and sharpens the conclusion.

Agnieszka's sources led him to treat the mechanism as neutral: method calls can carry state and be refused. What matters is whether the semantics are explicit. In closed systems they can stay implicit; in open systems they must be explicit, as verifiable commitments (Singh, 1998). He would not, therefore, apply the inside/between recommendation equally to both.

On Mariam's confirmation question: the protocol should supply the mechanism and the application the policy. A2A already has an INPUT_REQUIRED state; when to use it (for example before an LLM controller runs its plan) is an application decision.

Unit 7 led him to soften two claims, which also answers the tutor's request to qualify them: natural language often leaves the listener to infer intent (Grice, 1975), which a performative states outright; embeddings capture similarity of use (Mikolov et al., 2013), not agreed meaning, so LLMs reduce the ontology problem without removing it. KQML was largely superseded by FIPA ACL, yet performatives survive in the small typed message sets Mariam proposed.

The takeaway: how explicit intent, refusal and meaning need to be depends on how open the system is.

## Open questions

- In Mariam's small message set, would she treat `done` as a commitment that the result is complete and correct? (asked in the peer response; no reply at capture)
- In Mark's bank example, who should decide what an agent may never reveal: the shared protocol, or each bank? (asked in the peer response; no reply at capture)
- The tutor's improvement points (a short KQML example, tighter length, completed references) were not actioned in the forum; they remain useful if this discussion is written up for the e-Portfolio.
