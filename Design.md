# Design Patterns Justification
## Observer Pattern
The Game class needs to share its state with the Logger and ReportWriter classes so that they can write this state information to files. The observer design pattern allows the Game class to share its state without needing to know about these classes. This reduces coupling between the subject (Game) and the observers (Logger and ReportWriter) while allowing future observers to be added without violating the open-closed principle. The use of the EventManager class isn’t necessary for this pattern but allows for greater separation of responsibilities, allows for easy support of multiple event types, further decouples the subject from the observers and allows for easier extension and maintenance of the code.

## Strategy Pattern
This pattern was used to implement two things: reading from a file and writing to a file. The application needs to support reading from a CSV, JSON or XML file and writing to a CSV, DOCX, PDF or TXT file. Classes were implemented for reading (CSVReader, JSONReader, XMLReader) and classes were implemented for writing (CSVWriteStrategy, DOCXWriteStrategy, PDFWriteStrategy, TXTWriteStrategy). The strategy pattern was used for these two groups of classes because the classes in each group have the same goal as the other classes in the group but achieve this goal in different ways. The two groups of classes were made to implement shared interfaces (Reader and WriteStrategy respectively) so that the classes could be used interchangeably by clients. This enables loose coupling and helps the application adhere to the open-closed principle.

## Factory Method Pattern
The factory method design pattern was used to produce objects implementing the WriteStrategy interface. The application supports writing to different file formats and writes to at least two different formats during its runtime. The factory method design pattern allows the application to work without needing to know the exact file formats it should support beforehand. Additionally, this design pattern supports easy extension of the code. Overall, the implementation of the factory method design pattern allows for the loose coupling, adherence to the single responsibility principle and adherence to the open-closed principle.


# SOLID Application
## Single Responsibility Principle
The single responsibility principle was adhered to by designing the application to ensure that each class had one and only one responsibility. The use of the implemented design patterns assisted this. 

## Open-Closed Principle
The open-closed principle was adhered to through the use of the implemented design patterns. These design patterns introduced the loose coupling of the system’s components using interfaces. This means that client classes don’t have to directly use the classes that implement these interfaces but can instead use the interfaces themselves and substitute classes as necessary. As a result, new behaviours can be added without modifying existing code. 

## Liskov's Substitution Principle
There are no superclasses in the application so the program automatically adheres to Liskov’s substitution principle. 

## Interface Segregation Principle
The interface segregation principle was adhered to as no client was forced to depend on an interface that they do not use. All classes that implement an interface require all methods specified by that interface.

## Dependency Inversion Principle
The dependency inversion principle was adhered to through the use of interfaces. High-level modules do not depend on low-level modules but instead depend on the interfaces these low-level modules implement. 