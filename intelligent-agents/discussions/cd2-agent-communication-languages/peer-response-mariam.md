# Peer Response to Mariam

**Discussion:** Collaborative Discussion 2: Agent Communication Languages  
**Posted:** Sunday, 29 November 2026, 1:58 AM (UK)  
**In reply to:** Mariam  
**Moodle:** https://www.my-course.co.uk/mod/forum/discuss.php?d=403510#p828302

Text transcribed from Moodle on 29 November 2026. This is the post as submitted; the wording has not been edited.

---

Thank you, Mariam, for a clear and well-balanced post. I agree that the key difference is the receiver's freedom to accept or reject a request, and that a small set of message types is often enough. In my view, each of the three disadvantages you identify can be reduced by a specific measure.

Firstly, on complexity, your set of request, result, error and done is a sensible start. However, it has no way of saying no. Your own distinction rests on the agent being able to reject a request, yet here a refusal could only be sent as an error. KQML lets an agent decline with sorry (Finin et al., 1994), and FIPA ACL separates refuse, failure and not-understood (FIPA, 2002). I would add a refuse message, so that "would not" is not confused with "could not".

Secondly, on shared meaning, each message can name the vocabulary it uses, as KQML does with its ontology field (Finin et al., 1994). In a small project this can simply be a versioned schema. A not-understood reply then turns a silent misunderstanding into a visible one. Where agents cannot share a vocabulary in full, they can negotiate the mappings between them (Payne and Tamma, 2014).

Thirdly, on cost, messages are only needed where one agent must be free to decide. Inside an agent, ordinary method calls remain cheaper and easier to test.

It is worth noting that a small message set still needs agreed semantics. Singh (1998) argues that a message should be defined by the commitment it creates, which others can verify. Would you treat done as such a commitment, namely that the result is complete and correct?

References

Finin, T., Fritzson, R., McKay, D. and McEntire, R. (1994) 'KQML as an agent communication language', Proceedings of the Third International Conference on Information and Knowledge Management (CIKM '94). New York: ACM, pp. 456–463.

FIPA (2002) FIPA Communicative Act Library Specification (SC00037J). Geneva: Foundation for Intelligent Physical Agents.

Payne, T.R. and Tamma, V. (2014) 'Negotiating over ontological correspondences with asymmetric and incomplete knowledge', Proceedings of the 13th International Conference on Autonomous Agents and Multiagent Systems (AAMAS 2014). Paris: IFAAMAS, pp. 517–524.

Singh, M.P. (1998) 'Agent communication languages: rethinking the principles', Computer, 31(12), pp. 40–47.
