# Developer Tools: What They Do and When to Use Them

You do not need every developer tool. Choose tools based on the problem you are trying to solve.

This guide explains common categories and when each tool can help.

## 1. Code editors and IDEs

### Visual Studio Code

Website: https://code.visualstudio.com/

VS Code is a flexible editor. Extensions add language support, formatting, linting, and debugging integrations.

Use it when:
- You work across different languages.
- You want a lightweight editor with a customizable setup.
- You use the terminal and Git alongside your code.

Remember: you may still need to install a compiler, runtime, or SDK separately.

### Visual Studio

Website: https://visualstudio.microsoft.com/

Visual Studio is a full IDE with integrated project systems, debugging, and workloads.

Use it when:
- You work with C# and .NET.
- You develop C++ projects using its toolchain.
- You want an integrated Windows development environment.

VS Code and Visual Studio are separate products.

## 2. Version control: Git and GitHub

- Git: https://git-scm.com/
- GitHub: https://github.com/

Git records changes to files over time. It helps you compare versions, create branches, and recover earlier work.

GitHub hosts Git repositories and adds collaboration tools such as:
- Issues for tracking tasks and bugs.
- Pull Requests for proposing and reviewing changes.
- Discussions for community conversations.
- Actions for automating workflows.

Use Git even for personal projects. It is useful before you start collaborating with others.

## 3. API development and testing

An API allows software systems to communicate. For example, a weather app may request forecast data from a weather service.

### Postman

https://www.postman.com/

Postman helps you create HTTP requests, inspect responses, organize API collections, and test endpoints.

Use it when you need to:
- Send a GET or POST request.
- Add headers or request bodies.
- Inspect status codes and response data.
- Save requests for repeated testing.

### Insomnia

https://insomnia.rest/

Insomnia is another API client for designing and testing requests. Compare the available features and choose the workflow you prefer; you do not need both tools.

## 4. Databases

A database stores information so applications can retrieve and update it.

### SQLite

https://sqlite.org/

SQLite is a lightweight, file-based relational database. It is useful for learning SQL and for applications that do not need a separate database server.

### DB Browser for SQLite

https://sqlitebrowser.org/

A graphical application for viewing and editing SQLite database files.

### DBeaver

https://dbeaver.io/

A database client that supports multiple database systems. It can be useful when you work with more than one type of database.

Learn SQL basics before relying only on graphical tools.

## 5. Containers and development environments

### Docker

https://www.docker.com/

Docker helps package an application and its dependencies into containers so it can run in a more consistent environment.

Use it when:
- A project needs specific services or dependencies.
- You want a repeatable development environment.
- You need to run services such as a database locally.

Docker has a learning curve and uses system resources. You do not need it for every beginner project.

### Windows Subsystem for Linux (WSL)

https://learn.microsoft.com/en-us/windows/wsl/

WSL lets you run a Linux environment on Windows without setting up a traditional virtual machine.

Use it when:
- You want to learn Linux commands.
- A development guide expects a Linux shell.
- You need Linux command-line tools while staying on Windows.

## 6. Documentation and learning

- DevDocs: https://devdocs.io/ — browse documentation for many languages and tools.
- MDN: https://developer.mozilla.org/ — a strong reference for web technologies.
- Roadmap.sh: https://roadmap.sh/ — explore learning paths.
- Stack Overflow: https://stackoverflow.com/ — search for programming questions and answers.

When reading an answer online, check whether it applies to your language and library version. Test important suggestions instead of copying commands blindly.

## 7. Practice platforms

- Exercism: https://exercism.org/ — language-focused exercises and practice.
- Codewars: https://www.codewars.com/ — programming challenges.
- HackerRank: https://www.hackerrank.com/ — practice in several technical areas.

Practice platforms help with specific skills, but they do not replace building complete projects.

## 8. How to choose a tool

Before installing something, ask:

1. What problem am I trying to solve?
2. Does my current editor or operating system already support it?
3. Is the tool maintained and available from an official source?
4. Does it fit my device and available resources?
5. Do I understand what permissions or access it requires?

## 9. Basic safety habits

- Download software from its official website or trusted package manager.
- Check extension publishers and reviews before installing.
- Never upload API keys, passwords, tokens, or private configuration files to a public repository.
- Be careful when running scripts or commands copied from unknown sources.
- Read license terms before using third-party code in a project.

---

*Arab Developers — Learn. Build. Connect.*
