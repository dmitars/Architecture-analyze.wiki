Welcome to the Architecture-analyze wiki!

It is a project, which is aimed to help programmers to find architecture vulnerabilities and problems, show complete list of metrics and other useful things, which will help in combining classes, methods splitting and so on.

It have next features:
* Search of cyclic dependencies in project on classes and packages levels
* Calculation of some common metrics for all classes and project:
  1. Cyclomatic complexity
  2. Abstractness
  3. Coherence
  4. Afferent Coupling
  5. Efferent Coupling
* Search of possible splitting of classes into components (for example, modules) using two different algorithms
* Split classes into levels, which is very useful to add any features (for example, your are not sure, which level or classes should contain a new logic (controllers, views, utils and others). This option will show you list of classes on every level, so you can see where similar logic is situated and how it is linked to your project)