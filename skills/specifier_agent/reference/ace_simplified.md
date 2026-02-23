Here’s a **minimal, agent-friendly token-optimized version** of your ACE 6.7 rules, structured for clarity and conciseness while preserving all key constraints. Headings are bolded for easy parsing, and redundant examples are condensed.
### **ACE 6.7: Core Rules for Agents**
*(Minimal token version for ACE translation tasks)*
**1. Words**
- **Function words** (immutable): determiners (`a`, `the`, `every`), quantifiers (`some`, `no`), coordinators (`and`, `or`), negation (`not`), pronouns (`he`, `it`), modals (`can`, `must`), copula (`be`), Saxon genitive (`'s`).
- **Fixed phrases**: `there is ...`, `it is not possible that ...`.
- **Content words**: nouns, verbs, adjectives, adverbs, prepositions (e.g., `check-code`, `richer`).
**2. Noun Phrases (NP)**
#### **Singular Countable**
- Determiners: `a`/`1`/`one`, `every`/`each`, `not every`/`not each`.
  - *Sugar*: `all cards` = `every card`; `no cards` = `no card`.
- **Plural Countable**:
  - Collective: `the cards`, `some cards`, `3 cards`.
  - Distributive: `each of the cards`, `each of 3 cards`.
  - *Note*: Integers ≤12 use words (e.g., `twelve cats`); larger use digits.
#### **Mass/Proper Names**
- Mass: `some water`, `no water`.
- Proper: `John`, `Mr-Miller`, `the United-Nations` (hyphenated).
**3. Numbers & Arithmetic**
- **Format**:
  - Integers: `0`, `12`, `-2` (no `+`).
  - Reals: `0.0`, `-2.718` (no `+`).
- **Expressions**: `1 + 2 / X * 4` (no evaluation; parentheses override precedence).
**4. Strings & Sets**
- **Strings**: `"abc"`, `"ab\"cd"` (escape `"`/`\`).
- **Concatenation**: `"abc" & "123"` (left-associative).
- **Sets**: `{3, [1,2]}`; **Lists**: `[3, "ab", John]`.
**5. Pronouns**
- **Non-reflexive**: `he/she`, `it`, `they`/`him/her`/`them` (commands: `you`).
- **Reflexive**: `himself`, `themselves` (commands: `yourself`).
- **Indefinite**: `someone`/`nobody`, `everything`/`nothing`.
**6. Quantifiers**
- **Generalized**: `at least 2 cards`, `each of more than 10 cards`.
- **Special**: `nothing but apples`, `nobody but John`.
**7. Measurement Nouns**
- Format: `2 m`, `3 kg of apples` (plural allowed: `3 kg are heavy`).
**8. Variables**
- **Syntax**: `A man X sleeps. X is young.` (bare variables: `X weighs 300 kg.`).
- **Names**: `A`, `C1` (uppercase + optional digit).
**9. Noun Phrase Conjunction**
- Creates plural entities: `A man and 2 women wait. They are tired.`
**10. Adjectives**
- Forms: `rich`, `richer` (comparative), `richest` (superlative).
- Conjunction: `rich and satisfied`.
- *Note*: Transitive adjectives require hyphenated prepositions: `fond-of`.
**11. Relative Clauses**
- Attach to NPs: `a customer that is rich`.
- Coordination: `a man who waits or sleeps`.
**12. Genitives**
- **Options**:
  - `of`: `a customer of John`.
  - Saxon: `John's customer`.
  - Possessive: `his customer`, `your own`.
**13. Verb Phrases (VP)**
- **Tense**: Declarative/interrogative = present third-person; imperative = second-person.
- **Types**:
  - Intransitive: `John waits`.
  - Transitive: `John enters a card` → passive: `A card is entered by John`.
  - Ditransitive: `John gives a card to a customer` → passive: `A customer is given a card by John`.
- **Phrasal verbs**: Hyphenated (e.g., `fill-in`).
**14. Copula**
- Followed by NP/AP/prepositional phrases: `John is rich`, `John is in the garden`.
- Comparisons: `John is richer than Mary`; transitive: `John is more fond-of Mary than of Sue`.
**15. Negation**
- **Verb phrases**: `John does not wait`.
- **Sentences**: `It is false that a screen blinks`.
- **Negation as failure**: `John is not provably a teacher`.
**16. Modality**
- **Verb phrases**: `John can wait`, `John must wait`.
- **Sentences**: `It is possible that John waits`.
**17. Adverbs & Prepositional Phrases**
- **Positioning**: Pre- or post-VP (except in subordination).
  - *Example*: `A customer manually inserts a card` or `A customer inserts a card manually`.
- **Conjunction**: `carefully and manually`.
**18. Sentence Types**
#### **Declarative**
- **Simple**: `NP + VP` (e.g., `A customer waits`).
- **There-construction**: `There is a card` (no definite NPs/numbers).
- **Boolean**: `10 = 4 + 6` (coordinated with `and`/`or`).
#### **Interrogative**
- **Yes/No**: `Does John wait?`
- **Wh-queries**: `Who waits?` (alternative: `Who wait?`).
- **How-much**: `How many men wait?`
#### **Imperative**
- Format: `Addressee, VP!` (e.g., `John, return the book!`).
**19. Subordination**
- **Conditional**: `If John enters a card then ...`.
- **Negation**: `It is not provable that ...`.
- **Modality**: `It is possible that ...`.
- **Sentence subordination**: `John believes that Mary waits` → `John wants to wait`.
**20. ACE Texts**
- **Rules**:
  - Sequences of declarative/interrogative/imperative sentences.
  - Anaphora allowed only to declarative sentences.
**Key Constraints for Agents**
1. **No changes** to function words/fixed phrases.
2. **Hyphenation** required for compound nouns/verbs (e.g., `check-code`, `fill-in`).
3. **No `+`** for positive numbers.
4. **No evaluation** of arithmetic/boolean expressions.
5. **No definite NPs** in `there`-sentences.
**Examples to Avoid (Non-ACE)**
- `*A customer is rich and interested-in a bank.` (transitive adjective misused).
- `There is a cat in a garden.` (definite NP).