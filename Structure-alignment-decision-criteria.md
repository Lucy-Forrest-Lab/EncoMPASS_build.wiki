Structure alignments are resource-intensive and structural similarity estimators are not reliable when structures are very different in size or nature.

EncoMPASS implements a set of criteria to select which pairs of chains will be compared:
-  Only chains with the same secondary structure type will be compared
- Chains with SS type 'other' will not be compared
- Chains with SS type 'beta' will be compared to all other 'beta' chains
- Chains with SS type 'alpha' will be compared depending on the number of their TM regions:
    * 1-TM will be compared with 1-TM only if:
         * either the chain does not have soluble terminals of more than 100 a.a.
         * or the difference between the biggest terminal of both chains is less than the size of the smaller of those two domains 
    * 2-TM will be compared with 2-TM only if one of the two conditions for the 1-TM chains is fulfilled, and :
         * either the intra-helix soluble domain of both chains is smaller than 100 a.a.
         * or the difference between them is less than the size of the smallest of the two 
    * 3-TM will be compared with 3-TM only
    * For >=3-TM chains, the ratio between the lower-TM and the higher-TM must be more or equal than 75%

Chains that are part of the same complex could have been labeled as equivalent. Equivalent chains should have the same number of TM, but this is not always true in practice due to orientation errors in OPM/PPM and to TM misclassifications in EncoMPASS. For equivalent chains, a consistency rule is applied: even if two chains do not fulfill any of the above criteria, if the comparison between any of the equivalent chains of each of the two chains fulfill one of the criteria, the two chains will be compared.