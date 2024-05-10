# Project Overview
UTD Courses is a database project designed to manage and streamline access to course information for the University of Texas at Dallas (UTD). This project leverages a relational database management system using MySQL to efficiently store, retrieve, and manage course-related data.\
\
The core objective of UTD Courses is to provide a robust platform that facilitates easy access to detailed course descriptions, prerequisites, scheduling information, extra curricular, internships, and housing options.\
\
Utilization of entity-relationships (ER) modeling, this project provides a clear visual representation of the database structure. The schema diagram further refines the model by detailing the specific structure of the database tables including constraints and relationships.\
\
The database is populated with realistic data representing typical university courses, faculty, departments, and class schedules.

# Entity Dictionary
1. Entity: Admin\
   1.1 Description: A person who manages and ensures a productive learning environment.\
   1.2 Attributes:
     * Salary - double
     * SSN - int
     * Primary Key: SSN
2. Entity: Courses\
  2.1 Description: A series of classes that relate to a major.\
  2.1 Attributes:
    * CourseID - int
    * Date - Date (mm/dd/yyyy)
    * Location - varchar(32)
    * Pre_req - varchar(64)
    * Time - Time(hr:min)
    * Type_of_Class - varchar(32)
    * Primary Key: CourseID
3. Entity: Extra_Curriculum\
  3.1 Description: On campus/off campus organizations and roles/opportunities that are available for the students to participate in outside of their mandatory coursework.\
  3.2 Attributes:
    * Description - varchar(16)
    * OrganizationID - int
    * Type - varchar(16)
    * Primary Key: OrganizationID
4. Entity: Finances\
   4.1 Description: Includes the subclasses Grants, Loans, Scholarships, and Pocket. Payment Method for education.\
   4.2 Attributes:
     * Amount - double
     * Payment_Plan - varchar(16)
     * PaymentID - int
     * Primary Key: Payment ID
5. Entity: Financial_Plan\
   5.1 Description: Students plan their finances to achieve and maintain financial stability.\
   5.2 Attributes:
     * FPID - int
     * List - varchar(200)
     * Type - varchar(120)
     * Primary Key: FPID
6. Entity: GPA\
   6.1 Description: Grade Point Avg that determines the student’s academic success, changing every term based on the student’s class success.\
   6.2 Attributes:
     * GID - double
     * Good_Standing - boolean
     * Primary Key: GID
7. Entity: Grants\
   7.1 Description: Amount of financial aid provided by a foundation either by the state or federal government for the student’s education.\
   7.2 Attributes:
     * PaymentID - int
     * State_Federal - varchar(32)
     * Primary Key: PaymentID
8. Entity: Housing\
   8.1 Description: A living space where one sleeps, eats, and lives.\
   8.2 Attributes:
     * Address - varchar(120)
     * Contracts - varchar(120)
     * Roommate - int
     * Type - varchar(32)
     * Primary Key: Address
9. Entity: Internship\
   9.1 Description: A work experience opportunity for a student to gain practice hands-on learning through a company. The internship allows a student to grow in their field of study and it can be paid or unpaid.\
   9.2 Attributes:
     * CompanyID - int
     * Field - varchar(120)
     * Paid_unpaid - boolean
     * Primary Key: CompanyID
10. Entity: Loans\
    10.1 Description: The amount of money lended by a private institution to a student in order to pay for their education. This is a borrowed amount that is expected to be paid back by the student in the future along with a calculated interest.\
    10.2 Attributes:
       * Interest - double
       * PaymentID - int
       * Primary Key: PaymentID
11. Entity: Major\
    11.1 Description: The area of study on which you focus while pursuing a degree.\
    11.2 Attributes:
       * MID - int
       * Title - varchar(124)
       * Type - varchar(124)
       * Primary Key: MID
12. Entity: People\
    12.1 Description: Human beings of the homosapien species.\
    12.2 Attributes:
       * Age - int
       * Ethnicity - varchar(32)
       * Gender - varchar(32)
       * Name - varchar(64)
       * SSN - int
       * Primary Key: SSN
13. Entity: Pocket\
    13.1 Description: Out of pocket payment method used for education.\
    13.2 Attributes:
       * Payment ID - int
       * Payment_Method - varchar(32)
       * Primary Key: Payment ID
14. Entity: Professor\
    14.1 Description: One who teaches a specific course in the field in which they specialize.\
    14.2 Attributes:
       * Salary - double
       * SSN - int 
       * Primary Key: SSN
15. Entity: Rating\
    15.1 Description: A rating/feedback system for the professor by the students who took their course.\
    15.2 Attributes:
       * Course - varchar(32)
       * Feedback - string
       * Professor - varchar(64)
       * RID - int
       * Year - int
       * Primary Key: RID
16. Entity: Schedule\
    16.1 Description: The timetable that lists the timing of each course that a student takes, as well as the duration of the course.\
    16.2 Attributes:
       * Semester - varchar(32)
       * Session - varchar(32)
       * SID - int
       * Primary Key: SID
17. Entity: Scholarships\
    17.1 Description: A financial aid award that can be used to award a student to support their education tuition for a period of time.\
    17.2 Attributes:
       * Duration - Date
       * Payment ID - int
       * Primary Key: Payment ID
18. Entity: Student\
    18.1 Description: Someone who’s pursuing a degree at an institution.\
    18.2 Attributes:
       * SSN - int
       * Status - varchar(64)
       * StudentID - varchar(16)
       * Year - Date
       * Primary Key: SSN, StudentID


# Relation Dictionary

1. Relation: Include
  * Description: Major included courses for the students to enroll in.
  * Entities: Courses, Majors
  * Participation: Partial Majors to Partial Courses
  * Cardinality: Many Majors to Many Courses
2. Relation: Live
  * Description: People required housing to live in.
  * Entities: Housing, People
  * Participation: Partial Housing to Partial People
  * Cardinality: Many People to One Housing
3. Relation: participate
  * Description: People attend the classes that they are enrolled in.
  * Entities: Major, People
  * Participation: Partial Major to Partial People
  * Cardinality: Many Majors to Many People
4. Relation: Pay
  * Description: A student pays their own cost of attendance.
  * Entities: Student, Finances
  * Participation: Partial Student to Partial Finances
  * Cardinality: One Student to One Finances
5. Relation: Plan
  * Description: Finances require financial planning to determine how students will pay for their education.
  * Entities: Finances, Financial_Plan
  * Participation: many financial plans to many students
  * Cardinality: Many Students to Many Financial Plans.
6. Relation: Planning
  * Description: Courses are planned and operated by the given schedule. Students use the schedule to design the courses in their own schedule.
  * Entities: Courses, Schedule
  * Participation: Partial Courses to Total Schedule
  * Cardinality: Many Courses to One Schedule
7. Relation: rate
  * Description: Students rate the courses that they have attended. Therefore, each course has a rating.
  * Entities: People, Rating
  * Participation: Partial People to Total Rating
  * Cardinality: Many People to Many ratings
8. Relation: Requirement
  * Description: Each major has certain requirements that must be met for the student to graduate with their degree. These requirements include a good GPA standing, an internship, and involvement in extracurricular activities.
  * Entities: Major, GPA, Internship, Extra_Curriculum
  * Participation:Partial Major to Partial GPA to Partial Internship to Partial Extracurriculars
  * Cardinality: 1:1:N:N, One Major to One GPA to Many
  * Internships to Many Extracurriculars

# Schema Dictionary
1. Name: Admin
* Description: A person who manages and ensures a productive learning
environment.
* FK_SSN: Int, A 9-digit number for the student’s social security
number.
* Salary: Double, The amount of money paid to an employee per year
for working.
* Foreign Key: FK_SSN references People.SSN
* Primary KeY: Fk_SSN
2. Name: Courses
* Description: A series of classes that relate to a major.
* CourseID: Varchar(16), The course prefix and course number for a course.
* Date: Date, The days the course meets.
* Location: Varchar(64), The building, floor, and room number where the course takes place.
* Pre_req: Varchar(64), The courses required to have already taken before enrolling in the course.
* Time: Time, The time the course meets.
* Type_of_Class: Varchar(32), The instruction method of the course.
3. Primary Key: CourseID
* Name: Extra_Curriculum
* Description: On campus/off campus organizations and roles/opportunities for the students to participate in outside of their mandatory coursework.
* Description: Varchar(64), An explanation of the extracurricular activity.
* OrganizationID: Int, An identifier for the organization.
* Type: Varchar(16), The type of extracurricular activity that a student participates in.
* Primary Key: OrganizationID
4. Name: Finances
* Description: Includes the subclasses Grants, Loans, Scholarships, and Pocket. Payment method for education.
* Amount: Double, The cost of attendance paid for.
* PaymentID: Int, An identifier for the payment made.
* Payment_Plan: Varchar(16), The payment plan a student may choose to enroll in.
* Primary Key: PaymentID
5. Name: Financial_Plan
* Description: Students plan their finances to achieve and maintain financial stability.
* FPID: Int, An identifier for the financial planning.
* List: Varchar(200), A catalog of available financial opportunities.
* Type: Varchar(120), The category of financial opportunity.
* Primary Key: FPID
6. Name: GPA
* Description: Grade point average that determines the student’s academic success, changing every semester based on the student’s course success.
* GID: Double, An identifier for the student’s GPA.
* Good_Standing: Boolean, Whether or not the student is in good academic standing.
* Primary Key: GID
7. Name: Grants
* Description: The amount of financial aid provided by a foundation, either by the state or federal government for the student’s education.
* FK_PaymentID: Int, An identifier for the payment made.
* State_Federal: Varchar(32), The state/federal grant(s) given to a student.
* Foreign Key: FK_PaymentID references Finances.PaymentID
* Primary Key:FK_PaymentID
8. Name: Housing
* Description: A living space where one sleeps, eats, and lives.
* Address: Varchar(120), The location of the place of residence.
* Contracts: Varchar(120), An agreement a student signs before moving into a living space.
* Roommate: Int, The number of roommates a student has.
* Type: Varchar(32), The type of living space.
* Primary Key: Address
9. Name: Include
* Description: Major included courses for the students to enroll in.
* FK_CourseID: Varchar(16), The course prefix, floor, and room number where the course takes place.
* FK_MID: Int, An identifier for the major.
* Primary Key: FK_CourseID, FK_MID
* Foreign Key: FK_CourseID references Courses.CourseID
* Foreign Key: FK_MID references Major.MID
10. Name: Internship
* Description: A work experience opportunity for a student to gain practice hands-on learning through a company. The internship allows a
student to grow in their field of study, and it can be paid or unpaid.
* CompanyID: Int, An identifier for the company.
* Field: Varchar(120), The career field of the internship.
* Paid_unpaid: Boolean, Whether or not the internship is paid.
* Requirements: Varchar(120), Conditions of the internship at a company.
* Primary Key: CompanyID
11. Name: Live
* Description: People require housing to live in.
* FK_Address: Varchar(120), The location of the place of residence.
* FK_SSN: Int, A 9-digit number for the student’s social security number.
* Primary Key: FK_Address, FK_SSN
* Foreign Key: FK_Address references Housing.Address
* Foreign Key: FK_SSN references People.SSN
12. Name: Loans
* Description: The amount of money lended by a private institution to a student in order to pay for their education. This is a borrowed amount that is expected to be paid back by the student in the future along with a calculated interest.
* FK_PaymentID: Int, An identifier for the payment made.
* Interest: Double, The interest rate on a loan.
* Foreign Key: FK_PaymentID references Finances.PaymentID
* Primary Key: FK_PaymentID
13. Name: Major
* Description: The field of study a student chooses for their
undergraduate degree.
* MID: Int, An identifier for the major.
* Title: VarChar(124), The name of the major.
* Type: VarChar(124), The school the major is in.
* Primary Key: MID
14. Name: Participate
Description:
* FK_MID: Int, An identifier for the major.
* FK_SSN: Int, A 9-digit number for the student’s social security
number.
* Primary Key: FK_MID, FK_SSN
* Foreign Key : FK_MID references Major.MID
* Foreign Key: FK_SSN references People.SSN
15. Name: Pay
* Description: Students pay their finances through different forms of
payment.
* FK_StudentID: Varchar(16), The NetID for the student.
* FK_PaymentID: Int, An identifier for the payment made.
* Primary Key: FK_StudentID, FK_PaymentID
* Foreign Key: FK_StudentID references Student.StudentID
* Foreign Key: FK_PaymentID references Finances.PaymentID
15. Name: People
Description: Each person has an Age, Ethnicity, Gender, Name, and SSN
to determine the individual.
* Age: Int, How old the person is.
* Ethnicity: VarChar(32), The ethnicity of the person.
* Gender: VarChar(32), The gender of the person.
* Name: VarChar(64), The name of the person.
* SSN: Int, A 9-digit number for the student’s social security
number.
* Primary Key: SSN
16. Name: Plan
* Description: Finances require financial planning to determine how students will pay for their education.
* FK_FPID: Int, An identifier for the financial planning.
* FK_PaymentID: Int, An identifier for the payment made.
* Primary Key: FK_FPID, FK_PaymentID
* Foreign Key: FK_FPID references Financial Planning.FPID
* Foreign Key: FK_PaymentID references Finances.PaymentID
17. Name: Planning
* Description: Schedules are planned with courses, sessions, and
semesters.
* FK_CourseID: Varchar(16), The course prefix and course number for a course.
* FK_SID: Int, An identifier for the schedule.
* Primary Key: FK_CourseID, FK_SID
* Foreign Key: FK_SID references Schedule.SID
* Foreign Key: FK_CourseID references Courses.CourseID
18. Name: Pocket
* Description: Students can pay out of pocket, meaning cash, card or check.
* FK_PaymentID: Int, An identifier for the payment made.
* Payment_Method: Varchar(32), The method used by students to pay.
* Foreign Key: FK_PaymentID references Finances.PaymentID
* Primary Key: FK_PaymentID
19. Name: Professor
* Description: The professors are paid a salary to teach the courses.
* FK_SSN: Int, A 9-digit number for the student’s social security
number.
* Salary: Double, The amount of money paid to an employee per year
for working.
* Foreign Key: FK_SSN references People.SSN
* Primary Key: FK_SSN
20. Name: Rate
Description: People can rate the courses and give their feedback.
* FK_RID: Int, An identifier for the rating.
* FK_SSN: Int, A 9-digit number for the student’s social security
number.
* Primary Key: FK_RID, FK_SSN
* Foreign Key: FK_RID references Rating.RID
* Foreign Key: FK_SSN references People.SSN
21. Name: Rating
* Description: The rating for courses include its ID, professor, feedback, and year.
* Course: VarChar(32) , The name of the course that is being
rated.
* Feedback: String, The students review of a course and professor.
* Professor: VarChar(64), The name of the professor of the course
being rated.
* RID: Int, An identifier for the rating.
* Year: Int, The year the rating was given.
* Primary Key: RID
22. Name: Requirement
* Description: Each Major has certain requirements including GPA,
Internships and Extra curriculars.
* FK_CompanyID: Int, An identifier for the company.
* FK_GID: Double, An identifier for the student’s GPA.
* FK_MID: Int, An identifier for the major.
* FK_OrganizationID: Int, An identifier for the organization.
* Primary Key: FK_CompanyID, FK_GID, FK_MID, FK_OrganizationID
* Foreign Key: FK_CompanyID references Internship.CompanyID
* Foreign Key: FK_GID references GPA.GID
* Foreign Key: FK_MID references Major.MID
* Foreign Key: FK_OrganizationID references Extra Curricular.OrganizationID
23. Name: Schedule
* Description: Students have schedules for their courses, with the times, professors and locations.
* Semester: VarChar(32), Courses are either in the spring, fall or
summer semester.
* Session: VarChar(32), Courses are either 8 or 16 weeks.
* SID: Int, An identifier for the schedule.
* Primary Key: SID
24. Name: Scholarships
* Description: Students can earn scholarships which help pay for the
tuition.
* Duration: Date, The start date of the scholarship until the end
date of the scholarship.
* FK_PaymentID: Int, An identifier for the payment made.
* Foreign Key: FK_PaymentID references Finances.PaymentID
* Primary Key: FK_PaymentID
25. Name: Student
* Description: The student has a StudentID, status and year, and
chooses their courses/major.
* FK_SSN: Int, A 9-digit number for the student’s social security number.
* Status: VarChar(64), Whether or not the student is a part-time or full-time student.
* StudentID: Varchar(16), The NetID for the student.
* Year: Date, The start of enrollment until graduation.
* Foreign Key: FK_SSN references People.FK_SSN
* Primary Key: StudentID, FK_SSN

# ER Diagram
![ER Diagram](https://github.com/Bakr8724/SE4347-DatabaseProject/blob/main/ER-Diagram.png)
# Schema Diagram
![Schema Diagram](https://github.com/Bakr8724/SE4347-DatabaseProject/blob/main/Schema%20Diagram.png)
# MySQL Tables

# Implementation Details