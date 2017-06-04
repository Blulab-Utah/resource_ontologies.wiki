Anchors represent all of the named entities an NLP should extract from text. They are represented as classes in the domain ontology.

# Creating Anchors Manually #
It is best to map your anchors to a controlled vocabulary for help with common synonyms and other lexical variants. We recommend using the [UTS browser](https://uts.nlm.nih.gov).

1. Open/Click on the Classes Tab in Protege.
1. Navigate to the Anchor class (owl:Thing -> Lexicon -> Anchor) and click on the class.
2. In Protege, click the Add subclass button.
3. Type in a unique name for the named entity and click OK.
4. Once the class has been created, click on the new class if it is not already highlighted. In the Annotations viewer, click on the +.
5. Click on the annotation property "preferredTerm" in the left panel. On the right, type in the preferred term for the concept. You can also select the language under the text box (optional). Click OK.
6. Repeat steps 4 & 5 for any synonyms, misspellings, regular expressions, subjective expression, codes, and or alternate codes that are related to the concept.

**NOTE: You must provide at least one preferredTerm for proper NLP extraction.**


# Creating Anchors Using NobleCoder #
You must download and install terminologies in [NobleCoder](http://noble-tools.dbmi.pitt.edu) based on instructions on the website. 
1. Open NobleCoder.
2. In the menu, click on File -> Export.
3. In the Terminology Exporter, TODO...


# Creating Compound Anchors #
If you have a concept that cannot be found in an existing terminology but consists of more than one concept found in a terminology (e.g. "recurrent malignant melanoma"), you can add the two concepts (e.g. "Recurrence" and "Malignant Melanoma") as anchors and then link them together to form a compound anchor.

1. Add the two concepts as anchors (see above).
2. Create a subclass of the CompoundAnchor class representing the compound anchor (e.g. "Recurrent Malignant Melanoma").
3. In the annotations viewer, click on the +.
4. In the left hand panel, click on "preferredTerm". On the right, type in the preferred term. You can also select the language under the text box (optional). Click Ok.
5. Repeat step 4 for any misspellings, synonyms, codes, alternate codes, regular expressions or subjective expressions related to the compound anchor.
6. In the annotations viewer, click on the +.
7. In the left hand panel click on "widowSize". In the right side panel, enter in an integer representing how many tokens may exist in between the two terms (e.g. if the window size is set to 6, the term "Recurrence" and the term "Malignant Melanoma" must occur within 6 word tokens of each other).
8. To link the two anchor terms, you will need to add an equivalence restriction to the class. Click on the + next to "Equivalent To" to add the appropriate expression below.

## To Create An Ordered Compound Anchor ##
An ordered compound anchor specifies the specific order of concepts (e.g "Recurrence" must occur before "Malignant Melanoma").

9. Type in Class Expression Editor, `hasCompoundArgument1 some <Anchor Class1>`.
10. Repeat previous step up to a total of five times changing the property hasCompoundArgument# to order the classes appropriately. For example, the Compound Anchor, "Recurrent Malignant Melanoma" class would have the following restrictions:
- `hasCompoundArgument1 some "Recurrence"`
- `hasCompoundArgument2 some "Malignant Melanoma"`

## To Create An Unordered Compound Anchor ##
An unordered compound anchor specifies concepts that may occur in any order.

9. Type in Class Expression Editor, `hasCompoundArgument some <Anchor Class>`.
10. Repeat previous step for all all compound anchor arguments. For example, the Compound Anchor, "Recurrent Malignant Melanoma" class would have the following restrictions:
- `hasCompoundArgument some "Recurrence"`
- `hasCompoundArgument some "Malignant Melanoma"`