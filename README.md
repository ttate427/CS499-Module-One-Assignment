CS 499 Module One Assignment 

Complete this template by replacing the bracketed text with the relevant information.

Self-Introduction: Address all of the following questions to introduce yourself.

How long have you been in the Computer Science program?
I have been in the Computer Science program for two years.

What have you learned while in the program? List three of the most important concepts or skills you have learned.
Three important skills I have learned are developing software applications, working with programming languages, and problem-solving.

Discuss the specific skills you aim to demonstrate through your enhancements to reach each of the course outcomes.
The specific skills I aimed to demonstrate through my enhancements to reach each course outcome are; secure coding, developing applications, and using algorithms to solve problems.

How do the specific skills you will demonstrate align with your career plans related to your degree?
These skills align with my goal to become a software developer by showing my ability to develop, test and maintain applications. 

How does this contribute to the specialization you are targeting for your career?
Since my targeted career specialization is software development, improving my programming skills will help demonstrate my proficiency working with and developing software solutions.

ePortfolio Set Up: 

Submit a screen capture of your ePortfolio GitHub Pages home page that clearly shows your URL. 
You already have a repository in GitHub where you uploaded projects in previous courses. Your ePortfolio will reside in GitHub but can link to work at other sites, such as Bitbucket.

Use the GitHub Pages link in the Resource section for directions on:
How to create your GitHub website and publish code to GitHub Pages 
Issues, such as adding links to other sites 

Paste a screenshot of your GitHub Pages home page with your URL clearly showing in the space below.
Enhancement Plan: 

Category One: Software Engineering and Design
Select an artifact that is aligned with the software engineering and design category and explain its origin. Submit a file containing the code for the artifact you choose with your enhancement plan. 
The artifact I selected is my CS320 Contact Service Project.

Note: Your artifact may be work from the following courses:

IT 145: Foundation in Application Development  
CS 250: Software Development Lifecycle  
CS 260: Data Structures and Algorithms  
IT 315: Object Oriented Analysis and Design  
CS 320: Software Testing, Automation, and Quality Assurance  
CS 330: Computational Graphics and Visualization  
CS 340: Advanced Programming Concepts  
CS 350: Emerging Systems Architectures and Technologies  
CS 360: Mobile Architecture and Programming  
IT 365: Operating Environments  
IT 380: Cybersecurity and Information Assurance  
CS 405: Secure Coding  
CS 410: Reverse Software engineering  
IT 340: Network and Telecommunication Management  
IT 380: Cybersecurity and Information Assurance  

Describe a practical, well-illustrated plan for enhancement in alignment with the category, including a pseudocode or flowchart that illustrates the planned enhancement. 

                            I am going to be making my code easier to read, organize, and save information. Right now, the application has separate methods for updating a Contacts first name, last name, phone number, and address. These methods fulfill similar tasks, so I want to stop repeating code by creating reusable methods.

Pseudocode :
FUNCTION updateContact(contactID, field, newValue):

    FIND contact using contactID

    IF contact does not exist:
        SHOW error message

    CHECK if newValue is valid

    IF field is firstName:
        UPDATE firstName

    ELSE IF field is lastName:
        UPDATE lastName

    ELSE IF field is phone:
        UPDATE phone

    ELSE IF field is address:
        UPDATE address

    RETURN updated contact

TEST changes using JUnit


For this category of enhancement, consider improving a piece of software, transferring a project into a different language, reverse engineering a piece of software for a different operating system, or expanding a project’s complexity. These are just recommendations. Consider being creative and proposing an alternative enhancement to your instructor.

Think about what additions to include to complete the enhancement criteria in this category. Since one example option is to port to a new language, that is the kind of scale that is expected. This does not mean you need to port to a new language but instead have an equivalent scale of enhancement. Underlying expectations of any enhancement include fixing errors, debugging, and cleaning up comments, but these are not enhancements themselves.   

Explain how the planned enhancement will demonstrate specific skills and align with course outcomes. 

Identify and describe the specific skills you will demonstrate that align with the course outcome.

I plan to add an SQLite database to my Contact Service application so contacts can be saved even after the program closes. Users will be able to add, view, update, and delete contacts. This will show my skills in Java, databases, and problem-solving. 
Select one or more of the course outcomes below that your enhancement will align with.

I choose Outcome 3, 4 and 5. 

Course Outcomes: 

Employ strategies for building collaborative environments that enable diverse audiences to support organizational decision-making in the field of computer science.  
Design, develop, and deliver professional-quality oral, written, and visual communications that are coherent, technically sound, and appropriately adapted to specific audiences and contexts.  
Design and evaluate computing solutions that solve a given problem using algorithmic principles and computer science practices and standards appropriate to its solution while managing the trade-offs involved in design choices.  
Demonstrate an ability to use well-founded and innovative techniques, skills, and tools in computing practices for the purpose of implementing computer solutions that deliver value and accomplish industry-specific goals.
Develop a security mindset that anticipates adversarial exploits in software architecture and designs to expose potential vulnerabilities, mitigate design flaws, and ensure privacy and enhanced security of data and resources.  

Category Two: Algorithms and Data Structures

Select an artifact that is aligned with the algorithms and data structures category and explain its origin. Submit a file containing the code for the artifact you choose with your enhancement plan. You may choose work from the courses listed under Category One.

I selected my CS 320 Contact Service project for this category. I created this project using Java. It uses a HashMap to store contact information and allows users to add, find, update, and delete contacts.

Describe a practical, well-illustrated plan for enhancement in alignment with the category, including a pseudocode or flowchart that illustrates the planned enhancement.

I will be adding a searching feature that allows users to find contacts by first name, last name, or phone number instead of only using the contact ID. This will make it easier to find specific contacts, especially when the application has many contacts.
Pseudocode:
FUNCTION searchContacts(searchTerm):

    CREATE empty results list

    CHECK each contact

    IF first name, last name, or phone matches:
        ADD contact to results list

    SHOW matching contacts

    RETURN results

For this category of enhancement, consider improving the efficiency of a project or expanding the complexity of the use of data structures and algorithms for your artifact. These are just recommendations. Consider being creative and proposing an alternative enhancement to your instructor. Note: You only need to choose one type of enhancement per category. 
 
Think about what additions to include to complete the enhancement criteria in this category. Since one example option is to port to a new language, that is the kind of scale that is expected. Perhaps you might increase the efficiency and time complexity of an algorithm in an application and detail the logic of the increased time complexity. Remember, you do not need to port to a new language but instead have an equivalent scale of enhancement. Underlying expectations of any enhancement include fixing errors, debugging, and cleaning up comments, but these are not enhancements themselves.  

Explain how the planned enhancement will demonstrate specific skills and align with course outcomes. 

Identify and describe the specific skills you will demonstrate to align with the course outcome.

I will use Java and the HashMap in my project to create a search feature that finds contacts by their name or phone number. I will show how to find and organize contact information more easily. 

Select one or more of the course outcomes listed under Category One that your enhancement will align with.
I choose Outcome 3 and 4. 

Category Three: Databases

Select an artifact that is aligned with the databases category and explain its origin. Submit a file containing the code for the artifact you choose with your enhancement plan. You may choose work from the courses listed under Category One.

My CS 320 Contact Service project, I originally created this project using Java. It stores contact information using a HashMap, allowing users to add, find, update, and delete contacts. However, the information is not saved when the program closes.


Describe a practical, well-illustrated plan for enhancement in alignment with the category, including a pseudocode or flowchart that illustrates the planned enhancement.

I will add an SQLite database. This will allow contact information to be saved even after the program closes. Users will be able to add, find, update, and delete contacts without losing their information.
Pseudocode:
CONNECT to database

FUNCTION addContact:
    SAVE new contact

FUNCTION findContact:
    SEARCH for contact

FUNCTION updateContact:
    CHANGE contact information

FUNCTION deleteContact:
    REMOVE contact

CLOSE database


For this category of enhancement, consider adding more advanced concepts of MySQL, incorporating data mining, creating a MongoDB interface with HTML/JavaScript, or building a full stack with a different programming language for your artifact. These are just recommendations; consider being creative and proposing an alternative enhancement to your instructor. Note: You only need to choose one type of enhancement per category.

Think about what additions to include to complete the enhancement criteria in this category. Since one example option is to port to a new language, that is the kind of scale that is expected. Perhaps you might increase the efficiency and time complexity of an algorithm in an application and detail the logic of the increased time complexity. Remember, you do not need to port to a new language but instead have an equivalent scale of enhancement. Underlying expectations of any enhancement include fixing errors, debugging, and cleaning up comments, but these are not enhancements themselves. 
Explain how the planned enhancement will demonstrate specific skills and align with course outcomes. 

Identify and describe the specific skills you will demonstrate that align with the course outcome.

I will use my skills in Java programming, working with databases, and saving information. I will connect an application to a database and use it to add, find, update, and delete contact information.


Select one or more of the course outcomes listed under Category One that your enhancement will align with.

I choose Outcome 3, 4 and 5.

ePortfolio Overall Skill Set

Accurately describe the skill set to be illustrated by the ePortfolio overall.
Skills and outcomes planned to be illustrated in the code review

My code reviews will show my ability to read, understand, test, and improve code. I will explain the changes I made and how they improve my projects.

Skills and outcomes planned to be illustrated in the narratives

My narratives will explain what each project does, what changes I made, and why I made them. 

Skills and outcomes planned to be illustrated in the professional self-assessment

My professional self-assessment will explain the skills I have gained throughout the Computer Science program, what I have learned from my projects, and what areas I still need to improve. 
AI Usage Statement
I used ChatGPT to help brainstorm and organize ideas for my enhancement plans, clarify assignment requirements, and review the wording of my responses. I reviewed and revised the final content to reflect my own understanding and decisions. I am responsible for the accuracy and final submission of my work.
