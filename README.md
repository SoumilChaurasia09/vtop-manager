# VIT Bhopal Academic & Course Manager (V-TOP)

## 1. Introduction to the Project

The **VIT Bhopal Academic & Course Manager (V-TOP)** is a console-based Java SE application built to handle student and course records efficiently. It integrates both fundamental OOP concepts and advanced Java features, including NIO.2, Streams, and the modern Date/Time API.  

### Main Highlights:
- **Student Module:** Add, display, and review student information and transcripts.  
- **Course Module:** Add and display courses offered by different schools at VIT Bhopal.  
- **Enrollment & Results:** Enroll students, apply credit limit rules, assign grades, and generate transcripts.  
- **File Operations:** Export records to CSV and create timestamped backups.  

---

## 2. Running the Application

### Requirements
- **Java JDK:** Version 17 or above.  
- **IDE:** VS Code (with Java Extension Pack) or Eclipse.  

### Execution Steps
1. **Download the Code:** Save the source files in a folder on your computer.  
2. **Open in IDE:** Import the project into VS Code or Eclipse.  
3. **Enable Assertions (Important):**  
   - **VS Code:** Add `"vmArgs": "-ea"` in `.vscode/launch.json`.  
   - **Eclipse:** Navigate to `Run → Run Configurations → Arguments`, then add `-ea` under VM arguments.  
4. **Run the Main Program:** Execute the `CCRMApplication.java` file.  

---

## 3. Java Fundamentals Covered

### 3.1. Java Timeline
- **1995:** Java 1.0 launched by Sun Microsystems.  
- **1998:** J2SE 1.2 introduced the Collections Framework.  
- **2004:** J2SE 5.0 added Generics, Enums, and Annotations.  
- **2014:** Java SE 8 introduced Lambdas, Streams, and the new Date/Time API.  
- **2018:** Java SE 11 became an LTS release.  
- **2021:** Java SE 17, the latest LTS, added Sealed Classes.  

### 3.2. Java Editions Compared

| Edition | Environment | Use Case |
| :--- | :--- | :--- |
| **Java ME** | Low-resource devices (IoT, legacy mobiles) | Embedded systems, older apps. |
| **Java SE** | Desktops, servers | General programming (used in this project). |
| **Java EE** | Large distributed systems | Web servers, enterprise apps. |

### 3.3. JDK, JRE, and JVM Explained
- **JVM (Java Virtual Machine):** Executes Java bytecode across platforms.  
- **JRE (Java Runtime Environment):** Provides JVM and core libraries to *run* applications.  
- **JDK (Java Development Kit):** Includes the JRE, compiler, debugger, and tools for *developing* Java programs.  

**Workflow:** Developer writes code with **JDK**, compiles it into bytecode (`.class`), which is executed by **JVM**. End-users only need **JRE** to run applications.  

---

## 4. Setup & Installation (Screenshots Placeholder)

---

## 5. Mapping Syllabus Topics to Code

| Concept | Implementation in Project |
| :--- | :--- |
| **Packages** | Project structure under `edu.ccrm.*`. |
| **Encapsulation** | `Person.java` – private/protected fields with getters/setters. |
| **Inheritance** | `Student.java`, `Instructor.java` extend `Person.java`. |
| **Abstraction** | `Person.java` is abstract with `getProfileDetails()`. |
| **Polymorphism** | `ConsoleManager.printTranscript()` uses overridden methods. |
| **Singleton Pattern** | `AppConfig.java`. |
| **Builder Pattern** | `CourseBuilder.java`. |
| **Custom Exceptions** | `MaxCreditLimitExceededException.java`, `DuplicateEnrollmentException.java`. |
| **Exception Handling** | `ConsoleManager.enrollStudent()` with `try-catch`. |
| **File I/O (NIO.2)** | `BackupService.java`. |
| **Streams API** | `EnrollmentService.enrollStudent()` with `anyMatch()`. |
| **Date/Time API** | `Enrollment.java` uses `LocalDate.now()`. |
| **Interfaces** | `IStudentService.java`. |
| **Enums** | `Grade.java` with grade points. |
| **Lambdas** | `EnrollmentService.assignGrade()`. |
| **Recursion** | `RecursiveFileUtil.java`. |
| **Arrays & Utilities** | `ConsoleManager.printTranscript()` with `Arrays.sort()`. |
| **Assertions** | `EnrollmentService.enrollStudent()` uses `assert`. |
| **Labeled Break** | `ConsoleManager.start()` exits loop with `break mainLoop;`. |
