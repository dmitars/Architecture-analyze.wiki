Project can be built into executable jar with maven. 
### Keys
* -`-path`      : path to root folder of code to analyze
* `--threshold` : this parameter, if it is set, changes algorithm of classes splitting to another, based on probability of changes in class, if another class was changes (for example, probability of class Class1 to be changed if class Class2 was modified is 70%. Then Class1 and Class2 will be added to one component if --threshold >= 0.7. It allows users to approximately regulate number of components)
* `--points`    : classes, which are entry points of application (for example, Main in CLI projects, web controllers and so on). It is required for levels analyze
### Example of usage
`java -jar ./Analyzator-1.0-SNAPSHOT-jar-with-dependencies.jar --path="/home/dmitars/IdeaProjects/pdftojrxml/testproject2" --threshold=0.12
`