When a course section goes live, the client application will create a unique watermarked version of an assignment for each individual student registered for that course section. When a student submits their source code, the anti-cheat tool will be able to determine if any of the watermarking have been tampered with or if the student has copied code from another source.

Todos:
1. When a course section goes live: 

    a. Create a Github repository for each student for the course section they are in. Example for repo name: CS2420_Summer2020_John_Doe

    b. Create directories in Github repository for each assignments

    c. Create a unique watermarked version of all the assignments for each individual student registered for that course section and push it to the respected Github repository and directory.

2. When a student is added to a live course section:

    a. Create a Github repository for that student for the course section they were added to.

    b. Create directories in Github repository for each assignments

    c. Create a unique watermarked version of all the assignments for the added student for that course section and push it to the respected Github repository and directory.

3. When an assignment is added to a live course section:

    a. Create directory in all Github repositories for each individual student for the added assignment.

    b. Create a unique watermarked version of the added assignment for each individual student registered for the course section and push it to the respected Github repository and directory.

Note: We currently have a prototype for the watermarking in C++. However, it would be recommended to be rewritten in C# since the client application is done using .NET.
