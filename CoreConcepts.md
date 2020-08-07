The main goals of using the application is viewing, analysing and modifying contents of a P4K game resource file.
To achieve those goals, the application provides
 * views to navigate the P4k file contents (P4kFS from here on),
 * inspecting those contents with appropriate file viewers
 * extract files and directories from the P4kFS to the local file system
 * [future stuff]

# Extensibility

**Scope** is meant to be a collaborative endeavor. To allow developers to extend the application in certain areas, we provide a set of 'plugin' APIs or 'extension points'.
We want to be able to evolve the application as well as the extension points. Contributors should be able to create extensions without the need of altering the source code of the main application.

To achieve that, we use an approach that is widely used in software development to manage dependencies and reduce the coupling between the many different elements of the software. It is called Inversion of Control/Dependency Injection (IoC/DI).
I won't go into the details of the pattern but try to demonstrate the benefits of using it with an example.
