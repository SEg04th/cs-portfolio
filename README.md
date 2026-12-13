# CS Portfolio
CS-210 Portfolio Projects
This repository contains two C++ projects completed

These projects demonstrate my foundational understanding of C++ programming, including control flow, modular design, formatted output, and problem-solving through structured logic.
The Calculator program was designed to perform mathematical operations based on user input.

It required careful implementation of conditionals, function separation, and logical processing to ensure calculations were accurate and efficient. The Clock program maintains and displays time in both 12 hour and 24 hour formats while allowing users to increment hours, minutes, and seconds. 
A key challenge in this project was implementing rollover logic so that seconds correctly advance into minutes and hours without breaking the time structure. Working through this helped strengthen my understanding of state management and conditional sequencing.

One area I performed well in was organizing both programs into clearly separated functions, which improved readability and maintainability. I focused on consistent formatting, descriptive variable names, and inline comments to align with professional coding standards. Testing increment logic step-by-step in the Clock program also helped ensure reliable behavior.

There are several improvements I would make in future iterations. I could enhance input validation to prevent invalid entries, implement stronger exception handling, and further develop object-oriented structure in the Calculator program. These changes would make the programs more secure, scalable, and aligned with industry best practices.

Through these projects, I strengthened skills that are transferable to future coursework and software development work, including debugging strategies, modular program design, structured logic development, and writing maintainable C++ code. These assignments reinforced the importance of clarity, organization, and incremental testing when building functional software.

## CS 230 Reflection

The Gaming Room was the client and they wanted to turn their Android game Draw It or Lose It into a web based application that could run across multiple platforms. The main goal was to support multiple users, keep names unique, and make sure only one instance of the game service existed at a time.

One thing I did well in this project was organizing the design and clearly breaking down how the system would work. The domain model and use of patterns like the singleton helped keep everything structured and easy to understand.

Working through the design document before coding helped a lot because it gave me a clear plan. It made it easier to think through how everything connects instead of just jumping straight into code.

If I could improve one part, I would spend more time refining the architecture and maybe adding more detail around how the system would scale in a real world environment.

I focused on the user’s needs by making sure the system supports multiple players and prevents duplicate names. This is important because it keeps the experience consistent and avoids errors during gameplay.

When designing the software, I focused on breaking the problem down into smaller parts and using object oriented principles. In the future, I would continue using design patterns and planning things out ahead of time before coding to make development smoother.

## CS 250 Reflection

This project focused on using the Scrum Agile framework to develop software for SNHU Travel. Throughout the course I worked through the roles of Product Owner Scrum Master tester and developer which helped me better understand the software development life cycle.

Creating user stories helped me focus on the needs of the customer before beginning development. Breaking requirements into smaller stories made it easier to understand what features were needed and how they would provide value to the user.

When developing programs I like to start by understanding the requirements and then breaking the work into smaller tasks. This course showed me the importance of planning testing and making changes incrementally instead of trying to complete everything at once. In the future I would continue using user stories sprint planning and regular testing to keep projects organized and adaptable.

Being a good team member in software development means communicating clearly completing assigned work and supporting the rest of the team. Throughout this course I learned that successful software development depends on collaboration between Product Owners Scrum Masters testers and developers. Working together and being open to feedback helps create better software and better outcomes for the customer.

## CS 255 Reflection

The DriverPass project focused on designing a system for a driving school that wanted to provide online training and driving lesson scheduling. The system needed to allow customers to create accounts, take practice tests, schedule lessons, and track their progress while also giving employees tools to manage the system.

I think I did well taking the client's requirements and turning them into a system design. Creating the UML diagrams helped me understand how the different users and functions of the system connect and work together.

If I could revise one part of the project, I would improve some of my UML diagrams. As I worked through the course I became more comfortable with Lucidchart and UML, so I would organize some of the diagrams differently and make the connections easier to follow.

I interpreted the user's needs by looking at what customers and employees needed to accomplish with the system and turning those needs into requirements. Considering the user is important because the system needs to solve their actual problems and be easy for them to use.

When designing software I like to start by understanding the requirements and then break the system into smaller parts. In the future I would continue using UML diagrams and other planning tools to organize the system before beginning development.

## CS 300 Reflection

The projects in this course focused on using data structures to organize and work with course information for an academic advising program. In Project One, I compared vectors, hash tables, and binary search trees to determine the advantages, disadvantages, and runtime of each. In Project Two, I used a hash table to build the advising program and allow users to load, search, and display course information.

I approached the projects by breaking the problem into smaller parts and looking at how each data structure handled operations like storing, searching, and sorting data. This helped me understand why choosing the right data structure is important and how that choice can affect the performance of a program.

One of the challenges I had was understanding how the different data structures worked when actually implementing them in C++. Breaking the code into individual functions and using pseudocode before writing the code helped me work through the logic. Testing each part as I went also made it easier to find and correct problems.

These projects changed how I approach designing software because I now think more about how the data will be used before deciding how to store it. The Big O analysis also helped me understand how the performance of a program can change as the amount of data increases.

I also improved how I organize my code by using smaller functions, clear names, and comments where they are helpful. Separating tasks like loading, searching, sorting, and displaying information made the final program easier to read and would make it easier to update later.

## CS 320 Reflection

The projects in this course focused on software testing, automation, and quality assurance. In Project One, I developed and tested contact, task, and appointment services using Java and JUnit. In Project Two, I reviewed my testing approach and reflected on how well my tests met the requirements.

I learned that keeping software functional and secure starts with understanding the requirements and testing the code regularly. I used JUnit to check valid and invalid inputs, character limits, and how the program handled errors. All my tests passed, and each service reached over 80% code coverage. This helped me understand that even when code works, there can still be problems that need additional testing.

When interpreting user needs, I try to break the requirements into smaller tasks that can be developed and tested individually. For example, the contact service required specific information such as names, phone numbers, and addresses, along with restrictions on what users could enter. I used those requirements to design the classes and create tests to make sure the program behaved as expected.

My approach to designing software is to keep the code organized, simple, and easy to maintain. I start by reviewing the requirements, building the main functions, and testing each part as I go. Using separate classes for the services and their tests helped keep everything organized and made it easier to find problems.

Overall, this course helped me understand why testing should be part of the entire development process rather than something done at the end. I also learned that automated testing saves time, but it still requires careful planning and human review to make sure the right things are being tested.

## CS 305 Reflection

Artemis Financial is a financial services company that needed help securing its software and protecting sensitive customer information. My goal was to identify security vulnerabilities and improve the overall security of its application.

I think I did well identifying potential vulnerabilities and finding ways to improve security. Secure coding is important because it helps protect customer information, prevents financial losses and maintains customer trust.

The most challenging part was working through dependency issues and getting the security tools to run properly on my Mac. This helped me better understand how software dependencies can introduce security risks.

I increased the layers of security by implementing SHA-256 checksum verification, generating a security certificate and configuring HTTPS. In future projects, I would use OWASP Dependency Check and review vulnerability severity to determine which issues should be addressed first.

After refactoring the code, I ran functional tests and another dependency scan. Both functional tests passed and the application successfully ran over HTTPS. The dependency scan identified remaining vulnerabilities that needed further review. Without a comparable baseline scan, I could not confirm whether any new vulnerabilities were introduced.

The tools I found most helpful were Java, Maven, OWASP Dependency Check and Keytool. These are tools I could use in future assignments and professional projects.

I would show future employers my Practices for Secure Software Report because it demonstrates my ability to identify security risks, implement security improvements, troubleshoot issues and document testing results.

## CS 330 Reflection

For this project, I created a 3D scene based on a photo of my desk. The scene includes a coffee mug, a book, a pen, and a small ball. My goal was to use basic shapes, textures, and lighting to create a recognizable version of the photo.

I think I did well breaking the objects down into basic shapes. For example, the mug uses a tapered cylinder for the body and a torus for the handle. This helped me see how simple shapes can be combined to create a more complex object.

The most challenging part was getting the scene to work across different environments and understanding how the project files and shared libraries fit together. This helped me learn why testing and checking dependencies matter.

I added textures to the mug, book, and desk mat, along with two lights to make the objects easier to see. I also added keyboard and mouse controls so the user can move around the scene and switch between perspective and orthographic views.

I used Muse to test the scene, textures, lighting, and camera controls. The scene ran in Muse with substitute course framework files. The Windows Visual Studio build with the original course files was not verified during that test.

The tools I used included C++, OpenGL, Visual Studio project files, and Muse. I also used generative AI to help develop and review the code. In future projects, I can use the same approach of breaking a larger problem into smaller pieces and testing each part along the way.

I would show future employers this project because it demonstrates my experience working with 3D objects, user input, and graphics programming.
