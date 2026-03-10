Project Overview
Classy Craft is a robust desktop application developed as part of the "Software Design" curriculum. Built using the Java Maven framework, the primary goal of this project was to implement and master complex Software Design Patterns and the MVC (Model-View-Controller) architecture.

While the interface allows for the intuitive creation of UML Class Diagrams, the underlying engine is a showcase of clean code principles and architectural patterns, ensuring a scalable and maintainable codebase.

Architectural Design Patterns
The core strength of Classy Craft lies in its rigorous application of behavioral, creational, and structural design patterns:

Singleton: Ensures centralized management of the application state and configuration.

Observer: Facilitates real-time UI updates whenever the underlying class model changes.

State Pattern: Manages the various editing modes (e.g., Select, Add Class, Link, Delete) to ensure contextual behavior.

Command Pattern: Provides a sophisticated "Undo/Redo" functionality by encapsulating every user action as an object.

Composite Pattern: Handles the hierarchical nature of diagrams, allowing groups of elements to be treated as a single entity.

Factory Method: Decouples the creation of different diagram elements (Classes, Interfaces, Enums) from the main application logic.

Key Functionalities
The application provides a comprehensive toolkit for architectural visualization:

Project Management: Users can organize multiple diagrams into unified projects.

Class Modeling: Create and customize classes, including attributes, methods, and visibility modifiers.

Relationship Mapping: Draw logical associations, dependencies, and inheritance links between components.

Serialization & Export: Users can save progress for future editing, export diagrams as high-quality images, or define custom reusable templates for future projects.

Execution & Technical Requirements
Classy Craft is a standalone desktop utility. To run the application:

Clone the repository.

Open the project in an IDE (IntelliJ IDEA or VS Code).

Ensure Maven dependencies are resolved.

Execute the AppCore.java file to launch the GUI.
