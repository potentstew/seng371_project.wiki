# **1. GitHub**
Use GitHub extensively for project management, issue tracker, documentation,  (Wiki), etc.
Use GitHub Wiki extensively for tracking, and posting everything on it.

# **2. Root Cause Analysis**

Following the request for changes we received from the clients, as well as the fishbone diagram we created from these requests for changes, it is clear that there were several defects that existed within the development process, in a variety of different categories, which will be discussed here.



## **Fishbone Diagram 1**

<img width="827" alt="Screenshot 2023-03-30 at 6 54 42 PM" src="https://user-images.githubusercontent.com/55775163/229003044-7689618e-0f0f-4d86-ad17-dda612a2863d.png">



## **Fishbone Diagram 2**

<img width="1016" alt="Screenshot 2023-03-30 at 6 55 28 PM" src="https://user-images.githubusercontent.com/55775163/229003153-84307bb2-7014-460c-a47e-6a170c78f663.png">


## **Fishbone Diagram 3**

<img width="818" alt="Screenshot 2023-03-30 at 6 55 46 PM" src="https://user-images.githubusercontent.com/55775163/229003197-85e1c13e-3f5d-4c1f-ac0e-2a49feb01352.png">


## **Fishbone Diagram 4**

<img width="871" alt="Screenshot 2023-03-30 at 6 56 04 PM" src="https://user-images.githubusercontent.com/55775163/229003231-5638a532-6f77-42fe-8c48-693888656565.png">

## **Fishbone Diagram 5**

<img width="1157" alt="Screenshot 2023-03-30 at 6 56 22 PM" src="https://user-images.githubusercontent.com/55775163/229003275-f176831f-173f-4dc9-a771-a0a7acb3f89f.png">





## **Requirement Errors**

Starting off, it was clear that some of the requirements we created were less than ideal. Some requirements being ambiguous and hard to understand, it looked as though the clients were having a difficult time trying to follow our thought process, all though the requirements made sense to us, the developers, it was clear that these requirements were unclear to the clients.

## **Unsuitable Design Decisions**

For our initial design decisions, it was made evident by the client that our design mockup designs were mediocre. With various features that were mentioned in the requirements, such as a search bar functionality, it was not seen in these mockup designs. As well as this, the different pages were inconsistent from each other, and one of the pages was “claustrophobic and hard to read”.

## **Diagrams/Architecture Issue**

The architecture diagrams we created were also quite mediocre, with the clients needing clarification on a variety of different points within this diagram. These clarifications were needed, as the terms used were rather vague, and different components within the diagram having arrows pointing to different components, which led to more confusion on the client's end. 

## **Environment Issue**

Within the development team, some of us are unfamiliar with certain tools that we decided to use, and because of this the timeline of certain designs being implemented were extended slightly longer than anticipated. As well as this, with the initial configuration of our CI/CD pipeline, there were some unforeseen issues with the configuration of this within the Github actions, which also added a minor delay in the implementation of our designs within the application itself.

## **Maintaining Issue**

Within the code itself, it can be seen that there is a lack of traceability to the original requirements and design specifications we sought out to implement. This leads to it making it more difficult to detect and correct a feature that the client may not be in agreeance with. As well as this, the absence of helpful comments in the code can lead to confusion within the development team on what an individual was originally trying to accomplish, or their thought process on implementing it.


# **3. GQM**
Use GQM for the Causes and effects found in Root Cause Analysis.
Define Goal
Quantify Goal with a Question
A Metric to provide an answer

## **Conceptual Level (Goal)**

The conceptual level of the GQM consists of either the Products, Processes, or Resources of the application.

Our goal: _**Improve effectiveness of specifications and requirements being made before implementation.**_

## **Operational Level (Question)**

The operational level of the GQM consists of a set of questions that are used to assess the goals previously mentioned in the Conceptual Level.

Our questions:

Question Q1: _**What is the current process for developing specifications and requirements?**_

Question Q2: _**Is the current performance satisfactory with the clients?**_

Question Q3: _**Has the performance of the process been improving?**_

Question Q4: _**What is the current request for changes processing speed?**_


## **Quantitative Level (Metric)**

The quantitative level of the GQM consists of the sets of data that is used to answers the questions that have been stated in the previous section, Operational Level (Question).

Our metrics:

M1: _**Current average Cycle time**_ - "the time to change a software program and implement it in production"

M2: _**Team Velocity**_ -  "internal measurement of the amount of work a team can tackle during a single milestone"

M3: _**[ # of changes in client request / # total dev changes ] * 100**_

M4: _**Subjective evaluation of the clients**_

M5: _**% increase of Metric 3**_

M6: _**Lead Time**_ - "the time to develop, design, and turn new software ideas into a final product"

M7: _**Open and Close rates**_ - "measure the number of production issues that occurred and production teams solved in a period"


## **GQM Tables**

<img width="487" alt="Screenshot 2023-03-23 at 9 14 12 AM" src="https://user-images.githubusercontent.com/55775163/227266722-10ca455a-fe01-411c-9a9a-e98db5253d1e.png">

<img width="487" alt="Screenshot 2023-03-23 at 9 14 12 AM" src="https://user-images.githubusercontent.com/39444745/228995284-27f64764-40af-465a-b9de-fed9c82c630f.png">




## **GQM Paradigm Diagram**

<img width="1215" alt="Screenshot 2023-03-23 at 4 22 35 PM" src="https://user-images.githubusercontent.com/55775163/227385900-6ee8202d-2336-43f0-a4f9-26cf825fb17d.png">

<img width="1215" alt="Screenshot 2023-03-23 at 4 22 35 PM" src="https://user-images.githubusercontent.com/39444745/229005488-e2824af8-bd2e-43a2-968a-e9a49eed3f73.png">

<img width="1215" alt="Screenshot 2023-03-23 at 4 22 35 PM" src="https://user-images.githubusercontent.com/71041682/229026150-eb77862d-579d-480e-8e30-83cfeae6361a.png">



**PDF for better visibility**
[GQM Paradigm.pdf](https://github.com/kaidenrivett/seng371_project/files/11057153/GQM.Paradigm.pdf)


# **4. Implement the Application 100%**
The goal here is complete the development of your application. Make sure to complete the application 100%.


## **Video Demo**

Include video demo of the application here

https://user-images.githubusercontent.com/33678573/227823141-2237dd5b-9c55-4461-9c7e-23775161b32b.mp4
