# Person Marking in South-Central Trans-Himalayan: Sinamkom Kom

This PARALEX set contains person markers in Sinamkom Kom, including inflected verbal forms and pronouns. It constitutes part of the PMST (Person Marking in South-Central Trans-Himalayan) database. The PMST database is a collection of person forms from a broad sample of South-Central Trans-Himalayan languages collected with a common methodology and published as PARALEX sets. PMST sets can be used both for describing and analyzing language-internal distributions and for comparison of person forms.

The general design principles of PMST are described in Auderset et al. 2026. Files and columns are described here only where they deviate from the PARALEX standard. For more details about the data, please consult the data\_sheet.md in the docs folder.

* PMST diverges most from the PARALEX standard and design principles in that the verb forms are abstract and do not contain a lexical verb stem. In its place, we use Σ as a placeholder (as is common in Trans-Himalayan linguistics). This means that the data set cannot be used to study variation in verb stems or inflectional classes.
* The source\_form column in the forms file contains the data exactly as it appears in the source. This may include a lexical verb stem (listed in lexemes). In the orthographic and phonological representation, the lexical verb is replaced by a Σ. This placeholder also appears in the graphemes and sounds files for validation purposes.
* The lexemes file is kept relatively minimal and only lists each lexical stem in orthographic form and its meaning. This is because we do not always have access to forms with stems. For pronouns, "no\_stem" is indicated in the lexeme column in the forms file and verb forms without a stem are labeled "abstract\_entry". These are also listed in the lexemes file (for validation purposes).
* To facilitate comparison across PMST data sets, each file has an additional column with a language identifier. This means that files can be combined from different PMST sets without losing information.
* The morphs file contains a list of all morphs that appear in the data set (apart from the stem) in tokenized IPA. For each morph there is a list of all the forms and cells it appears in.
* The docs folder contains the data sheet with more extensive description of how the data was gathered. It also contains csv tables with matrix layouts of the paradigms (similar to what we usually find in published sources) and a plot showing the distribution of each morph across most relevant grammatical categories.

## Additional information specific to Sinamkom Kom

* The official name of the village from which this data set is collected is Sinamkom, also according to the language consultants and the Aadhaar card (the identification document issued to the residents of India). For easier reference across and between PMST data sets, we use "komsinam" instead of "komsinamkom" as the language ID and name of the data set.

* Tone: Tone is unmarked, as tonal analysis is still pending.

* Mapping between database paradigm labels and Kom descriptive labels based on Aimol 2007:

    * Database label = Language-specific descriptive label
    * fut.aff = future affirmative
    * fut.neg = future negative
    * nfut.aff = simple (present) aspect
    * nfut.neg = simple (present) negative

* For elicitation, Meiteilon (the lingua franca of Manipur) was used. The Meiteilon forms used to elicit the four types of paradigms are exemplified here:

    * 1SG.FA: ei chatkani (I will go)
    * 1SG.FN: ei chatloi (I will not go)
    * 1SG.NFA: ei chatle (I go)
    * 1SG.NFN: ei chatte (I didn't go)

* Transcription: What is transcribed as \[a] may obscure a phonemic vowel length distinction or a distinction between \[a] and \[ə] (schwa). Since the phonology of the language (variety) is not yet described, for the time being, we only use \[a]. This issue is subject to further phonological analyses.

* Variation in this data set:

    a) Free variation between the first person object markers _a-_ and _ei-_ in 2/3>1 future negative scenarios: All four consultants interchangeably use _a-_ and _ei-_ and there seems to be no difference in meaning or anything else. Therefore both forms are tagged as "unspecified", e.g.:

    * 2PL-1PLE.FN
        * ei-hmu-mak-chei-ning (unspecified)
        * a-hmu-mak-chei-ning (unspecified)

    b) Optional plural: The third person plural marker _-hei_ in 1/2/3>3PL negative and affirmative paradigms is reportedly dropped by some speakers in informal contexts, i.e., while talking/refering/addressing to friends/peers/younger speakers. It is not clear whether indeed all cases of such optional plural marking are included in the database.

    * 2PL-3PL.FN
        * hmu-mak-hei-chei-ning (unspecified)
        * hmu-mak-chei-ning (optional\_plural)

    * 1SG-3PL.NFA
        * ka-hmu-hei (unspecified)
        * ka-hmu (optional\_plural)

    * 3SG-3PL.FA
        * a-hmu-sik-hei (unspecified)
        * a-hmu-sik (optional\_plural)

    c) Dialectal variation:

    1) -nung vs -ning-ung in 1PL>2/3 in future negative paradigm: The consultants report that some speakers might use -ning-ung, which may be borrowed from Standard Kom or other varieties. Therefore we have tagged it as "dialect variant"

        * 1PLE-2PL.FN
            * hmu-mak-chei-nung (unspecified)
            * hmu-mak-chei-ning-ung (dialect\_var)

        * 1PLE-3PL.FN
            * hmu-mak-hei-nung (unspecified)
            * hmu-mak-hei-ning-ung (dialect\_var)

    2) -che-ning vs. -tin, and -chei-ning vs. -tun in 3>2 in future negative: One speaker occassionally constructs forms with -tin instead of -che-ning and -tun instead of -chei-ning. The other three consulatants report that some speakers use these constructions, but they are also likely borrowed from Standard Kom.

        * 3PL-2SG.FN
            * hmu-mak-hei-che-ning (unspecified)
            * hmu-mak-hei-tin (dialect\_var)

        * 3SG-2PL.FN
            * hmu-mak-chei-ning (unspecified)
            * hmu-mak-tun (dialect\_var)

* Variation to follow up on in future research:

    a) 3SG-2SG.FN: a form /hmu-mak-cha-ning/ in addition to the regular form /hmu-mak-che-ning/ was reported

    b) 3PL-2PL.FN: /hmu-mak-hei-chui-ning/ in addition to the expected /hmu-mak-hei-chei-ning/ was reported

    c) 3PL-1SG.NFA: /ani-hmu/ in addition to the expected /an-hmu-eng/ was reported

    d) 1PL.INCL-3WG.FN: /hmu-mak-men/ in addition to the expected /hmu-mak-min/ was reported

## References

Aimol, Chongom Damrengthang. 2007. A Descriptive Grammar of Kom. PhD thesis. Canchipur: Manipur University.

Auderset, Sandra, Hunter L. Brown, Jonathan Reich, Pascal Gerber, Muhammad Zakaria, and Linda Konnerth. 2026. "A Database of Person Marking in South-Central Trans-Himalayan". *Journal of Open Humanities Data* 12 (1): 58. <https://doi.org/10.5334/johd.505>.

Kom, Karung Tarun. 2009. A Description of the Kom speech with special emphasis on variation. PhD thesis. Shillong: North-Eastern Hill University.