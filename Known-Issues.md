KNOWN ISSUES in beta test BRCA Exchange
Last Updated: Dec 7, 2016

To report new issues, please email brcaexchange@gmail.com.

We have identified the following issues:

Variant data:

One ENIGMA variant (c.671-245_671-244insAGG) appears in the Removed Variants list, despite the fact that no ENIGMA variants have been removed.  This is really because the genomic coordinates of the variant have changed (we had previously been displaying an incorrect genomic coordinate).  Because we represent variants internally by genomic coordinates, when the coordinates of a variant have changed relative to a previous release, we count the old coordinates as removed and the new coordinates as added.  We are looking for ways to better account for the same variant being represented with different coordinates.

A number of structural variants (eg c.5641_5644delAAAT) appear to have incorrect coordinate translations, and is off by one base.  We’re aware of this issue, which affects some but not all structural variants, and are looking into it.

User Interface:

Performance:

