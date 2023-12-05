# 1 Establish purpose of review
The purpose of this review is to verify that the architecture document supports maintainers in using the architecture to manage the evolution of the system and ensure it remains operational.

# 2 Establish the subject of the review
The subject of the review is the entire system, because as according to the purpose the maintainers needs to be able to manage the evolution of the entire system using the architecture document. This means that all artifacts and repositories also need to be available.

# 3 Build or adapt appropriate question sets


[Package to Review](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package)


1. Question Set Name
    - Can maintainers use architecture documentation to manage system evolution?
2. Purpose
    - The purpose of this question set to gauge if the included material in the architecture documentation will allow the maintainer stakeholders to manage system evolution. This helps to ascertain if these stakeholders have sufficient information both to do their job and know when their job is completed. The emphasis is on if the artifacts are understandable.
3. Stakeholders and Concerns
    - The maintainers are meant to manage the evolution of the functioning system. The maintainers would like to use architecture document to understand what the system is meant to accomplish, any critical design decisions that were made and why, and how different components work together to function.

4. (a) Questions
    
    Respondents: Maintainers 
    - Is the context of the system and its subsystems clearly defined?
    - Have the requirements, constraints, standards, and quality assurance policies been clearly defined?
    - Are the architecturally significant requirements (ASRs) which the system must satisfy clearly articulated, unambiguous, and testable?
    - Is it clear which techniques the architect used to achieve the ASRs? Have alternatives that were considered but not chosen documented?
    - Is it clear how the architecture fulfills requirements other than the ASRs?
    - Can you navigate from implementation units to its associated requirements?
    - Has the architectural document (AD) identified key decisions and their rationale? If so, where?
    - Can you identify runtime dependencies? If so, where?
    - Can you identify what resources are needed to run the system?
    - Within each view, do you understand what its contents are conveying? 
    - For correspondences across views, do you understand how they are represented? If so, where?
    - Are the views sufficiently complete to understand how the system functions and interacts?
    - Are the concepts and notations underlying the AD clearly explained?

4. (b) Expected Answers
    - The maintainers should provide a convincing argument that the documentation captures what design decisions were made to support desired quality attributes like availability, and how the different components interact and function together.

4. (c) Criticality
   - Questions revealing missing system components or design decisions are the most critical.
   - Questions revealing incompleteness or ambiguity in understanding the system are also critical.

5. Advice
    - The scope of this evaluation has some overlap with both "Question set for supporting development" and "Question set for supporting evaluation". 
    - The focus of this evaluation is the maintainer stakeholders, so other stakeholders would need a separate review proccess.

# 4 Plan the details of the review
The review will occur on November 28, from 3:45-5:30 pm. Therefore the reviewers will have a maximum of one hour to review the architecture documentation and begin responding to the questions. Another 30 minutes will be used to ensure all questions are answered. The review participants will be potential maintainers of the project and system.

# 5 Perform the review
Performing the review involves posing the questions to the stakeholders involved in the review and gathering their answers. Depending on the specific approach chosen, this might involve an individual objective review, where stakeholders also play the role of the reviewer and pose questions to themselves; or an inspection, where a separate review team poses questions to the stakeholders. Inspections could take the form of an all-hands gathering, a number of one-on-one meetings, or something in between; the meetings could be face to face, or distributed and remote, using (for example) online virtual meetings. After the results are gathered, the evaluation considerations and criteria are applied, as defined by the chosen question set(s). Although the reviewers can make some preparations, not all the important issues can be known beforehand. These issues need to be determined in the initial part of the review and will influence the questions and artifacts used as the reviewers dig deeper in these areas.

Our team reviewed Team #9 and we were reviewed by Team #10. In addition, our results can be found in Step #6.

# 6 Analyze and summarize results
TODO The intent of this step is to aggregate the answers to the questions and then make a qualitative determination of the overall impact of the AD against the stakeholders and concerns. Results are not likely to be a simple pass/fail but rather a more nuanced conclusion concerning specific problems in specific parts of the AD.

|Question | Review by Team #9| Review of our SAD|
|------|------|------|
|Q1 Is the context of the system and its subsystems clearly defined? |Yes, the context of the system is clearly defined in the Milestone 3 Wiki and the subsystems are clearly defined in the review package via Component & Connector diagrams.| |
|Q2 Have the requirements, constraints, standards, and quality assurance policies been clearly defined? |Availability was defined for each milestone. The quality assurance policies have not been clearly defined.| |
|Q3 Are the architecturally significant requirements (ASRs) which the system must satisfy clearly articulated, unambiguous, and testable? |Specific requirements for notifications; all users should eventually get to the ED. For user management, it is scalable because of microservice architecture. Ensure endpoints are only reachable by authenticated queries. For maps, needed to support 4 pre-defined locations by the end of M4. Defined what else would be supported i.e. dynamic ED load values. | |
|Q4  Is it clear which techniques the architect used to achieve the ASRs? Have alternatives that were considered but not chosen documented?| Sure. At this part, just satisfying the use cases.| |
|Q5 Is it clear how the architecture fulfills requirements other than the ASRs? |Yes| |
|Q6 Can you navigate from implementation units to its associated requirements?| Yes. They will actually all get bridged together by milestone 4 in a user interface. From this, that's where users can access all of these microservices. Services out of scope were authentication.| |
|Q7 Has the architectural document (AD) identified key decisions and their rationale? If so, where?| Yes. We have lots of rationale all over the place. We’ve included rationale for every primary presentation. | |
|Q8 Can you identify runtime dependencies? If so, where? |Included in READMEs. Maps and notifications run on the same framework. Notifications is just two Python files, use gmail to send emails. See allocation views for deployment diagrams| **Jenessa** |
|Q9 Can you identify what resources are needed to run the system?|See the allocations views of deployment diagrams. Need a separate container 4 containers. Deployed on google cloud.| |
|Q10 Within each view, do you understand what its contents are conveying?|Yes, the Component & Connector view includes a diagram for each microservice: User Management, Maps, and Notifications. In addition, this view includes activity and state models for each microservice. The Allocation view includes deployment diagrams for each microservice. The Module view includes a use case diagram for the entire system.| |
|Q11 For correspondences across views, do you understand how they are represented? If so, where|In at least one of the instances, we did a diagram that have interfaces between microservices and diagrams of each microservice. (C&C views). We also have stuff listed across| |
| Q12 Are the views sufficiently complete to understand how the system functions and interacts?|Yes, each diagram includes a detailed elements catalogue and appropriate rationale.| |
| Q13 Are the concepts and notations underlying the AD clearly explained?|No, the architecture document is presented without much commentary on the underlying concepts and notation. It was assumed that the maintainers would be familiar with the concepts and notation as they were introduced in class. Therefore, this information was deemed out of scope.| **Jenessa** |
