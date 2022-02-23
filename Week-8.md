# Monday 2/21/2022

### Justin Breaux
Last Friday we did a project with our scrum team on messaging queues where we researched NASA’s use of AWS SQS and their GMSEC. For the rest of the day and a lot of the weekend, we went through and got our project 2 as functional as we could get it. Today is our presentation and QC.

### Elias Calagiu
Last Friday we presented a powerpoint on NASA and the messaging queues they use. The rest of the day and much of the weekend was spent finishing our project. Look forward to our presentation today and QC afterwards.

### Eric Florence
Friday we did scrum group presentations on messaging queues with the rest of the cohort and then had the rest of the day to work on our project. Spent Saturday/Sunday working on the project as well and finally got all our functionality worked out and presentation planned.

### Jessie Guadarrama
For Friday, my scrum team did a presentation on messaging queues and learned about how NASA implements it in its technology. This weekend we spent working on finishing our project and got the main components working. I also studied some notes and finished phase 2 of my portfolio to submit.

# Tuesday 2/22/2022 - Project 2 Retrospective 

### Challenges

* About 5 days before project due date, our teammate Mario had to leave Revature so making up what he was working on for the cookie/login/user sessions put us behind from out initial schedule. We had initially set up our pipeline, twice in fact, however the services were on Mario's AWS account so we collectively decided to save redoing the pipeline until after we were able to get all of our application functionality working. We ended up not being able to get back to rebuilding the pipeline.
* The logic for the decisions feature ended up being a lot more complicated than we had anticipated. We had to dive into several new ways of handling requests and queries in order to make it all come together. Ultimately we were able to make it work, however it took a lot of our weekend time. 
* Mario left while in the middle of working on cookies for user sessions so trying to figure out where he was going with that took several hours and persisted as a challenge throughout our front end trying to understand completely how the cookies were working. Even until the end we realized that the browser cookie was somehow persisting to the database even though we weren't calling a direct save endpoint. 
* Initially trying to figure out the structure of our schema was difficult since we were starting from scratch from the application idea and didn't have a clear direction on how we wanted the application to function and data to flow. Then when we got into Spring Data, we had to continuously update our model entities while we were learning how the framework behaved with fields and their relationships. 

### Accomplishments

* Our SCRUM team pulled together really well, especially after we lost Mario. Our collaboration and communication was excellent which allowed us to overcome our challenges and pull together a great application that almost met all our initial goals. 
* We were initially able to set up a working pipeline before losing the accounts and had our S3 bucket communicating with the EC2 for a fully remote served application
* All of our core functionality was reached and especially getting the decisions feature to work with groups of multiple users felt like a great accomplishment.
* Overall, the amount we learned and were able to develop was a major milestone in all of our programming journeys. 

### Future Development 

* We wish we would have planned for TDD from the beginning. Although we did lose a teammate, we could have found time to run some basic tests throughout our application and would do this differently next time. 
* Due to the time constraint we weren't able to get to the filtering by genre feature for our movies. We had started looking into it but ultimately decided to leave that until the end which we were never able to get around to doing. 
* Having a single person mode for being able to pick a movie would have been a neat feature to implement. 
* We weren't able to get to our stretch goal of where to stream the movie winner, so if we had more time, we'd love to utilize that API. 
* For groups we would have liked to give the admin the ability to see/remove users 
* Spending so much time on the decisions component logic didn't give us the chance to work on the display logic for buttons and overall appearance. 
* We had the initial idea that after favoriting a movie/show, the API would feed them on their user profile the upcoming dates to watch. 
* We ultimately weren't able to get to the logic of 'rounds' with movie voting. How it is now, only one round is ever produced but we have liked to after multiple rounds in case a group didn't want to go with the winning movie. 

### What We Learned

* Having to pick up off of cookies gave us the opportunity to do a semi-deep dive into their functionality, at least enough to get user sessions working. 
* Learning about how Angular communicates between components with shared services gave some neat insight to the overall flow of logic throughout the framework. 
* Struggling initially with our entity models showed us more of the quirks and functionality of Spring Data and how to get the different relationships to work the way they needed. 
* We learned a lot about observables and subscriptions, especially going through the decisions component when trying to do nested subscription requests. 
* We learned a lot about data types in Angular and what the framework is looking for, especially when making http requests. 


# Wednesday 2/23/2022

### Justin Breaux
Yesterday we got our project 3 assignment and came to together to determine how we were going to organize ourselves. Our team will be working on user login and registration and I volunteered to be part of the pipeline team. Yester day I also resubmitted my new portfolio. 

### Elias Calagiu
Yesterday we got the project 3 handoff from Kenny. Then got together with our batch and assigned roles - our scrum team will be working on the login/register feature. After lunch we spent the rest of the day working on project 3; ran into some issues transferring files over but Jessie and Eric ended up figuring that out. just after training ended for the day. After training got started studying for the automated panel we have next monday. 

### Eric Florence
Got our project3 assignment from Kenny, organized with our batch and created groups for tackling features, pipeline and design. Then spent time setting up the initial projects in Spring and Angular and started getting into TDD. Had a mini meeting with our design group and then after training spent some time getting basic design ideas for the login and product listings. 

### Jessie Guadarrama
Yesterday we got assigned our project 3 and split up into our teams for each feature. My scrum team was assigned the login/user functionality and we set up our basic 3 layer structure. Today we hope to get TDD implemented and then add implementation to our necessary methods. I am also part of the front end design team and we started by deciding how we want to structure the web page.
