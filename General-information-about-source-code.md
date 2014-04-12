Here you can put any peace of information important to share or to remember.

Meaning of **symbols** in log file can be achieved in class (thank you Joffrey for sharing :-))):

    /edu.illinois.codingtracker.operations/src/edu/illinois/codingtracker/operations/OperationSymbols.java

Where to find **log-file**? In a workspace of your eclipse with the plugin you can find it in following path (thanks Matías :-)):

    .metadata/.plugins/edu.illinois.codingspectator.data/1.0.0.qualifier/codingtracker

**Listener** waits for an user interaction and then it triggers an action (like store the action to a log file). Where to find listeners? You can find listeners inside package:

`\edu.illinois.codingtracker.recording\src\edu\illinois\codingtracker\listeners\*.java`

While processing the log file to convert to CSV (comma delimited format) so that it is legible, certain operations stored in the log file are discarded by the converter. To determine which operations stored in the log will be stored in the CSV, the converter uses a static list that contains .class filenames referring to a type of operation (defined in the package `/edu.illinois.codingtracker.operations`). E.g. UpdatedFileOperation.class. This should be kept in mind when we want to add new functionality to the plug-in. The static list is located in the UserOperationEvent class.
`\edu.illinois.codingspectator.logstocsv`