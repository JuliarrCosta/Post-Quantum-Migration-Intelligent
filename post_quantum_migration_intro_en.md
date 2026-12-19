# Post-quantum migration: is it enough to run a cryptographic inventory tool and migrate?

These days, we talk a lot about post-quantum migration, but there is little realistic discussion about how this process should take place within organizations.

Cryptography, post-quantum cryptography, and even quantum computing are areas I have been studying for some time, and nothing is as simple as we might think.

There are already several open-source tools available for building cryptographic inventories. But to what extent can we trust their results?

I benchmarked some of them, and their precision was lower than I expected. The tool with the highest recall reached only 80%, but combining the tools would have given us 100% in an extremely small scenario I simulated on Ubuntu.

To illustrate the problem, imagine an organization with 100 cryptographic assets and a tool that identifies exactly 100 assets. Does that mean all of the organization's cryptographic assets have been correctly identified?

Mathematically, no.

False positives and false negatives can directly compromise migration planning, resource allocation, and risk assessment.

With this in mind, I am sharing an illustrated analysis using set theory, simulated cryptographic inventories, and statistics to help us begin to understand this problem quantitatively.

The history of cryptographic transitions offers important lessons about the costs associated with a lack of planning, inadequate risk assessment, and the need for subsequent interventions.

Before discussing which algorithms we should replace, we need to answer a fundamental question:

How confident are we in our knowledge of the cryptographic infrastructure we intend to migrate?

I believe we should approach a problem by considering how it could go wrong and minimizing the likelihood of mistakes as much as possible.
