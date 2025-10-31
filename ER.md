# ER: Requirements Specification Component

**Project Vision:** 
PawPals is an online platform for pet owners to connect, share experiences, and discuss pet care. Users can share daily pet activities, engage in discussions on training, health, and care, and find others with similar pets or walking routes. The platform also supports pet adoption and rescue connections, fostering a vibrant pet community.

## A1: PawPals

**Context:**
PawPals addresses the need for a dedicated space for pet owners to connect and share insight. As pets become more central to people's lives, the platform fosters a supportive community for pet care and companionship.

**Motivation:**
PawPals connects pet owners, providing a dedicated space for information sharing and collaboration. It helps users find each other easily, explore walking routes together, and exchange pet care tips. The platform supports new pet owners with advice from experienced ones and promotes pet adoptions and rescues. PawPals aims to strengthen the pet community by offering resources and fostering local connections.

**Goals & Objectives:**
PawPals aims to build a supportive community for pet owners, enhancing social interactions and pet welfare. The platform facilitates sharing pet experiences, provides resources on care and training, and encourages collaborations like shared walking routes and meetups. It also connects new and experienced owners for mentorship and partners with rescue organizations to promote pet adoption. Overall, PawPals fosters community growth and supports animal welfare through a user-friendly and engaging platform.

**User groups**: 
The platform's user groups include administrators, authenticated users, and guests.

A team of administrators will oversee the system to ensure proper operation and enforcement of community standards. Authenticated users include pet owners, veterinarians, trainers, and pet adoption and rescue organizations. Authenticated users can follow or connect with other accounts, become post owners by posting, become comment authors by commenting on posts, become group owners by creating a group, or become group members by joining a group. Guests, who are non-authenticated users, can only view public content without the ability to interact with them or create or join groups.

**Features**: 
This platform allows guests to register and set their profile as private or public. Registered users can log in, log out, recover their password, delete their account, manage personal profiles, make friends and posts (including comments and reactions). Only the administrators can manage user accounts by searching, editing, blocking, or deleting users.

Guests can search posts, comments, and public users, while registered users and administrators can also search for groups and private users. All users can view public timelines and profiles. Registered users and administrators can create and manage groups. Group owners have additional rights to edit group details and manage members.

The platform provides help forms, error messages, and contact information to assist users.

**Layout and Technical requirements**: 
The site will provide an adaptive layout that will make it attractive and easy to work with on mobile gadgets. This means it will be easy to navigate, which enhances the general user experience in a fantastic way. The site will be performant, robust, scalable and accessible.
 
 
---


## A2: Actors and User stories

This part includes specifications about PawPals' actors and their user stories, serving as agile documentation of the project’s requirements.

### 1. Actors

For the PawPals system, the actors are represented in Figure 1 and described in Table 1.

![Actors](uploads/d30de0893ed960ab2ab83bb3d1e7a128/Actors.png)
<p style="text-align: center;"> Figure 1: PawPals' actors. </p>

| Identifier | Description |
| ------ | ------ |
|User|Generic user that has access to public information, like public profiles and public posts|
|Guest|Non-authenticated user that can register itself or sign into the system.|
|Authenticated|Authenticated user that can post content, comment or react on other posts, join or create groups and connect with other authenticated users|
|Group owner|Authenticated user that can, for one or multiple specific groups, edit the group description, add or remove group members and moderate the content in the group|
|Group member|Authenticated user that can, for the groups the user has joined, post in the group, view other group members or leave the group|
|Post author|Authenticated user that can edit or delete own posts|
|Comment author|Authenticated user that can edit or delete own comments|
|Administrator|User with administrator rights that can administer, delete, block and unblock user accounts|

<p style="text-align: center;"> Table 1: PawPals' actors.</p>

### 2. User Stories

For the PawPals system, consider the user stories that are presented in the following sections.

#### 2.1. User

| Identifier | Name | Priority | Description |
| ------ | ------ | ------ | ------ |
|US01|View Public Timeline|high|As a *User*, I want to view the public timeline, so that I can see the latest posts by public profiles|
|US02|View Public Profiles|high|As a *User*, I want to view public profiles, so that I can see their profile details and posts|
|US03|Search for Public Users|high|As a *User*, I want to search for public profiles, so that I can find them and see their profiles and posts|
|US04|View About Us page|medium|As a *User*, I want to see the About Us page, so that I can find out about PetPawls' creators|
|US05|View Contacts page|medium|As a *User*, I want to see the Contacts page, so that I can contact the creators of PetPawl when I want to give feedback or have a question|
|US06|View FAQ page|low|As a *User*, I want to see the FAQ page, so that I can consult it when I need help navigating the webpage|
|US07|View Help page|low|As a *User*, I want to see the Help page, so that I can consult it when I need help navigating the webpage that is not covered in the FAQs|
<p style="text-align: center;"> Table 2: User stories for Users</p>

#### 2.2. Guest

| Identifier | Name | Priority | Description |
| ------ | ------ | ------ | ------ |
|US08|Sign-up|high|As a *Guest*, I want to register myself into the system, so that I can sign-in to the system|
|US09|Sign-in|high|As a *Guest*, I want to sign-in to the system, so that I can access priviliged information|
|US10|Recover password|medium|As a *Guest*, I want to recover my password if I have registered before but forgot my password, so that I can change my password and sign-in again |

<p style="text-align: center;"> Table 3: User stories for Guests</p>

#### 2.3. Authenticated User

| Identifier | Name | Priority | Description |
| ------ | ------ | ------ | ------ |
|US11|View Personalized Timeline|high|As an *Authenticated User*, I want to view my personalized timeline, so that I can see the latest posts by the profiles that I am interested in|
|US12|View User profiles|high|As an *Authenticated User*, I want to view user profiles, so that I can see their profile details and posts|
|US13|Create Posts|high|As an *Authenticated User*, I want to create posts, so that I can share content with my followers|
|US14|Sign-out|high|As an *Authenticated User*, I want to sign-out, so that I can either sign-in with another profile or finish the interaction with PawPals|
|US15|View Profile|high|As an *Authenticated User*, I want to view my profile, so that I can see all my profile details and my profile picture|
|US16|Edit Profile|high|As an *Authenticated User*, I want to edit my profile, so that I can edit all my profile details and change my profile picture|
|US17|Search for Posts, Comments, Groups and Users|medium|As an *Authenticated User*, I want to search for users, groups, posts and comments, so that I can find and look at them|
|US18|Comment on Posts|medium|As an *Authenticated User*, I want to comment on posts, so that I can write about my opinion about the post|
|US19|React to Post|medium|As an *Authenticated User*, I want to react to posts, so that I can show my opinion about it|
|US20|React to Comment|medium|As an *Authenticated User*, I want to react to comments, so that I can show my opinion about it|
|US21|Create Group|medium|As an *Authenticated User*, I want to create groups, so that I can have a sub-community for a specific topic|
|US22|Manage Group Invitations|medium|As an *Authenticated User*, I want to manage invitations for groups, so that I can accept or rejected them to either enter or refuse to enter a new group|
|US23|Delete Account|medium|As an *Authenticated User*, I want to delete my account, so that I can delete all my personal data and interactions when I do not want to interact with PawPals again|
|US24|View Personal Notifications|medium|As an *Authenticated User*, I want to view all my personal notifications, so that I get an overview over all updates on follow requests, groups, connections and content|
|US25|Send Follow Requests|medium|As an *Authenticated User*, I want to send follow requests, so that I can show other users that I want to follow them|
|US26|Manage Received Follow Requests|medium|As an *Authenticated User*, I want to manage received follow requests, so that I can accept or decline them to have new follower or reject them|
|US27|Manage Followers|medium|As an *Authenticated User*, I want to manage followers, so that I can see and delete users from my followers|
|US28|Tag Connections in Posts|low|As an *Authenticated User*, I want to tag my connections in posts, so that I show all viewers that they are related to the post|
|US29|Join a Public Group|low|As an *Authenticated User*, I want to join a public group, so that I can enter the group, view the content and interact with the members|
|US30|Appeal for Unblock|low|As an *Authenticated User*, I want to appeal for unblock with the administrators, so that I can use my profile again after it was blocked|

<p style="text-align: center;"> Table 4: User stories for Authenticated User</p>

#### 2.4. Administrator

| Identifier | Name | Priority | Description |
| ------ | ------ | ------ | ------ |
|US31|View All User Accounts|high|As an *Administrator*, I want to view all user accounts, so that I can monitor user accounts and detect undesired accounts|
|US32|Edit All User Accounts|high|As an *Administrator*, I want to edit all user accounts , so that I can change undesired or wrong profile information or give them administrator rights|
|US33|Create User Accounts|high|As an *Administrator*, I want to create user accounts, so that I can appoint additional normal and administrator accounts|
|US34|Search All User Accounts|high|As an *Administrator*, I want to search for all user accounts, so that I can find and investigate inappropriate accounts|
|US35|Block and Unblock User Accounts|medium|As an *Administrator*, I want to block and unblock accounts, so that I can punish inappropriate accounts and lift the punishment afterwards|
|US36|Delete User Account|medium|As an *Administrator*, I want to delete accounts, so that I can punish repeated inappropriate use of PawPals|
|US37|Edit or Delete Posts|low|As an *Administrator*, I want to edit or delete posts, so that I can change or delete inappropriate posts|
|US38|Edit or Delete Comments|low|As an *Administrator*, I want to edit or delete comments, so that I can change or delete inappropriate comments|
|US39|Edit or Delete Groups|low|As an *Administrator*, I want to edit or delete groups, so that I can change or delete inappropriate groups|

<p style="text-align: center;"> Table 5: User stories for Administrators</p>

#### 2.5. Group Owner

| Identifier | Name | Priority | Description |
| ------ | ------ | ------ | ------ |
| US40 | Edit Group Information | medium | As a *Group Owner*, I want to edit the name or the description of the group, so that the purpose of the group is well explained. |
| US41 | Remove member | medium | As a *Group Owner*, I want to remove/ban a member of a group, so that they can no longer access the information of the group. |
| US42 | Add member | medium | As a *Group Owner*, I want to add someone to the group, so that they can access the group information.|
| US43 | Remove message from group | low | As a *Group Owner*, I want to delete messages from other members that are not appropriate. |
| US44 | Delete group | low | As a *Group owner*, I want to delete the group I created, so that I can remove it permanently if it is no longer active or needed. |

<p style="text-align: center;"> Table 6: User stories for Group Owners</p>

#### 2.6. Group Member

| Identifier | Name | Priority | Description |
| ------ | ------ | ------ | ------ |
| US45 | View group members | medium | As a *Group Member*, I want to see the members of a group, so that I can see users with the same interests as me |
| US46 | Post on group| medium | As a *Group Member*, I want to post on a group, so that all members can see or access the idea/resource that I shared.|
| US47 | Leave group| medium | As a *Group Member*, I want to be able to leave a group, so that I no longer receive notifications from it.|



<p style="text-align: center;"> Table 7: User stories for Group Members</p>


#### 2.7. Post Author

| Identifier | Name | Priority | Description |
| ------ | ------ | ------ | ------ |
| US48 | Edit post | high | As a *Post Author*, I want to edit my post, so that I can correct a mistake I made.|
| US49 | Delete post | high | As a *Post Author*, I want to delete my own post, so that I can remove content that is outdated, incorrect, or no longer relevant.|
| US50 | Likes on Own Post Notification | medium | As a *Post Author*,  I want to receive notification when someone likes my post, so I stay informed.|
| US51 | Comments on Own Posts Notification | medium | As a *Post Author*,  I want to receive notification when someone comments on my post, so I keep informed of the user's opinions.|
| US52 | Post Notification | high | As a *Post Author*, I want to receive notification when someone likes my post, so I stay informed.|
| US53 | Manage post visability | high | As a *Post Author*, I want to manage post visibility, so that I can restrict the post visibility only to my followers.|


<p style="text-align: center;"> Table 8: User stories for Post Authors</p>

#### 2.8. Comment Author

| Identifier | Name | Priority | Description |
| ------ | ------ | ------ | ------ |
| US54 | Edit comment | medium | As a *Comment Author*, I want to edit my comment, so that I can correct a mistake I made.|
| US55 | Delete comment | medium | As a *Comment Author*, I want to delete my comment, so that I can remove a comment that is no longer relevant.|
| US56 | Replies on Own Comment Notification | low | As a *Comment Author*, I want to receive notification when someone replies to my comment, so I keep informed of the user's opinions.|

<p style="text-align: center;"> Table 9: User stories for Comment Authors</p>

### 3. Supplementary Requirements

In this section, we define the business rules, technical needs, and restrictions to ensure the system operates effectively and complies with standards

#### 3.1. Business rules
| Identifier | Name  | Description |
| ------ | ------ | ------ | 
|BR01  | Profile Visibility Settings |  Profiles can be public or private. Private profiles are only visible to friends.|
|BR02  |Community   |PawPals is a social network exclusively for the pet community.  |
| BR03 | Objective | Establish a platform to connect pet lovers and create a dedicated space for the pet community.| 
|BR04  |  Date consistency  | The published date of a post or comment must be earlier than or equal to the current date. |
|BR05  |  User deletion |  When a user is deleted, their content becomes anonymous, ensuring privacy and continuity of discussions.  |
|BR06  |  User interaction with own content | Users are allowed to like and comment their own posts. |

<p style="text-align: center;"> Table 10: Pawpals business rules</p>

#### 3.2. Technical requirements
| Identifier | Name | Description |
| ---------- | :----: | ----------- |
| **TR01** | **Availability**  | **The system must ensure 99% uptime within each 24-hour period. For PawPals, high availability ensures that users can consistently connect and engage without disruptions, maintaining an active community at all times.** |
| TR02 | Accessibility | The system must be accessible to all users, regardless of disabilities or the browser they use. |
| TR03 | Usability | The system must be straightforward and easy for users to navigate. |
| TR04 | Performance | The system must respond in under 2 seconds to maintain user engagement. |
| TR05 | Web Application | The system must be a web application with dynamic content, using HTML5, JavaScript, CSS3, and PHP. |
| TR06 | Portability | The server-side system must run smoothly across different platforms (e.g., Linux, Mac OS). |
| TR07 | Database | PostgreSQL version 16.4 must be used for database management. |
| **TR08** | **Security** | **The system must use authentication and verification processes to prevent unauthorized access. Security is essential to protect sensitive user data and foster trust. PawPals must prevent unauthorized access to ensure users feel safe sharing information, avoiding data breaches that could harm the platform's reputation.** |
| TR09 | Robustness | The system must be able to manage runtime errors and continue functioning. |
| **TR10** | **Scalability** | **The system must support increased numbers of users and their activities without performance issues. PawPals must be scalable to support community growth, handling increased user activity smoothly. This ensures that as more people join, the platform remains efficient and responsive, delivering a seamless user experience.** |
| TR11 | Ethics | The system must adhere to ethical software practices, such as encrypting passwords to protect user privacy. |

<p style="text-align: center;"> Table 11: PawPals Technical Requirements.</p>

#### 3.3. Restrictions
| Identifier | Name  | Description |
| ------ | ------  | ------ |
| C01 | Deadline |  The system should be ready by the first week of January  |
| C02 | Technology  |The system should use; PostgreSQL as the database, PHP as the programming language on the server, GitLab for collaborative software development, documentation, and versioning, Docker as the virtualization environment, Laravel as the server web framework, NGINX as the web server and HTML, CSS and JavaScript as client languages.    |


<p style="text-align: center;"> Table 12: PawPals restrictions.</p>


---


## A3: Information Architecture


The following section gives an overview over the information architecture to define and refine user requirements for PawPals. We preview and test the user interface of PawPals' pages and iterate on the system design to improve it.

### 1. Sitemap

The overall structure and pages of PawPals are presented in Figure 2. PawPals' homepage is the timeline of posts, and it includes authentication pages, content pages (posting, viewing and searching for profiles, group contents and viewing and editing the own profile) and static pages for information and contacts. Depending on whether a user is authenticated or an admin, they will have different page access rights.

![sitemap](uploads/1566b85e18fcb0128256744b7a05c291/sitemap.png)
<p style="text-align: center;"> Figure 2: PawPals' Sitemap.</p>

### 2. Wireframes
The following two wireframes provide an initial visual guide of the website's layout, focusing on structure and functionality. They were designed with the user experience in mind. The first one represents the Home page, showcasing how users will initially interact with the site after loging in.  The second one is a User Profile page, showing the information and elements available when viewing another user's profile.


#### UI01: Home Page

![wireframe1.svg.drawio.svg](uploads/e8792ee38cfb976775a345f56b7934dd/wireframe1.svg.drawio.svg)
<p style="text-align: center;"> Figure 3: Home page wireframe </p>

1. When the user click in the circle a drop-down will appear with two options: 
- Settings
- Logout

#### UI30: User Profile Page

![UserProfileWireframe](uploads/5317d5832a215f69bd61ef1512880f81/UserProfileWireframe.png)
<p style="text-align: center;"> Figure 4: User Profile page wireframe </p>

---



# Revision history

Changes made to the first submission:
1. Clarify user groups post/comment author and group owner/member in A1 (23/10/2024)
2. Update the user story 29 to be more precise, the propose it is the same (22/12/2024)


***
GROUP24121, 7/10/2024

* Rodrigo Rodrigues, up202108749@fe.up.pt (Editor)
* Paula Frindte, up202401597@fe.up.pt 
* Miguel Aréjula Aísa, up202402361@fe.up.pt
* Diogo Rocha, up201606166@fe.up.pt