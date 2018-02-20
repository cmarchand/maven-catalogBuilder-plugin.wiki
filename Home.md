# catalogBuilder-maven-plugin

This project is a maven plugin that generates an XML catalog used to resolve URIs that reference resources inside dependencies.

Since 2018-02-20, you should not use anymore [releases 1.X](Releases-1.x). Release 2 changes URI patterns, and declares a URI scheme `dependency://` that denotes a resource inside a dependency.