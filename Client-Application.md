* Environment: .NET
* Language: C#
* Technology: 
  * RazorPages
  * Entity Framework
* Packages:
  * Identity.EntityFrameworkCore v1.2.7
  * Microsoft.AspNetCore.Identity.UI v3.1.3
  * Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation v3.1.3
  * Microsoft.CodeAnalysis.Analyzers v3.0.0
  * Microsoft.Data.SqlClient v1.1.1
  * Microsoft.EntityFrameworkCore.SqlServer v3.1.3
  * Microsoft.EntityFrameworkCore.Tools v3.1.3
  * Microsoft.VisualStudio.Web.CodeGeneration.Design v3.1.2
* Requires:
  * FERPA Certified Server
# User Interface
* Apologies for certain pages with poor design.
## Overview Page
Visualize and summarize the many data collected by the client application. Due to time constraints, it was removed. Not a priority. 
To re-enable the page, remove the line option.Conventions.AddPageRoute("/Sections/Sections", ""); from the Starup.cs file.
## Sections Page
Display the list of sections which can be filtered by searching for the section’s name and by its archive status. Able to add a new section, edit a section, and archive/restore a section.
## Section Page
Display the list of students which are enrolled in that section. Students can be filtered by searching for the student’s name and academic standing. Able to enroll/remove students.
## Courses Page
Display the list of courses which can be filtered by searching for the course’s name and by its archive status. Able to add a new course, edit a course, and archive/restore a course.
## Course Page
Display the list of assignments for that course which can be filtered by searching for the assignment’s name and by its archive status. Able to add a new assignment, edit an assignment, and archive/restore an assignment.
## Students Page
Display the list of students which can be filtered by searching for the student’s name, their academic standing, and by their archive status. Able to add a new student, edit a student, and archive/restore a student.
## Student Page
Display details about the student and display the most recently submitted assignments and full history of assignment submissions. Able to override the assignment’s Academic Standing.

ToDo:
Display a full history of assignment submissions.
Allow instructor to override the assignment’s Academic Standing
## Student Submissions Page
Display list of all submissions of a student’s particular assignment. Able to download a submission from Github.

ToDo:
Download submission from Github.