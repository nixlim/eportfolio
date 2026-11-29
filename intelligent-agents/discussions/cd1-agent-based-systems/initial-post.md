# Initial Post

**Discussion:** Collaborative Discussion 1: Agent Based Systems  
**Posted:** Monday, 2 November 2026, 10:37 PM (UK)  
**Moodle:** https://www.my-course.co.uk/mod/forum/discuss.php?d=398546#p814159

Text transcribed from Moodle on 29 November 2026. This is the post as submitted; the wording has not been edited.

---

Agent-based systems have risen because the environments in which software operates have changed. Wooldridge (2009) defines an agent as a system situated in an environment and capable of autonomous action to meet delegated objectives, and identifies several trends that make such systems necessary; three matter most here.

First, computing has become wide-spread and interconnected, so software routinely runs across many devices and organisations that nobody controls centrally. Second, the tasks we delegate have grown more complex, from autopilots to automated trading, and users increasingly state a goal rather than a procedure. Third, these environments are dynamic, only partially observable and non-deterministic: the same action can produce different results, so a conventional program that maps inputs to outputs and terminates is a poor fit (Wooldridge, 2009).

The agent models in use today grew out of AI research and the philosophy of action. Deliberative, belief-desire-intention agents descend from Bratman, Israel and Pollack’s (1988) work on resource-bounded practical reasoning, where committing to intentions limits how much further deliberation an agent must do while the world keeps changing. Reactive architectures descend from Brooks (1991), who argued that robust behaviour emerges from layers of simple behaviours that use the world as their own model rather than an internal representation of it. Most practical systems now combine the two in hybrid architectures (Wooldridge, 2009).

For organisations, the benefits follow from these properties. Decentralising control among autonomous, reactive agents gives robustness, since a failure in one agent degrades the system rather than halting it, and flexibility, since agents can renegotiate their arrangements as conditions change (Jennings, 2001). Wang et al. (2016) propose and simulate a smart factory in which machine, conveyor and product agents negotiate the production of customised small-lot orders, with a cloud-based central coordinator supplying big-data feedback for global efficiency and deadlock prevention. A related use of the agent paradigm is simulation: agent-based modelling lets organisations see emergent, bottom-up behaviour that aggregate, representative-agent models hide, and the Bank of England uses it to study redemption feedback loops in the corporate bond market and price cycles in the housing market (Turrell, 2016). The costs are real, chiefly the difficulty of predicting and testing emergent behaviour (Jennings, 2001); Wang et al.’s need for explicit deadlock prevention illustrates the point. Appropriate use therefore means matching an agent’s autonomy to the risk of the task.

References

Bratman, M.E., Israel, D.J. and Pollack, M.E. (1988) ‘Plans and resource-bounded practical reasoning’, Computational Intelligence, 4(3), pp. 349–355.

Brooks, R.A. (1991) ‘Intelligence without representation’, Artificial Intelligence, 47(1–3), pp. 139–159.

Jennings, N.R. (2001) ‘An agent-based approach for building complex software systems’, Communications of the ACM, 44(4), pp. 35–41.

Turrell, A. (2016) ‘Agent-based models: understanding the economy from the bottom up’, Bank of England Quarterly Bulletin, 56(4), pp. 173–188. Available at: https://www.bankofengland.co.uk/quarterly-bulletin/2016/q4/agent-based-models-understanding-the-economy-from-the-bottom-up (Accessed: 2 November 2026).

Wang, S., Wan, J., Zhang, D., Li, D. and Zhang, C. (2016) ‘Towards smart factory for industry 4.0: a self-organized multi-agent system with big data based feedback and coordination’, Computer Networks, 101, pp. 158–168.

Wooldridge, M.J. (2009) An Introduction to MultiAgent Systems. 2nd edn. Chichester: John Wiley & Sons.
