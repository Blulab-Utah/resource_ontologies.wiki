# Creating Modifiers Manually #
## Creating Modifier Class ##

## Creating a Lexical Item ##



# Copying Modifiers from Modifier Ontology #
1. Clone and fork the [copyModifierClasses](https://github.com/Blulab-Utah/knowledgeAuthor/tree/master/src/main/java/edu/utah/blulab/knowledgeAuthor) Java class from GitHub.
2. Run the method with the following command line arguments:
- /direct/pathname/to/local/owl/file
- Each ConText.owl class that you would like to copy Modifier values from (e.g. "http://blulab.chpc.utah.edu/ontologies/v2/ConText.owl#Certainty", "http://blulab.chpc.utah.edu/ontologies/v2/ConText.owl#Experiencer", etc.) on a separate line.