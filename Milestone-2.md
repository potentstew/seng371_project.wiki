# Milestone 2 Requirements

## **1. GitHub**
Use GitHub extensively for project management, issue tracker, documentation,  (Wiki), etc.
Use GitHub Wiki extensively for tracking, and posting everything on it.

## **2. Request for Changes in Requirement Document**

After meeting with the Developers and reading their Requirements Document, we added comments to this and requested changes that we saw fit. This updated/commented version of their Requirements Document was then shared with them.


## **3. Update the Requirement Document**

After receiving our request for changes from the client, we updated our Requirements Document with the changes they requested. This included small things such as adding more specificity to some of the sections, and also included larger things, such as updating UI mockups and updating the Architecture (which is discussed in the following section)


## **4. Update the Architecture (Mental Model)**

We updated the high-level architecture for the application and added new changes that were requested by the clients. These changes included adding more detailed names for each of the databases that are used. For the Cloud Application we also specified that we will be using Docker, and we also added an arrow indicating that IT will have access to this Cloud Application.


## **5. Creating a development pipeline that supports Continuous Integration and Continuous Delivery (CI/CD)**
We are using GitHub Actions to manage our CI/CD pipeline integrated with Vercel, which is where our application will be deployed. Next.js, which is what we are using to develop our application, is made by Vercel so it integrates nicely with with the CI/CD tools that Vercel offers. Vercel offers seamless deployment with GitHub and also creates previews of the actual production application for each commit to a branch. It also generates a link for previews for pull and merge requests so we are able to actually see how the application looks before merging and deploying to production. Vercel also offers integration of automatic testing on every push so we will be creating unit tests which will be needed to pass for merges once the application is developed more. With these tools from Vercel, we are able to implement a CI/CD pipeline with our code that lives in GitHub and makes integration and deployment easier.

For the Unit Tests we will be using Selenium, as it is one of the more popular and common testing frameworks, and is very simple and efficient to use. We have setup basic selenium component tests to test if the components are mounting properly. These tests are includes in our GitHub Actions workflow to be run on every pull request.

## **6. Implement a limited  functionality app**

For the limited functionality app, we have implemented firstly the login page. As of now, there is no back end for this and any input into the login page will redirect you to the Patients List page. The Patients List page page will also be implemented, which is essentially the Home/Landing page of the application. Here users will be able to see important patient information, a mock up of this can be seen in the Requirements Document.
