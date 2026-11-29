# Peer Response to Mark

**Discussion:** Collaborative Discussion 2: Agent Communication Languages  
**Posted:** Sunday, 29 November 2026, 2:08 AM (UK)  
**In reply to:** Mark  
**Moodle:** https://www.my-course.co.uk/mod/forum/discuss.php?d=402991#p828304

Text transcribed from Moodle on 29 November 2026. This is the post as submitted; the wording has not been edited.

---

Thank you all for an interesting thread! Mark, I like the bank example in your reply to Mariam. FIPA ACL and the question of open and closed systems have already been covered in this thread, so I will add three other points.

Firstly, the cost of the rounds of messages can be reduced. Payne and Tamma (2014) already limit them with a threshold, so the agents only discuss matches that are worth keeping. I would add a second measure: once two agents have agreed an alignment, they can store it and use it again. The cost is then paid once, not in every conversation.

Secondly, I think "agreement without disclosure" is really agreement with limited disclosure. As you note, the agents still revealed 16.76% of their correspondences on average. In your bank example, that part could itself be sensitive. Each bank's agent would therefore need its own rule about what it may never reveal, whatever the dialogue asks for.

Thirdly, I would question one point. You say a method call cannot do this because a method has to be public. I think only its name and parameters are public. What it does and what it knows stay hidden. In my view, the real difference is the dialogue. The negotiation is a set of moves such as assert, accept and reject, and those moves could even be sent as method calls. What matters is the rules of the conversation, not how the messages travel.

This leaves me with a question about your bank example. Who should decide what an agent may never reveal: the shared protocol or each bank?

References

Payne, T.R. and Tamma, V. (2014) 'Negotiating over ontological correspondences with asymmetric and incomplete knowledge', Proceedings of the 13th International Conference on Autonomous Agents and Multiagent Systems (AAMAS 2014). Paris: IFAAMAS, pp. 517–524.
