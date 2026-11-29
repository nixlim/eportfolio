**Collaborative Discussion 2: Agent Communication Languages** (Units 5–7). [initial-post](initial-post.md) · [peer-response-mariam](peer-response-mariam.md) · [peer-response-mark](peer-response-mark.md) · [summary-post](summary-post.md)

## Topic

What are the advantages and disadvantages of an agent communication language such as KQML, compared with method invocation in Python or Java?

## Key concepts

A method call obliges the receiver and, if valid, runs. A KQML message is a request the receiver may decline. Both can deliver a request, so the difference is who may decide, not how the request travels (Wooldridge, 2009, p. 29: “Objects do it for free; agents do it because they want to.”).

KQML draws on speech-act theory: a message takes the form F(p), an illocutionary force applied to a proposition (Austin, 1962; Searle, 1969). Performatives such as tell, ask-if or achieve make intent explicit; a method name only identifies the code to run. Content can sit in a separate language (for example KIF), the ontology can be named, and facilitators can route requests (Finin et al., 1994; Labrou, Finin and Peng, 1999). An ask-one for torque with `:ontology` adds more context than `motor.getTorque()`, but does not guarantee shared meaning.

KQML never had agreed formal semantics. FIPA ACL largely superseded it, defining meaning in terms of mental states (FIPA, 2002; Wooldridge, 2009). Singh (1998) argues those states cannot be verified from outside, so a message should be read as a social commitment. A tell does not secure belief (Austin, 1962); a method call either returns or throws.

## Arguments and trade-offs

Claimed advantages are explicit intent, interoperability, and room for autonomy and privacy (Labrou, Finin and Peng, 1999). Dialogue can yield agreement with only partial disclosure: Payne and Tamma (2014) report agents reaching about 95% of an optimal ontology alignment while revealing on average 16.76% of their correspondences. That matters most when agents represent different organisations, such as banks comparing a transaction without sharing full records or fraud rules. Inside one trusted organisation the extra rounds may add delay for little gain, and what is disclosed can itself be sensitive.

Costs include weaker guarantees and interpretation overhead: the receiver must parse content, map it to its own ontology, and decide whether to comply (Wooldridge, 2009, ch. 6). Shared ontologies are a knowledge-engineering task (Russell and Norvig, 2021, s. 8.4). Method invocation is better when components are known and trusted; an ACL earns its overhead in open systems, or where agents must cooperate without exposing all they know.

The mechanism is not the real line. Method calls can carry sender identity and state (Baldoni, Boella and van der Torre, 2007) and can be delayed or rejected (Braubach and Pokahr, 2011). What matters is whether conversational rules and commitments are explicit: they can stay implicit in a closed system, but need spelling out in an open one. A small set of types (request, result, error, done) can keep intent clear without a full ACL, but if refusal can only be sent as an error, “would not” is confused with “could not” (Finin et al., 1994; FIPA, 2002). A reduced verb set can still encode standard protocols (Mallick and Chebolu, 2026), yet generic errors often cannot tell failure from refusal (Yuan et al., 2026). Obligations can instead be built into the protocol (Robertson, 2005). Caching alignments, and using messages only where an agent must be free to decide, also cut cost (Payne and Tamma, 2014).

Newer protocols such as A2A improve transport and discovery and keep refusal (a REJECTED state), but have no typed performatives, so a language model often infers intent (A2A Project, 2026). A misunderstanding may look like a plausible wrong answer, because embeddings capture similarity of use, not agreed meaning (Mikolov et al., 2013), and natural language often leaves intent implicit (Grice, 1975). Confirmation before an LLM controller runs its plan is one safeguard (Shen et al., 2023): the protocol can supply a pause (A2A’s INPUT_REQUIRED), while the application decides when to use it.

## Open questions

Should `done` in a small message set be a verifiable commitment that the result is complete and correct (Singh, 1998)? Who should set never-reveal rules — the shared protocol, or each organisation? Does a confirmation step for inferred intent belong in the protocol, or only in the application?
