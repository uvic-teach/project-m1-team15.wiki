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
The review will occur on November 29, from 3:00-4:00 pm. Therefore the reviewers will have a maximum of one hour to review the architecture documentation and respond to the questions. The review participants will be potential maintainers of the project and system.

# 5 Perform the review
Our team reviewed Team #9 and we were reviewed by Team #10. In addition, our results can be found in Step #6.

# 6 Analyze and summarize results

## Q1 Is the context of the system and its subsystems clearly defined?
**Team #9 Review Response** 

Yes, the context of the system is clearly defined in the Milestone 3 Wiki and the subsystems are clearly defined in the review package via Component & Connector diagrams.

**Review of Our SAD** 

Regarding the entire system, meaningful context is given in the system overview section of the document. This section explains a fundamental understanding of the high-level system as well as the warrant for creating such a system. It also identifies and introduces the corresponding subsystems and gives a clear representation of how they communicate.

While we mentioned the use of context diagrams, there is no usage of such diagrams throughout all of the views. The majority of context is given in the element catalog section of each view, which provides details of each component of the diagrams.


## Q2 Have the requirements, constraints, standards, and quality assurance policies been clearly defined?
**Team #9 Review Response** 

Availability was defined for each milestone. The quality assurance policies have not been clearly defined.

**Review of Our SAD**

The requirements are defined as completing use cases, as seen in the Solution Background section. The constraints of the system are not defined. The standards are defined in the module view per microservice, and the quality assurance policies are defined in the Rationale section of the document as design patterns.

## Q3 Are the architecturally significant requirements (ASRs) which the system must satisfy clearly articulated, unambiguous, and testable?
**Team #9 Review Response** 

Specific requirements for notifications; all users should eventually get to the ED. For user management, it is scalable because of microservice architecture. Ensure endpoints are only reachable by authenticated queries. For maps, needed to support 4 pre-defined locations by the end of M4. Defined what else would be supported i.e. dynamic ED load values.

**Review of Our SAD** 

Partially. The functional requirements are implied by the System Overview and Mapping Requirements to Architecture sections, but never explicitly stated. The quality requirements are only mentioned as justification for design choices in the individual views and Rationale sections.


## Q4  Is it clear which techniques the architect used to achieve the ASRs? Have alternatives that were considered but not chosen documented?
**Team #9 Review Response** 

Sure. At this part, just satisfying the use cases.

**Review of Our SAD** 

Yes, assuming the reader could find the ASRs. The ASRs are described in use cases that are not included in the AD, but the sequence diagrams associated with the use cases are included. It is possible to find the techniques used being explained in the Rationale section the views that help to meet those requirements. Alternatives that were considered were not mentioned in the AD, but there there is section in the Rationale for each view that could have them if they were relevant.


## Q5 Is it clear how the architecture fulfills requirements other than the ASRs?
**Team #9 Review Response** 

Yes.

**Review of Our SAD** 

There aren't any requirements mentioned other than the ASRs, so it cannot be clear if the architecture is fulfilling requirements other than the ASRs.


## Q6 Can you navigate from implementation units to its associated requirements?
**Team #9 Review Response** 

Yes. They will actually all get bridged together by milestone 4 in a user interface. From this, that's where users can access all of these microservices. Services out of scope were authentication.

**Review of Our SAD** 

Not explicitly, but the implementation units are described in the Module Views and Deployment Diagram. The requirements are described in sequence diagrams included in the explanation for Activity Models. The mapping between sequence diagrams and which microservice addresses them is included in the Mapping Requirements to Architecture section. So a reader could navigate between implementation units and related requirements if they reviewed the whole document in detail. 


## Q7 Has the architectural document (AD) identified key decisions and their rationale? If so, where?
**Team #9 Review Response** 

Yes. We have lots of rationale all over the place. We’ve included rationale for every primary presentation.

**Review of Our SAD** 

Yes, each view as an explanation regarding key decisions and their rationale. Additionally, there is an overall Rationale section for the entire document that explanations decisions that affected more than one view.


## Q8 Can you identify runtime dependencies? If so, where?
**Team #9 Review Response** 

Included in READMEs. Maps and notifications run on the same framework. Notifications is just two Python files, use gmail to send emails. See allocation views for deployment diagrams

**Review of Our SAD** 

Runtime dependencies are not outlined in the architecture document except in the Deployment diagram, which mentions Heroku and Microsoft Azure. These cloud services were used with PostgreSQLto build and deploy individual microservices. This information is also listed in the Mapping Between Views section. The runtime dependencies not mentioned in the architectural document include Python with Flask.


## Q9 Can you identify what resources are needed to run the system?
**Team #9 Review Response** 

See the allocations views of deployment diagrams. Need a separate container 4 containers. Deployed on google cloud.

**Review of Our SAD** 

Yes, the resources are found and are documented comprehensibly to run the system.


## Q10 Within each view, do you understand what its contents are conveying?
**Team #9 Review Response** 

Yes, the Component & Connector view includes a diagram for each microservice: User Management, Maps, and Notifications. In addition, this view includes activity and state models for each microservice. The Allocation view includes deployment diagrams for each microservice. The Module view includes a use case diagram for the entire system.

**Review of Our SAD** 

Yes, the C&C diagram conveys an elaborate image for all three microservices working together: Registration, Analytics and Scheduling. Also, the overall high-level module view, and the individual activity, state models help covey the contents of each microservice.


## Q11 For correspondences across views, do you understand how they are represented? If so, where?
**Team #9 Review Response** 

In at least one of the instances, we did a diagram that have interfaces between microservices and diagrams of each microservice. (C&C views). We also have stuff listed across

**Review of Our SAD** 

Yes, the correspondence across view can be identified primarily via the Component and Connector diagram, and also the deployment diagram. Then the high-level module view outlines the dependencies between each microservice.


## Q12 Are the views sufficiently complete to understand how the system functions and interacts?
**Team #9 Review Response** 

Yes, each diagram includes a detailed elements catalogue and appropriate rationale.

**Review of Our SAD** 

Yes, all the views are completely and sufficiently documented and describes how they interact with one another and within each microservice. 


## Q13 Are the concepts and notations underlying the AD clearly explained?
**Team #9 Review Response** 

No, the architecture document is presented without much commentary on the underlying concepts and notation. It was assumed that the maintainers would be familiar with the concepts and notation as they were introduced during lecture.

**Review of Our SAD** 

Yes; the document includes sections that explain how it is organized and how a view is documented. Meta-descriptions for each diagram were deemed out of scope as they were covered in class.

