# Client Contributions

## Request for Changes in Requirements Document (RD)
[Client Request for Changes Document](https://docs.google.com/document/d/1804NEzpOhINbEze8G84xAGinYmT0MxLtWdM9cH3VWEQ/edit?usp=sharing)

# Developer Contributions

## Requirements Document (RD)
[Developer Requirements Document](https://docs.google.com/document/d/1o_MeljJuuWVimK5Ypqz8bl0MmG4M0tD02c1pK6WBt48/edit?usp=sharing)

## System Architecture (High-Level/Mental Model)
![image](https://user-images.githubusercontent.com/123036824/231627520-985169ae-e989-4b94-b931-fb2baba668da.png)

## Software Self-Adaptation
[Developer Self-Adaptation Document](https://docs.google.com/document/d/1YEf28o7Kt6YAEAq31VISSc9CE_L-24vjEV_6NUMB-JI/edit?usp=sharing)

## CI/CD Pipeline 
Continuous Integration and Continuous Delivery (CI/CD) for this project is accomplished using GitHub and Amazon Web Services (AWS). GitHub is used for deployment because it also allows for easy collaboration and version control among team members. Each team member can make changes to the codebase and submit pull requests for review, which ensures that any code changes are properly tested and validated before being merged into the main branch. AWS provides robust and scalable infrastructure for deploying and hosting web applications. The deployment process, including pushing code changes to GitHub, can be automated. AWS also provides various testing and monitoring tools to help detect and diagnose any issues within the application in real-time.

The team decided to use AWS's services for CI/CD instead of Jenkins. The main reason for this decision is AWS provides a more completely integrated environment and the Amplify service which takes care of the low-level specifics of how to host a web app which results in faster development time. Amplify has the built-in feature of directly cloning and deploying any new changes to a git repo.

Docker is the next step to add to make the local and cloud build environment consistent. Unfortunately there was some trouble setting it up, so we did not enough time to implement docker in this milestone. The reasoning behind it is to minimize version-related errors as well as make it easy to sync build environments between team members.

With regards to testing, the plan is to use Cypress as it's supported by AWS with lots of documentation available online.

## App Implementation
[Link to Webpage](https://main.d11b4wea73cxdo.amplifyapp.com/)
