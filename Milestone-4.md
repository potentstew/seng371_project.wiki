## **Setup GitHub**

Create a (private) GitHub project for this project and share it with all group members and the teaching team.
Use GitHub extensively for all project management, issue tracker, documentation,  (Wiki), etc.
Use GitHub Wiki extensively for tracking, and posting everything on it.

## **Request for (20% to 30%) Changes**

After meeting with Developers. Write up a request for changes document as clients for your developer Team. Work as a team and think about changes in detail for the developers. Make sure to send the Document to your developer team before the next lab. This should be a separate document from the requirement Document. Make sure the changes are with respect to functionalities and are feasible and not like changing of platform etc.

## **Finalize the Requirement Document**

Update the requirement document as developers after getting the request for change in the requirement document from your Client Team. Make sure to capture all the needs of the client team and the new changes from the Client.

## **Finalize the Architecture (Mental Model)**

Update the high-level architecture (Mental Model) for the application you made as a development team. This architecture must show the new changes asked by the Clients.

<img width="686" alt="Screenshot 2023-04-12 at 10 43 14 AM" src="https://user-images.githubusercontent.com/55775163/231540256-44e04e10-1f9d-45e8-8013-2de1ca43edd6.png">


Our Mental Model Architecture diagram has been updated with the clients request for changes. These changes include adding the ability to export data in CSV format, removing the external email notification system, and adding a UVic Subdomain.


## **Software Self Adaptation**

Write in detail about the creative ways you adapted the software self-adaptation in your applications.

Within our application we performed several different self adaptation methods which we believe to be valuable and useful for the clients. These changes include an update to the overall colour scheme of the application which is more in line with individuals that may suffer from color blindness. As well as this, we also added a search bar for the patient list page that allows for the user to quickly search for the patient they wish to find. 

## **Maintain the development pipeline that supports Continuous Integration and Continuous Delivery (CI/CD)**

We are using GitHub Actions to manage our CI/CD pipeline integrated with Vercel, which is where our application will be deployed. Next.js, which is what we are using to develop our application, is made by Vercel so it integrates nicely with with the CI/CD tools that Vercel offers. Vercel offers seamless deployment with GitHub and also creates previews of the actual production application for each commit to a branch. It also generates a link for previews for pull and merge requests so we are able to actually see how the application looks before merging and deploying to production. Vercel also offers integration of automatic testing on every push so we will be creating unit tests which will be needed to pass for merges once the application is developed more. With these tools from Vercel, we are able to implement a CI/CD pipeline with our code that lives in GitHub and makes integration and deployment easier.

Add diagram here




## **Implement the Application 100%**

The goal here is complete the development of your application after 20% to 30% changes requested by the clients. Make sure to complete the application 100%.