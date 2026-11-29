# Peer Response to Jorge

**Discussion:** Collaborative Discussion 1: Agent Based Systems  
**Posted:** Monday, 2 November 2026, 11:24 PM (UK)  
**In reply to:** Jorge  
**Moodle:** https://www.my-course.co.uk/mod/forum/discuss.php?d=396541#p814212

Text transcribed from Moodle on 29 November 2026. This is the post as submitted; the wording has not been edited.

---

I think the most interesting design decision you are making is the way you treat evidence collection and output.  

Seen through the Unit 3 architectures, your design is a hybrid. STORM’s outline and subquestions form a deliberative plan, while PaperQA’s “search again if evidence is insufficient” loop is reactive. That raises the problem Bratman, Israel and Pollack (1988) describe for resource-bounded agents: when should the agent reconsider its plan? An agent that re-plans after every weak search result is over-cautious and wastes its budget of queries and tokens; one that commits to the first thin set of evidence is over-bold. Your design, in my view, would benefit from a supervising agent, an explicit action/recovery protocol, and an adversarial review agent, as mentioned by Magdalena, but I would position the adversarial reviewer at the conclusion of the process rather than in-between stages to critically evaluate the final output against evidence retained, since the final output is where unsupported claims are most likely to enter and the final text is what the user relies on. Without these components, the system's decision-making ability is impaired and it risks becoming a fixed pipeline rather than an agent in Wooldridge’s (2009) sense.

It is also worth considering what the evidence record omits. It stores what was found, but not what was searched for and not found. If the synthesis step treats “no evidence retrieved” as “no evidence exists”, it applies a closed-world assumption, which Russell and Norvig (2021) note is only safe when knowledge is complete, and web retrieval never is. Logging the queries and sources tried, including failures, would allow the supervising agent to distinguish an absence of evidence from an absence of coverage. Would you extend the record to include negative searches, and how would the agent decide it has searched enough?

References

Bratman, M.E., Israel, D.J. and Pollack, M.E. (1988) ‘Plans and resource-bounded practical reasoning’, Computational Intelligence, 4(3), pp. 349–355.

Russell, S. and Norvig, P. (2021) Artificial Intelligence: A Modern Approach. 4th edn. Harlow: Pearson Education.

Wooldridge, M.J. (2009) An Introduction to MultiAgent Systems. 2nd edn. Chichester: John Wiley & Sons.
