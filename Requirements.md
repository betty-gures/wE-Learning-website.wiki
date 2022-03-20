#  Requirements Elicitation

<img src="https://user-images.githubusercontent.com/60520606/159137673-55d879f8-dcbf-4482-bc45-2aabd95f929b.gif" width="100" height="100">

## V1. Elicitation Questions

**1. What's the problem or need that this application will address? Could you please describe the purpose of this application?**

> This is an app that brings together the people who **love to learn**. Using this app they will be able to learn new topics or contribute to the topics they already have knowledge about so that others can benefit as well. This application will provide an environment for learning together, therefore this is not a personal journey but a shared experience.

**2. What kind of subjects can people learn about on this platform?**
> There are no restrictions. The subjects can vary from algebra to baking a bread.

**3. Who are the stakeholders in this project?**
> wE-Learning members, people who want to learn together.

**4. On which platform will the application run (is it a mobile/web application)?**
> Web/mobile?

**5. How many people are expected to use this application?**
> ?

**6. How will the learning progress of the users be tracked/measured ?**
> ?

**7. How will the application deal with the different learning styles of the users ?**
> ?

**8. Will the application provide an online experience only- or will there be sessions of coming together physically and learning (seminars etc.)? Is there any geographical constraint ?**
> ?

**9. Who can join the system?**
> People who are over 18? 

**10. Will there be an approval mechanism for people who want to join the learning topic groups/ learning subpages?**
> This is to be decided by the creator/owner of the learning topic. They might choose to have a public or private group/subpage.

**11. What are the main differences between the public and private learning topic groups/ learning subpages?**
> The public learning subpages are editable by all members of the application. The private ones require an approval mechanism.

**12. A. Will there be an approval mechanism for people who want to become a member? B. Will there be an approval mechanism for people who want to join the learning subpages?**
> A.?? B.Yes, for private subpages only?

**13. A. Who will approve the applications for people who want to become a member? B. Who will approve the applications for members who want to join the private subpages?**
> A. Admins will be responsible for this. B. The subpage creator/owner? 

**14. What will be the criteria for approval for people who want to become a member?**
> A short bio, a list of interests and subjects they like to learn about, recommendations from existing members, a description of the motivation of that person will be asked and evaluated.

**15. What will be the criteria for approval for people who want to join a private subpage?**
> This will be determined by the owner/ creator of the subpage. They might request to see some level of knowledge or may ask for a description of the motivation of that person etc.

**16. Can the subpage creator/owner turn other members into owners as well?** 
> Yes.

**17. How can people can register after the approval?** 
> A mail address, name, surname, a user name, and a password will be required for creating an account.

**18. How can users find available learning topics?** 
> There will be a search function in the app for the learning topic subpages and also a recommendation system that displays similar learning topics.

**19. How can users find available learning topics?** 
> There will be a search function in the app for the learning topic subpages and also a recommendation system that displays similar learning topics.

**20. How can users create learning topics? Is there an approval process** 
> If the topic does not already exist they may create it (What happens with various names of the same topic? Is there a limitation? Will this process be approved by the admin?).

**21. What type of information will be visible to others in the profile of the member?** 
>* user name
>* interested topics of interest
>* areas of expertise
>* total hours devoted on the application
>* total amount of votes(likes) received on the published learning materials/contents
>* recent activity

**22. What will be the contents of the "my profile" section?** 
>* account information
>* votes(likes) accumulated
>* comments written and received

**23. How will the misinformation be prevented? How will the process of adding learning materials be verified?** 
>The materials on the public subpages will not be verified but as there is a voting system and ability to comment, other users might downvote and comment.
There might be a flagging system and if there is a wrong information other users might report this with the flags. Admins can remove misinformation contents.
The private pages should be opened by people who have considerable amount of knowledge about that topic; as the owner of the page they can remove misinformation contents.

**24. What will happen in case of misconduct, abuse, or disagreement?** 
> There will be a complain button to pass the issue to people who will make an investigation and will give a final decision.

**25. What will be the sections in the app that users can navigate?** 
>* How it works
>* FAQ
>* Learning subpages (search, recommended lists, newly added...)
>* Join
>* MyProfile


**26. Does the app have a friendship/following mechanism among profiles?** 
>* Yes?




***


## V1. First draft of requirements:

## Membership and Registration:
|**Requirements** | **Right** | **Wrong** | **Needs Edit** |
|:------------------|:-----|:-------|:-----|
|Authenticated users can add resources to the platform. Members, who are real people, form the community.||||
|Guest users can monitor all of the learning subpages and their contents.||||
|Guests shall be able to search for learning topics.||||
|Guests shall not be able to see the members of the learning topic groups.||||
|Guests shall not be able to add resources to the platform.||||
|Guests shall not be able to create new learning topic subpages.||||
|Guests shall see registration advice to the application.||||
|In order to be authenticated, users should follow a sign-up process.||||
|Sign-up process requires providing information below: These are mandatory fields, which needs to be filled before using service.||||
|     - Valid email address and password||||
|     - Username||||
|     - First name||||
|     - Last name||||
|     - Mobile phone number.||||
|     - Personal interests and skills with information on "What do you know or good at?", "What would you like to learn or interested in?" ||||
|     - A short bio||||
|     - Location||||
|Picture is an optional field.||||
|Members shall receive a verification email after registration.||||
|System shall not have any approval pending process which means everyone can join the community.||||
|Members shall be able to log in by email and password.||||
|Platform users are equal and from an idealistic community of people who love to learn, so there should not be any commercial uses.||||
|General morality rules are applied in system: no offensive arguments, no porn, no illegal service, no unethical behavior||||
|Whenever user doesn't follow any of these rules, they are flagged as inappropriate. If there are more flags, admins can remove user from system.||||
|Application shall keep personal data properly in accordance with KVKK||||


## Administration of Platform:
|**Requirements** |  **Right** | **Wrong** | **Needs Edit** |
|:------------------|:-----|:-------|:-----|
|A group of moderators will be assigned as admin at first.||||
|Administrator user shall view and modify information for all registered users, all offers and events created by users, view activities of other users.||||
|Admin, as a superuser, shall get a notification, in order to decide on removing a special service, if certain amount of people have flagged it illegal.||||
|Admin shall remove a user from the community, in case offering an illegal service had been repeated by her/him.||||
|Admin shall be able to reset the users’s credit, in case the user keeps repeating not showing up to an activity which she/he was supposed to offer or take.||||
|Admin shall be able to send a ‘come to sense’ message to a user who has not shown up to her/his offered or taken activity.||||
|Admins shall be able to manually add a user in case there is a problem with her/his account.||||
|Admins shall be able to manually remove a user.||||
|Admins shall be able to solve the software related problems.||||
|Admins shall be able to see all the conflicts as well as private details of each user.||||
|According to conflict resolution, users lose credits, or get bad reputation. A mechanism to report and admin is required.||||
|As 2nd version, delegation to some users is possible according to good-will.||||

## Features of System:
|**Platform Principles** |  **Right** | **Wrong** | **Needs Edit** |
|:------------------|:-----|:-------|:-----|
|Platform will be a web application having frontend and backend. ||||
|System should be capable of giving service for millions of users. As prototype, capacity for fewer is ok.||||
|The community consists of members, their services, and events. Mutually providing and taking services, members maintain their existence in the community.||||
|The currency of the community is hour. Members begin their journey in the community with an initial amount of this currency. During their journey in the community, they spend their hours when they take service and they earn hours when they provide a service.||||
|Community system shall compensate the half amount of the service cost for members who attend a newcomer's first two services.||||
|A new member shall initially have 5 hours to take services (could be parametric, and be updated by admin as needed)||||
|User can be only at one event at the same time (no double-booking)||||
|Users shall only be able to offer services, whenever their credits had been reseted by the admin.||||
|Users shall not be able to request for joining an offered service in case they do not have enough credit.||||
|Credit limit is max 15 hours, so credits can be between 0 to 15.||||
|Users shall be able to only offer up to 10 services before they join other peoples’services. (could be parametric)||||
|||||
|**Service Creation (offering and event) and Amendments**| **Right** | **Wrong** | **Needs Edit** |
|Users can offer services to other signed community members by creating offerings in system.||||
|Users can create recursive events for fixed times (i.e. for next 3 Sundays at 2:00 pm), each event should be seperate events.||||
|Services categories' shall be created by the service category entries of members.||||
|- Services shall have a title.||||
|- Services shall have a location.||||
|- Services shall have a description.||||
|- Services shall have duration.||||
|- Duration of services shall be based on hours.||||
|- Services shall have content.||||
|- Services shall have a participation limit.||||
|Users will be able to edit their services||||
|Users will be able to delete their services||||
|Users shall be able to customize deadline for cancelation on their offered services.||||
|Users shall lose credits for canceling the offered or taken service on a due date.||||
|Service offerer shall be able to set a deadline for requesting to join her/his offered activity.||||
|When a service is canceled by its owner, credits paid by the participant members shall be refunded to them.||||
|When a service is canceled by its owner, credits paid for the service to the owner shall be subtracted with the credit of service.||||
|Cancelled services shall be able to be seen on the timeline with the status canceled.||||
|Users can create social events as a non-credit activity.||||
|- Events shall have a location.||||
|- Events shall have a title.||||
|- Events shall have a description.||||
|- Events shall have a start date.||||
|- Events shall have an end date.||||
|- Events shall have a weekly/monthly/yearly/one-time repetition term.||||
|- Events shall have participants.||||
|- Events shall have an optional participant limit.||||
|In order to dicipline participation for these non-credit activities, a deposit amount is deducted from your account when you apply the event, and it’s returned back after participation of event. Amount of this refundable credit shall be decided by organiser||||
|Users shall not get any punishments for not showing up to the events.||||
|||||
|Events shall have a rate.||||
|Users shall be able to create events with time, location, duration and optionally number of people allowed.||||
|Services shall have a rate.||||
|Users shall be able to offer services together.||||
|Users can create an offering as a group-event, however, user doesn't get total time credits of all participants.||||
|Events shall have privacy options with options public/private.||||
|Events shall have an optional participant picking option.||||
|||||
|**Search**|  **Right** | **Wrong** | **Needs Edit** |
|Users can search and find services at platform by a keyword, the result shall consist of services, events, members related to the keyword.||||
|The search function shall not work case sensitive.||||
|Users can filter the search result by providing filter areas like credits date etc.||||
|Users shall filter search results with type.||||
|Platform offers services according to availability of time credits after user searches events in system.||||
|Users shall be able to do add the services they need, to the platform in case no one is offering it, this way other users can get triggered and offer these services.||||
|Services searched but not found by members shall be displayed on a board to whole members.||||
|||||
|**Profile Management and Friendship**| **Right** | **Wrong** | **Needs Edit** |
|Members shall be able to follow each other.||||
|Members shall be able to see their following and follower members.||||
|Members shall have a page, on which their services are represented.||||
|Members shall be able to see upcoming and past events.||||
|Members shall be able to see attendees of upcoming and past events.||||
|Members shall be able to see the services offered by their following friends.||||
|Members shall be able to see the activities and events, taken by their following friends.||||
|Members shall be able to see the activities that might be interesting to them based on their profiles.||||
|Members shall have an option for not sharing their joint activities with others.||||
|Members shall be able to see services offered by new comers.||||
|Members shall be able to send messages to each other via the application.||||
|Members shall be able to send emails to each other via the application.||||
|Members shall be able to see each person’s and each activity’s reviews and rates.||||
|Users shall be able to exchange contact information after agreeing on a service.||||
|||||
|**Notification**|  **Right** | **Wrong** | **Needs Edit** |
|System should notifications when any transaction happens about user related features||||
|Participant members of the event shall be notified when the event owner cancels the event.||||
|Members shall be notified of the upcoming events they participate in.||||
|Users shall get a ‘Notice me’ badge from the system, in case they had tried to get into multiple activities but no one had selected them so far.||||
|||||
|**Request and Assignment**|  **Right** | **Wrong** | **Needs Edit** |
|Users should apply for services. They can apply multiple times, however their application is limited according to their credits.||||
|When users apply, their credit is blocked for the amount required for offering.||||
|There is an approval process for offering users. He/she checks applications and decide on user to get service.||||
|Users can decline its service attendees||||
|If user is not selected for offering, his/her blocked credit is returned back to user.||||
|Appointments can be cancelled affecting reputation point.||||
|Users can list their service attendees||||
|||||
|**Handshaking**|  **Right** | **Wrong** | **Needs Edit** |
|After service occurs, users evaluate each other by rating and give comments on below affecting reputation points.||||
|- punctuality of participation: ontime / late / cancel||||
|- content||||
|- personal views||||
|Members shall be able to vote for an event between scores 1 and 5.||||
|Reputation point of members shall be the average rate of all services and events a member owns.||||
|Service offerer shall be able to receive the promised credits only after the activity, when she/he claims that service had been successfully offered on the promised conditions and service taker approves that service had been successfully received.||||
|Reputation scoring is based on whether service is taken/given. If a user doesn't follow a scheduled appointment, or cancel last minute, reputation score is decreased.||||
|||||
|Members shall be able to vote for events they attended.||||
|Members shall be able to vote for services they attended.||||
|Members shall be able to comment for services they receive.||||
|Voting for services members receive shall be optional.||||
|Voting for events members attend shall be optional.||||
|Commenting on services members receive shall be optional.||||
|Commenting on events members attend shall be optional.||||
|||||
|**Timeline Management**| **Right** | **Wrong** | **Needs Edit** |
|Platform should have a timeline for users, so users can be updated on recent events, interested topics, and “New Comers” joining to system.||||
|Cancelled events shall be able to be seen on the timeline with the status canceled.||||


