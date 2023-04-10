# Client Contributions
### Request for Changes in Requirement Document
[A2_ Request for Changes to RD.pdf](https://github.com/BaraaDawod/SENG-371-Group-17/files/10894515/A2_.Request.for.Changes.to.RD.pdf)

### Updated Requirement Document

[Group 17 RD 2.0.pdf](https://github.com/BaraaDawod/SENG-371-Group-17/files/10895001/Group.17.RD.2.0.pdf)  

### Update the Architecture (Mental Model)
![image](https://user-images.githubusercontent.com/86858743/223018094-91fed563-6ab0-4038-8415-f69de52a146e.png)

### Creating a Development Pipeline that Supports Continuous Integration and Continuous Delivery (CI/CD)

Continuous Integration and Continuous Delivery (CI/CD) for this project is accomplished using GitHub and Amazon Web Services (AWS). GitHub is used for deployment because it also allows for easy collaboration and version control among team members. Each team member can make changes to the codebase and submit pull requests for review, which ensures that any code changes are properly tested and validated before being merged into the main branch. AWS provides robust and scalable infrastructure for deploying and hosting web applications. The deployment process, including pushing code changes to GitHub, can be automated. AWS also provides various testing and monitoring tools to help detect and diagnose any issues within the application in real-time.

The team decided to use AWS's services for CI/CD instead of Jenkins. The main reason for this decision is AWS provides a more completely integrated environment and the Amplify service which takes care of the low-level specifics of how to host a web app which results in faster development time. Amplify has the built-in feature of directly cloning and deploying any new changes to a git repo.

Docker is the next step to add to make the local and cloud build environment consistent. Unfortunately there was not enough time to implement docker in this milestone but the plan is to have it ready by milestone 3. The reasoning behind it is to minimize version-related errors as well as make it easy to sync build environments between team members.

With regards to testing, the plan is to use Cypress as it's supported by AWS with lots of documentation available online. The goal is to have this fully set up by milestone 3.

### Implemented a limited  functionality app 

link to webpage: https://main.d11b4wea73cxdo.amplifyapp.com/  
Our app currently has the sign in feature through the use of AWS

