---
title: KIC-related integration tests
permalink: /KIC-related_integration_tests/
---

We have

-   Basic full protocol test -- this loop closes easily, which is important for the short runtime allowed for integration tests. However, this also means that we don't see effects of subtle changes, such as the centroid radii fix.
-   KIC refine test
-   vicinity-sampling test

We might want/need

-   a cis-proline specific test
    -   either needs to be called with the specific flags, or these need to become the default
-   a test for loops with disulfides (?)
-   next-generation KIC tests, once that becomes available
    -   is the large size of the Rama2b table a problem here?

Misc:

-   sign up for automated emails that are sent out whenever a particular test is changed
    -   this is possible in the current Rosetta setup, I just need to find out how
-   Colin suggested a similar mechanism for files (“email me whenever anyone changes this file that I care about”), however this isn't implemented yet.

[Category:Rosetta](/Category:Rosetta "wikilink") [Category:KIC](/Category:KIC "wikilink")