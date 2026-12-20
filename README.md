# Hi, I’m Vinícius Viana

My studies are at the intersection of reverse engineering, machine learning, and cryptography. For my Computer Engineering thesis within the scope of my dual degree at the University of São Paulo’s Polytechnic School and UCLouvain, I built **PQMap** to answer a question that comes up when planning a post-quantum migration.

## PQMap

**Where does a program use public-key cryptography when all you have is the compiled binary?**

An application can contain implementations of RSA, ECDSA, or Diffie–Hellman buried in third-party libraries. When source code and function names are missing, even deciding where to start a review can be difficult.

PQMap uses Ghidra to recover pseudocode, converts each function into a vector, and searches a labeled collection of known implementations. Analysts get a ranked list of similar functions to investigate as they build a cryptographic inventory.

On a manually reviewed benchmark of 1,000 queries, the first result matched the query’s category **95% of the time**. For the 238 classical public-key queries, that figure was **92%**. Identifying the exact function still requires review.

**[Explore PQMap in English](https://viniciusvianadp.github.io/pqmap-site/en/)** · [Evaluation results](https://viniciusvianadp.github.io/pqmap-site/en/#resultados) · [Presentation (PDF)](https://viniciusvianadp.github.io/pqmap-site/pqmap-presentation.pdf)
