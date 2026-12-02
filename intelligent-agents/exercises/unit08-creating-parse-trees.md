# Creating Parse Trees

Dec 2, 2026 · @Igor

## Task

The Unit 8 e-Portfolio exercise asks for a constituency-based parse tree for each of three sentences:

1. The government raised interest rates.
2. The internet gives everyone a voice.
3. The man saw the dog with the telescope.

Brief: [Exercises & resources (Notion)](https://app.notion.com/p/40b432bee602816b9355ecdd201d0d48) · [course page](https://www.my-course.co.uk/mod/page/view.php?id=1434024)

## Approach

Each tree follows a small context-free grammar: a sentence (S) is a noun phrase followed by a verb phrase, and the words are the leaves. Each word sits under its part-of-speech tag, and each tag sits under the phrase it belongs to. The labels are the Penn Treebank ones (Marcus, Santorini and Marcinkiewicz, 1993). The final full stop is left out of the trees.

| Label | Meaning |
| --- | --- |
| S | sentence |
| NP | noun phrase |
| VP | verb phrase |
| PP | prepositional phrase |
| DT | determiner (the, a) |
| NN / NNS | noun, singular / plural |
| VBD / VBZ | verb, past tense / third-person singular present |
| IN | preposition |

The three sentences need only these rules:

```
S  → NP VP
NP → DT NN | NN NNS | NN | NP PP
VP → VBD NP | VBZ NP NP | VBD NP PP
PP → IN NP
```

## Sentence 1: The government raised interest rates.

```mermaid
flowchart TD
    S["S"] --- NP1["NP"]
    S --- VP["VP"]
    NP1 --- DT1["DT"]
    NP1 --- NN1["NN"]
    VP --- VBD["VBD"]
    VP --- NP2["NP"]
    NP2 --- NN2["NN"]
    NP2 --- NNS["NNS"]
    DT1 --- w1(["The"])
    NN1 --- w2(["government"])
    VBD --- w3(["raised"])
    NN2 --- w4(["interest"])
    NNS --- w5(["rates"])
```

The subject is the noun phrase "The government". The verb phrase holds the past-tense verb "raised" and its object, the noun phrase "interest rates". Inside that object, the noun "interest" modifies the plural noun "rates".

```
(S
  (NP (DT The) (NN government))
  (VP (VBD raised)
      (NP (NN interest) (NNS rates))))
```

## Sentence 2: The internet gives everyone a voice.

```mermaid
flowchart TD
    S["S"] --- NP1["NP"]
    S --- VP["VP"]
    NP1 --- DT1["DT"]
    NP1 --- NN1["NN"]
    VP --- VBZ["VBZ"]
    VP --- NP2["NP"]
    VP --- NP3["NP"]
    NP2 --- NN2["NN"]
    NP3 --- DT2["DT"]
    NP3 --- NN3["NN"]
    DT1 --- w1(["The"])
    NN1 --- w2(["internet"])
    VBZ --- w3(["gives"])
    NN2 --- w4(["everyone"])
    DT2 --- w5(["a"])
    NN3 --- w6(["voice"])
```

"Gives" takes two objects, so the verb phrase has three children: the verb, the indirect object "everyone" and the direct object "a voice". The Penn Treebank tags indefinite pronouns such as "everyone" as NN, so that tag is used here.

```
(S
  (NP (DT The) (NN internet))
  (VP (VBZ gives)
      (NP (NN everyone))
      (NP (DT a) (NN voice))))
```

## Sentence 3: The man saw the dog with the telescope.

This sentence has two valid trees. The grammar lets the prepositional phrase "with the telescope" attach in two places, and each place gives a different meaning. The thick line in each tree marks where the phrase attaches.

```mermaid
flowchart TD
    S["S"] --- NP1["NP"]
    S --- VP["VP"]
    NP1 --- DT1["DT"]
    NP1 --- NN1["NN"]
    VP --- VBD["VBD"]
    VP --- NP2["NP"]
    VP === PP["PP"]
    NP2 --- DT2["DT"]
    NP2 --- NN2["NN"]
    PP --- IN["IN"]
    PP --- NP3["NP"]
    NP3 --- DT3["DT"]
    NP3 --- NN3["NN"]
    DT1 --- w1(["The"])
    NN1 --- w2(["man"])
    VBD --- w3(["saw"])
    DT2 --- w4(["the"])
    NN2 --- w5(["dog"])
    IN --- w6(["with"])
    DT3 --- w7(["the"])
    NN3 --- w8(["telescope"])
```

In reading A the PP is a child of the verb phrase, so it describes the seeing. The man used the telescope to see the dog.

```
(S
  (NP (DT The) (NN man))
  (VP (VBD saw)
      (NP (DT the) (NN dog))
      (PP (IN with)
          (NP (DT the) (NN telescope)))))
```

```mermaid
flowchart TD
    S["S"] --- NP1["NP"]
    S --- VP["VP"]
    NP1 --- DT1["DT"]
    NP1 --- NN1["NN"]
    VP --- VBD["VBD"]
    VP --- NP2["NP"]
    NP2 --- NP4["NP"]
    NP2 === PP["PP"]
    NP4 --- DT2["DT"]
    NP4 --- NN2["NN"]
    PP --- IN["IN"]
    PP --- NP3["NP"]
    NP3 --- DT3["DT"]
    NP3 --- NN3["NN"]
    DT1 --- w1(["The"])
    NN1 --- w2(["man"])
    VBD --- w3(["saw"])
    DT2 --- w4(["the"])
    NN2 --- w5(["dog"])
    IN --- w6(["with"])
    DT3 --- w7(["the"])
    NN3 --- w8(["telescope"])
```

In reading B the PP is a child of the object noun phrase, so it describes the dog. The dog has the telescope.

```
(S
  (NP (DT The) (NN man))
  (VP (VBD saw)
      (NP (NP (DT the) (NN dog))
          (PP (IN with)
              (NP (DT the) (NN telescope))))))
```

## Reflection

The first two sentences each have one tree, so syntax alone fixes their structure. The third does not. Its grammar allows both attachments, and nothing in the words says which one the writer meant. A reader picks reading A because telescopes are things people see with. That is knowledge about the world, not about grammar.

This matters for an agent that acts on text. A parser built on a context-free grammar can list every valid tree, but it needs something more to choose between them, such as probabilities learned from a treebank or the context of the conversation. An agent that picks the wrong tree answers a different question from the one it was asked.

Constituency trees make the ambiguity easy to see, because the two readings differ by one branch. A dependency parse of the kind Zimmerman (2019) describes would show the same choice as one link: "with the telescope" depends either on "saw" or on "dog".

## References

Marcus, M.P., Santorini, B. and Marcinkiewicz, M.A. (1993) 'Building a large annotated corpus of English: the Penn Treebank', *Computational Linguistics*, 19(2), pp. 313–330. Available at: <https://aclanthology.org/J93-2004/> (Accessed: 2 December 2026).

Zimmerman, V. (2019) 'Getting to grips with parse trees', *Towards Data Science*, 12 November. Available at: <https://towardsdatascience.com/getting-to-grips-with-parse-trees-6e19e7cd3c3c/> (Accessed: 2 November 2026).
