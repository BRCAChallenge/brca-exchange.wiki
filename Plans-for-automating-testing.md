BRCA Exchange is working to expand its automated testing effort, to increase software reliability as the codebase expands.  Some overall testing strategies are outlined [here](https://docs.google.com/document/d/1UtMZ8sV2PdqW34zgYXGZ3QzlDOFEfMCC2kzrg6-MEQs/edit) and [here](https://docs.google.com/document/d/1SGeztiwfsJT9RtXD48Z50i5SprUqzGwPDnTo1vmT5no/edit?usp=sharing).  One component of the strategy is to add more unit tests.  We plan that whenever we write new software, we will include new unit tests for that software as part of our effort.  In addition, we plan to add unit tests to older code in our codebase.  Here are some priorities for new unit tests:

**Website**
* (tbd)

**Pipeline**
* variant-merging.py: identify invalid variants
* variant-merging.py: correctly identifying that two variants are functionally equivalent
* variant-merging.py: ensure that variants are not merged if their position is the same but their alt allele is different. 

**Deployment**
* (tbd)