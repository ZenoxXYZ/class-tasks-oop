# Java OOP Class Tasks

Java class tasks, assignments, and practice exercises for the Object-Oriented Programming theory course in Software Engineering (SWE), Institute of Information and Communication Technology (IICT), Shahjalal University of Science and Technology (SUST).

## Repository structure

- `Class-Tasks/` — classroom exercises, organized by task.
- `Assignments/` — course assignments.
- `Practice/` — Java OOP practice.
- `Reference-Tasks/` — Java problems, organized in their original exercise folders.

## Working with Java

Install a Java Development Kit (JDK) and verify `java -version` and `javac -version`. VS Code can open this repository as a folder.

From the folder containing an exercise, compile its actual filename and run the class containing `public static void main(String[] args)`:

```powershell
javac FileName.java
java MainClassName
```

Replace these placeholders with the exercise's filename and entry class. Exercises without a `main` method are not standalone programs. For packaged sources, compile from the package root with `javac -d out path\to\FileName.java` and run with `java -cp out package.name.MainClassName`.

Compile unrelated exercises separately: different exercises may reuse class names. Preserve source filenames and package declarations. Compiled files and build outputs are ignored by Git.

This repository is maintained for academic learning and coursework.
