# Classy Craft – UML Modeling Desktop Application

## 📌 Project Overview
**Classy Craft** is a robust desktop application developed as part of the **"Software Design"** curriculum. Built using the **Java Maven framework**, the primary goal of this project was to implement and master complex software design patterns within a strictly structured **MVC (Model-View-Controller)** architecture.

While the interface allows for the intuitive creation of **UML Class Diagrams**, the underlying engine is a showcase of clean code principles, ensuring a scalable and maintainable codebase for architectural visualization.

---

## 🏗️ Architectural Design Patterns
The core strength of Classy Craft lies in its rigorous application of behavioral, creational, and structural design patterns:

* **Singleton:** Ensures centralized management of the application state and configuration.
* **Observer:** Facilitates real-time UI updates whenever the underlying class model changes.
* **State Pattern:** Manages various editing modes (e.g., *Select, Add Class, Link, Delete*) to ensure contextual behavior.
* **Command Pattern:** Provides a sophisticated **Undo/Redo** functionality by encapsulating every user action as an object.
* **Composite Pattern:** Handles the hierarchical nature of diagrams, allowing groups of elements to be treated as a single entity.
* **Factory Method:** Decouples the creation of different diagram elements (Classes, Interfaces, Enums) from the main application logic.

---

## 🛠️ Key Functionalities
The application provides a comprehensive toolkit for software architects and developers:

### **1. Project Management**
* **Organize:** Group multiple diagrams into unified projects.
* **Persistence:** Save progress and continue working on models later.

### **2. Class Modeling & Editing**
* **Create & Customize:** Add classes with specific attributes, methods, and visibility modifiers.
* **Visual Refinement:** Move components, edit colors, change text, and center the map around a specific central class.
* **Templates:** Create and apply custom templates to maintain a consistent visual style.

### **3. Relationship Mapping**
* Draw logical associations, dependencies, and inheritance links between components to define a clear system hierarchy.

### **4. Export Options**
* **Image Export:** Save the final diagram as a high-quality image for documentation.
* **Project Export:** Export the entire workspace for future collaboration.

---

## 🚀 Execution & Technical Requirements
Classy Craft is a standalone desktop utility. To run the application, follow these steps:

1.  **Clone the repository** to your local machine.
2.  **Open the project** in a professional IDE (IntelliJ IDEA is recommended).
3.  **Resolve Maven dependencies** (check the `pom.xml` file).
4.  **Run the application** by executing the `AppCore.java` file.

---

*Developed as a university project for the "Software Design" course.*
