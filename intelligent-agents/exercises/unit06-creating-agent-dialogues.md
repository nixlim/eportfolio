# Creating Agent Dialogues (KQML/KIF)

Dec 2, 2026 · @Igor

## Task

The Unit 6 e-Portfolio exercise asks for a dialogue in KQML and KIF between two agents. Alice is a stock-procurement agent. Bob manages the stock levels of a warehouse. Alice asks Bob how many 50-inch televisions are in stock, and then how many HDMI slots those televisions have.

Brief: [Exercises & resources (Notion)](https://app.notion.com/p/40b432bee602816b9355ecdd201d0d48) · [course page](https://www.my-course.co.uk/mod/page/view.php?id=1434009)

## Assumptions and ontology

Both agents use KQML as the message language (Finin et al., 1994) and KIF as the content language (Genesereth and Fikes, 1992), and both commit to one shared ontology, `warehouse-stock`. Without it, "50-inch TV", "in stock" and "HDMI slot" would have no agreed meaning.

| Term | Kind | Meaning in `warehouse-stock` |
| --- | --- | --- |
| `television` | relation | `(television ?x)` holds when `?x` is a television |
| `screen-size` | function | diagonal screen size of a product, as a scalar with a unit |
| `tv-50-inch` | relation (product class) | televisions with a 50-inch screen, defined below |
| `units-in-stock` | function | units of a product class physically held in Bob's warehouse now |
| `hdmi-slots` | function | HDMI input ports on each unit of a product class |

The product class is defined in KIF with the `defrelation` form described by Wooldridge (2009):

```lisp
(defrelation tv-50-inch (?x) :=
  (and (television ?x)
       (= (screen-size ?x) (scalar 50 inch))))
```

Four assumptions keep the dialogue short:

- Alice already knows Bob's name and address, so no facilitator is needed to find him.
- Bob is willing and able to answer both questions.
- The warehouse holds one 50-inch model, so a single slot count describes every unit.
- The figures in Bob's replies (120 units, 3 slots) are illustrative.

## The dialogue

The exchange is two question-and-answer pairs. Alice sends `ask-one` and Bob answers with `tell`.

```lisp
; 1. Alice asks how many 50-inch televisions are in stock
(ask-one
  :sender     alice
  :receiver   bob
  :reply-with q1
  :language   KIF
  :ontology   warehouse-stock
  :content    (= (units-in-stock tv-50-inch) ?n))

; 2. Bob reports the stock level
(tell
  :sender      bob
  :receiver    alice
  :in-reply-to q1
  :language    KIF
  :ontology    warehouse-stock
  :content     (= (units-in-stock tv-50-inch) 120))

; 3. Alice asks how many HDMI slots those televisions have
(ask-one
  :sender     alice
  :receiver   bob
  :reply-with q2
  :language   KIF
  :ontology   warehouse-stock
  :content    (= (hdmi-slots tv-50-inch) ?h))

; 4. Bob reports the slot count
(tell
  :sender      bob
  :receiver    alice
  :in-reply-to q2
  :language    KIF
  :ontology    warehouse-stock
  :content     (= (hdmi-slots tv-50-inch) 3))
```

```mermaid
sequenceDiagram
    participant Alice as Alice (stock-procurement agent)
    participant Bob as Bob (warehouse stock-level agent)
    Alice->>Bob: 1. ask-one, reply-with q1<br/>(= (units-in-stock tv-50-inch) ?n)
    Bob-->>Alice: 2. tell, in-reply-to q1<br/>(= (units-in-stock tv-50-inch) 120)
    Alice->>Bob: 3. ask-one, reply-with q2<br/>(= (hdmi-slots tv-50-inch) ?h)
    Bob-->>Alice: 4. tell, in-reply-to q2<br/>(= (hdmi-slots tv-50-inch) 3)
```

Solid arrows are Alice's queries and dashed arrows are Bob's replies. Each reply carries the label of the query it answers.

## Walkthrough

| # | Performative | Speech-act type | What the message does |
| --- | --- | --- | --- |
| 1 | `ask-one` | directive | Alice asks for one value of `?n` that makes the sentence true in Bob's knowledge base. |
| 2 | `tell` | representative | Bob states that the sentence holds with `?n` = 120. |
| 3 | `ask-one` | directive | Alice asks for one value of `?h`, the slot count of the same product class. |
| 4 | `tell` | representative | Bob states that each unit has 3 HDMI slots. |

The speech-act types follow Searle's (1976) classification. A directive tries to get the hearer to do something. A representative commits the speaker to something being true.

The design choices behind the messages:

- **`ask-one`, not `ask-if`.** `ask-if` only checks whether a sentence is true, so it would fit "do you have any 50-inch TVs?". Alice needs a number, so she asks for one answer. `ask-all` is not needed because each question has a single answer.
- **`tell` as the reply.** `tell` says that the sentence is in the sender's knowledge base (Finin et al., 1994). It reports what Bob believes. It does not force Alice to believe it.
- **`:reply-with` and `:in-reply-to`.** These labels tie each answer to its question, so the two exchanges could overlap without confusion.
- **`:language` and `:ontology`.** They tell Bob how to parse the content and which vocabulary gives its symbols meaning. KQML itself does not read the content (Finin et al., 1994).
- **If Bob cannot answer.** He replies with `sorry` and the same `:in-reply-to` label. The conversation still ends cleanly.

## Reflection

The exercise shows what KQML adds over a method call. In Python, Alice would call something like `bob.units_in_stock("tv-50-inch")` and Bob's code would simply run. Here each message carries its intent in the performative and its meaning in the content, and Bob stays free to answer with `tell` or `sorry` (Finin et al., 1994; Wooldridge, 2009).

The weak point is the ontology. The dialogue only works because both agents already agree on `warehouse-stock`. Does "in stock" include units reserved for other orders? Does "HDMI slots" count inputs only? Agents built by different teams may not share these meanings, and they would first have to align their ontologies (Payne and Tamma, 2014).

The dialogue is also the simplest case. If the warehouse held several 50-inch models, a single slot count would be wrong. Alice would then use `ask-all` or `stream-all` to get one answer per model.

## References

Finin, T., Fritzson, R., McKay, D. and McEntire, R. (1994) 'KQML as an agent communication language', in *Proceedings of the Third International Conference on Information and Knowledge Management (CIKM '94)*. Gaithersburg, MD: ACM, pp. 456–463. doi:10.1145/191246.191322.

Genesereth, M.R. and Fikes, R.E. (1992) *Knowledge Interchange Format, Version 3.0 Reference Manual*. Technical Report Logic-92-1. Stanford, CA: Computer Science Department, Stanford University.

Payne, T.R. and Tamma, V. (2014) 'Negotiating over ontological correspondences with asymmetric and incomplete knowledge', in *Proceedings of the 13th International Conference on Autonomous Agents and Multiagent Systems (AAMAS 2014)*. Paris: IFAAMAS, pp. 517–524.

Searle, J.R. (1976) 'A classification of illocutionary acts', *Language in Society*, 5(1), pp. 1–23. doi:10.1017/S0047404500006837.

Wooldridge, M.J. (2009) *An Introduction to MultiAgent Systems*. 2nd edn. Chichester: John Wiley & Sons.
