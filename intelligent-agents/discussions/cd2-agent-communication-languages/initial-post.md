# Initial Post

**Discussion:** Collaborative Discussion 2: Agent Communication Languages  
**Posted:** Sunday, 22 November 2026, 12:14 AM (UK)  
**Moodle:** https://www.my-course.co.uk/mod/forum/discuss.php?d=403104#p826555

Text transcribed from Moodle on 29 November 2026. This is the post as submitted; the wording has not been edited.

---

In my view, the key difference between an agent communication language such as KQML and method invocation in Python or Java lies in semantics, not mechanism. Mechanically, both deliver a request to another component (indeed, modern agent protocols run on top of remote procedure calls). The difference is who is entitled to decide. A method call obliges the receiver: if the object is reachable and the arguments are acceptable, the method runs. Wooldridge (2009, p. 29) captures this in the following quote: "Objects do it for free; agents do it because they want to". A KQML message is a request which the receiver evaluates and may decline.

KQML offers three main advantages. Firstly, intent is explicit. KQML draws on speech act theory (Austin, 1962; Searle, 1969), under which a message takes the form F(p): an illocutionary force applied to a proposition. The performative (tell, ask-if, achieve) tells the receiver whether it is being informed, asked or instructed, whereas a method name only identifies the code to be run. Secondly, content is decoupled from the message. KQML wraps content in a separate language such as KIF, names the ontology in use and relies on facilitator agents to route requests to capable agents (Finin et al., 1994). Agents built by different teams in different languages can therefore interoperate. Thirdly, dialogue-based communication preserves autonomy and privacy. Payne and Tamma's (2014) Correspondence Inclusion Dialogue is a bespoke protocol rather than KQML, but it shows what the approach allows. In their experiments, agents negotiated ontology alignments while disclosing on average 16.76% of their correspondences, and typically reached 95% of the optimal solution.

The disadvantages are, however, real. Firstly, KQML never had agreed formal semantics. Implementations interpreted the same performatives differently, which is why FIPA ACL, with semantics defined in terms of the agents' mental states, largely superseded it (FIPA, 2002; Wooldridge, 2009, ch. 7). Singh (1998) goes further, arguing that mental states cannot be verified from outside and that messages should be read as social commitments instead. Secondly, the guarantees are weaker. A tell is an illocutionary act and does not secure its perlocutionary effect, namely that the receiver believes it (Austin, 1962). A local method call either returns or throws. Thirdly, the cost goes beyond that of remote invocation. RMI or RPC already pays for serialisation and transport. What an ACL adds is interpretation: the receiver must parse the content, map it to its own ontology and decide whether to comply. Shared or aligned ontologies are therefore still required (Wooldridge, 2009, ch. 6), and building one is the knowledge engineering task described by Russell and Norvig (2021, s. 8.4).

It is worth noting that the interoperability argument has largely passed to newer protocols. A2A, now at version 1.0 under the Linux Foundation, absorbed IBM's ACP in 2025 (Blair and Segal, 2025). It handles transport and discovery more practically than KQML's facilitators did. It runs over JSON-RPC, gRPC and HTTP, with operations such as SendMessage – an agent protocol layered on method invocation (A2A Project, 2026). A2A keeps refusal, as a task can end in a REJECTED state. However, it has no typed performatives. A message is a set of parts (text, files or structured data), and in my reading the text carries most of the intent, so the receiving model must infer what kind of act it faces. It seems to me that the LLMs sidestep much of the ontology problem by reading terms in context, but at a cost in precision: a misunderstanding may surface as a plausible wrong answer rather than a parse error.

As such, KQML itself is of rather limited practical relevance today. The questions it raised are not, namely: (i) whether intent should be explicit or inferred; (ii) whether the receiver may refuse; and (iii) how agents agree on meaning. A2A answers the second in the protocol and largely leaves the first and third to the model. LLM tool calls show the other side of the line: the model decides whether to call, but the tool, like any method, simply executes. For the reasons stated above, I think method invocation belongs inside an agent and an agent protocol (today A2A rather than KQML) between agents, with the boundary of autonomy deciding which applies.

References

A2A Project (2026) Agent2Agent (A2A) Protocol Specification, version 1.0. Linux Foundation. Available at: https://github.com/a2aproject/A2A (Accessed: 22 November 2026).

Austin, J.L. (1962) How to Do Things with Words. Oxford: Clarendon Press.

Blair, K. and Segal, T. (2025) 'ACP joins forces with A2A', LF AI & Data Foundation Blog, 29 August. Available at: https://lfaidata.foundation/?p=7689 (Accessed: 22 November 2026).

FIPA (2002) FIPA Communicative Act Library Specification (SC00037J). Geneva: Foundation for Intelligent Physical Agents.

Finin, T., Fritzson, R., McKay, D. and McEntire, R. (1994) 'KQML as an agent communication language', Proceedings of the Third International Conference on Information and Knowledge Management (CIKM '94). New York: ACM, pp. 456–463. doi:10.1145/191246.191322.

Payne, T.R. and Tamma, V. (2014) 'Negotiating over ontological correspondences with asymmetric and incomplete knowledge', Proceedings of the 13th International Conference on Autonomous Agents and Multiagent Systems (AAMAS 2014). Paris: IFAAMAS, pp. 517–524.

Russell, S. and Norvig, P. (2021) Artificial Intelligence: A Modern Approach. 4th edn. Harlow: Pearson.

Searle, J.R. (1969) Speech Acts: An Essay in the Philosophy of Language. Cambridge: Cambridge University Press.

Singh, M.P. (1998) 'Agent communication languages: rethinking the principles', Computer, 31(12), pp. 40–47. doi:10.1109/2.735849.

Wooldridge, M.J. (2009) An Introduction to MultiAgent Systems. 2nd edn. Chichester: Wiley.
