# Creating Annotation Variables #
1. To create an Annotation Variable, open up the Annotation subclass hierarchy in the Classes Tab.
2. Choose the best subclass category (e.g. Condition, DiseaseDisorder, MedicationStatemet, etc.) for your annotation variable.
3. Click on the "Create Subclass" icon in Protege and name your annotation variable (e.g. "Recurrent malignant melanoma mention").
4. Next, define the components that make up the variable (i.e. define the anchor, the annotation variable type and the set of modifiers) by adding equivalence axioms to the class by clicking the "+" next to "Equivalent To". For example, the "Recurrent malignant melanoma mention" Annotation Variable class would have the following equivalence axioms:

- `hasAnnotationType some MentionAnnotation` (required)
- `hasAnchor some 'Recurrent Malignant Melanoma'` (required)
- `hasCertainty some (DefiniteExistence_Certainty or ProbableExistence_Certainty)`
- `hasExperiencer some Patient_Experiencer`
- `hasTemporality some Overlap_DocTimeRel`


# Linking Annotation Variables to Other Annotation Variables #
To link one Annotation Variable to another, you can add an equivalence axiom using one of the object properties under "hasRelation".