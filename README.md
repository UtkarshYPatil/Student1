# Student 1 - FSD-II Practical Exam

## Program 1 (E09): Display Student Data Using JSTL Core Tags

Folder: `Student1_P1`

Create a JSP page that displays a collection of student records supplied by a servlet. Use JSTL Core tags: c:forEach to iterate through records, c:if to conditionally display a message, c:choose/c:when/c:otherwise to show a category or alternate message, and c:out to display values. Show a friendly message when the collection is empty. Avoid Java scriptlets in the JSP.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).

## Program 2 (H06): Database-Backed Student Registration Web Application

Folder: `Student1_P2`

Build a Maven-based Java web application that registers students through a JSP/HTML form and stores records in MySQL using Servlet and JDBC. Collect roll number, name, gender, course, semester, email and city. Use a separate database connection utility and PreparedStatement. Validate mandatory fields, email format and duplicate roll numbers. Use a course dropdown and RequestDispatcher to show a success dashboard or a failure page with a meaningful error and return link. Apply basic CSS and organize the application using model/DAO, servlet/controller and JSP/view layers.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).

Database: MySQL `fsd2` (user `root`, password `root@123`, change in `DBConnection.java`). Create the tables with `src/main/resources/schema.sql` if present, otherwise the program creates them.
