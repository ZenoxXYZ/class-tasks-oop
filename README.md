# Java OOP Class Tasks

Java class tasks, assignments, and practice exercises for the Object-Oriented Programming theory course in Software Engineering (SWE), Institute of Information and Communication Technology (IICT), Shahjalal University of Science and Technology (SUST).

## Repository structure

- `Class-Tasks/` — independently completed classroom exercises, organized by task.
- `Assignments/` — independently completed course assignments.
- `Practice/` — independently completed Java OOP practice.
- `Reference-Tasks/` — source attribution and permission status for external reference exercises; imported Java files belong here only after redistribution is authorized.

## Working with Java

Install a Java Development Kit (JDK) and verify `java -version` and `javac -version`. VS Code can open this repository as a folder.

From the folder containing an exercise, compile its actual filename and run the class containing `public static void main(String[] args)`:

```powershell
javac FileName.java
java MainClassName
```

Replace these placeholders with the exercise's filename and entry class. Exercises without a `main` method are not standalone programs. For packaged sources, compile from the package root with `javac -d out path\to\FileName.java` and run with `java -cp out package.name.MainClassName`.

Compile unrelated exercises separately: different exercises may reuse class names. Preserve source filenames and package declarations. Compiled files and build outputs are ignored by Git.

## Reference source and authorship

The proposed reference source is [ArijitRoy24/OOP](https://github.com/ArijitRoy24/OOP), maintained by GitHub user ArijitRoy24. Its exercises must be credited to their original author(s), and must not be presented as independently completed coursework.

At inspected commit `fdfa2954a83dcd3a7e01366d8168db87540ff561`, the source contains 35 Java files, but no license or redistribution permission statement was found. No reference Java files have been imported. Author permission is required before copying and publishing them. See [Reference-Tasks/README.md](Reference-Tasks/README.md) for the inspection record.

This repository is maintained for academic learning and coursework.
