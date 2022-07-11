Project can be built into executable jar with maven. 
### Keys
-p, --path      : path to root folder of code to analyze
-t, --threshold : this parameter, if it is set, changes algorithm of classes splitting to another, based on probability of changes in class, if another class was changes (for example, probability of class Class1 to be changed if class Class2 was modified is 70%. Then Class1 and Class2 will be added to one component if --threshold >= 0.7. It allows users to approximately regulate number of components)
