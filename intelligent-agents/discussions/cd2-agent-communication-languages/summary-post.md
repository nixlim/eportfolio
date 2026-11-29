# Summary Post

**Discussion:** Collaborative Discussion 2: Agent Communication Languages  
**Posted:** Sunday, 29 November 2026, 1:42 AM (UK)  
**Moodle:** https://www.my-course.co.uk/mod/forum/discuss.php?d=403104#p828301

Text transcribed from Moodle on 29 November 2026. This is the post as submitted; the wording has not been edited.

---

In my view, the discussion confirmed the central point of my initial post and sharpened its conclusion. KQML and method invocation differ in who decides, not in how the request travels (Wooldridge, 2009). 

Firstly, Agnieszka's response made me qualify my conclusion. Baldoni, Boella and van der Torre (2007) and Braubach and Pokahr (2011) show that method calls can be extended to carry sender identity and interaction state, and to be delayed or rejected. The mechanism is therefore neutral. What matters is whether the semantics are explicit. In closed systems, where agents share design assumptions, they can stay implicit. In open systems they must be explicit, as verifiable commitments (Singh, 1998). I would not, therefore, apply my recommendation equally to both.

Secondly, Mariam asked whether a confirmation step belongs in the protocol or the application. In my opinion, the protocol should supply the mechanism and the application - the policy. A2A already lets a task pause in an INPUT_REQUIRED state until the client responds (A2A Project, 2026), but leaves the decision when to ask, for example before an LLM controller runs its plan (Shen et al., 2023), to the application.

Thirdly, Unit 7 led me to soften two claims. Natural language often leaves the listener to infer intent (Grice, 1975), which a performative, such as ask-one or tell (Finin et al., 1994), states outright. Embeddings capture similarity of use (Mikolov et al., 2013), not agreed meaning, so LLMs reduce the ontology problem without removing it. Equally, KQML was largely superseded by FIPA ACL (Wooldridge, 2009), yet performatives survive in the typed messages Mariam proposes.

The main take away for me is that how explicit intent, refusal and meaning need to be depends on how open the system is.

References

A2A Project (2026) Agent2Agent (A2A) Protocol Specification, version 1.0. Linux Foundation. Available at: https://github.com/a2aproject/A2A (Accessed: 29 November 2026).

Baldoni, M., Boella, G. and van der Torre, L. (2007) 'Bridging agent theory and object orientation: agent-like communication among objects', in Bordini, R.H., Dastani, M., Dix, J. and El Fallah Seghrouchni, A. (eds.) Programming Multi-Agent Systems: 4th International Workshop, ProMAS 2006. Berlin: Springer (Lecture Notes in Computer Science, 4411), pp. 149–164. 

Braubach, L. and Pokahr, A. (2011) 'Method calls not considered harmful for agent interactions', International Transactions on Systems Science and Applications, 7(1/2), pp. 51–69. Available at: https://vsis-www.informatik.uni-hamburg.de/getDoc.php/publications/447/codsjadex_revised.pdf (Accessed: 29 November 2026).

Finin, T., Fritzson, R., McKay, D. and McEntire, R. (1994) 'KQML as an agent communication language', Proceedings of the Third International Conference on Information and Knowledge Management (CIKM '94). New York: ACM, pp. 456–463. 

Grice, H.P. (1975) 'Logic and conversation', in Cole, P. and Morgan, J.L. (eds.) Syntax and Semantics, Volume 3: Speech Acts. New York: Academic Press, pp. 41–58.

Mikolov, T., Sutskever, I., Chen, K., Corrado, G. and Dean, J. (2013) 'Distributed representations of words and phrases and their compositionality', Advances in Neural Information Processing Systems, 26, pp. 3111–3119.

Shen, Y., Song, K., Tan, X., Li, D., Lu, W. and Zhuang, Y. (2023) 'HuggingGPT: solving AI tasks with ChatGPT and its friends in Hugging Face', Advances in Neural Information Processing Systems, 36.

Singh, M.P. (1998) 'Agent communication languages: rethinking the principles', Computer, 31(12), pp. 40–47. 

Wooldridge, M.J. (2009) An Introduction to MultiAgent Systems. 2nd edn. Chichester: Wiley.
