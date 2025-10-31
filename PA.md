# PA: Product and Presentation
## A9: Product
PetPawls is a social network designed for the pet community. Developed over four months as part of the LBAW course at the University of Porto, this project represents the culmination of all previous artifacts. The platform is a server-side web application built by a team of four students using the PHP framework Laravel and PostgreSQL as the database.
The final version can be access in the following link.[Link](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24121) 

The project can be run using the Docker image available in the GitLab repository. To do so, follow the instructions provided in the following link:
```bash
docker run -d --name lbaw24121 -p 8000:80 gitlab.up.pt:5050/lbaw/lbaw2425/lbaw24121
```

### 2. Usage
Once the docker is running, you must open a navigator, we recommend Google Chrome and write the following url: 
```
http://localhost:8000/home
```
Then you can use the web as a guest, create a new account or login in with an existing account.After logging in, the web application will automatically redirect to the appropriate homepage. If the logged-in user is an admin, they will be redirected to the admin homepage.

#### 2.1. Administration Credentials

| Email | Password |
| -------- | -------- |
| adminMiguel@gmail.com    | adminMiguel |

#### 2.2. User Credentials

| Email  | Password |
| ------------- | --------- |
| arejula11@gmail.com | arejula11|
| vet_rafa@gmail.com  | vetrafael |


#### 2.3. Mailtrap Credential

| Username | Password |
| -------- | -------- |
| up202401597@up.pt    | D5hp9\$CH_$tMjR- |

### 3. Application Help

Features that help the user navigate through the website were implemented for the main features and in the static pages.

Static pages include the about us, faq and help and contact section. The about us section informs the user about the purpose and admins behind the PetPawls platform (Figure 6). The FAQ & Help page includes frequently asked questions about the website and navigation helps (Figure 7). If these questions do not cover the user's issues, they can ask about their issues via the contact form (Figure 8).

Moreover, contextual help and input validation was implemented. The input validation, consisting of placeholders, contextual help and server-side validation is described in Section 4. Moreover, on success or failure to perform actions, contextual messages are given. For example, after a successfull logout, we get a message (Figure 9). Or, in the password recovery, when entering an email that is not associated with a user email, this issue is adressed (Figure 10).

![about](uploads/6288076adf880911da7e2c3c83cb6554/about.png)
Figure 6: About Us page

![faq](uploads/a960d1c485afec73925fc373b689b6d3/faq.png)
Figure 7: FAQ & Help page

![contact](uploads/b6c96516b69e451a7f647bc69477f589/contact.png)
Figure 8: Contact form

![success_logout](uploads/b297fbaad3e9d675e8d6bc4ec986610f/success_logout.png)
Figure 9: Contextual success message after logout

![failure_recovery](uploads/d3b288279ce5ecfdad775a7433437c94/failure_recovery.png)
Figure 10: Contextual failure message after password recovery

### 4. Input Validation

For all forms, placeholders, contextual help and server-side validation was implemented. 

For example, in the registration form, each input field is described in a placeholder (Figure 11). Moreover, not filling out a required field, not entering a valid email, or the password and password confirmation do not match, a contextual help element appears to inform the user about these problems (Figure 12). When submitting the form despite those problems, all information is contained and more help is given with pop-ups next to the relevant input fields, resulting from server-side validation (Figure 13). 

This holds for all forms on the website: registration, login, password recovery, post creation, group creation, comment, contact, change password, change profile visibility.

![placeholder](uploads/732518dfcdcdaa1d6d0c830128836bb5/placeholder.png)
Figure 11: Placeholders in registration Form

![contextual](uploads/bf526bc8099bd550607e2c37f36e95db/contextual.png)
Figure 12: Contextual help in registration form

![server-side](uploads/2a2d8e06c3219d0a762f79e89e477ebf/server-side.png)
Figure 13: Server-side implementation messages in registration form

### 5. Check Accessibility and Usability
Ensuring accessibility and usability is crucial for delivering an inclusive and user-friendly application. Accessibility focuses on enabling all users, including those with disabilities, to interact with the platform effectively. Usability evaluates the ease of use and user experience, ensuring that the application is intuitive and meets user expectations.

To verify compliance with these principles, we utilized checklists to systematically assess the application:
Accessibility: [Checklist](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24121/-/blob/main/project/checklists/AccessibilityChecklist.pdf?ref_type=heads) (16/18)
Usability: [Checklist ](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24121/-/blob/main/project/checklists/UsabilityChecklist.pdf?ref_type=heads) (22/28)


### 6. HTML & CSS Validation
Validate the HTML and CSS is so important to ensure that our code is correct and does not contain any mistake. To do it we used the following tools in the user profile page.
- HTML: https://validator.w3.org/nu/  
- CSS: https://jigsaw.w3.org/css-validator/  

Here are the links to the PDF files with the results
- In the HTML validation we got some warnings and info messages. They are not so important so we leave it. [HTML](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24121/-/blob/main/project/checklists/htmlValidation.pdf?ref_type=heads)
- That page uses CSS from three files; app.cs, miligram.min.css and viewProfile.css. We only validate the viewProfile.css because is the specific code of that page. We only got one minor error. [CSS](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24121/-/blob/main/project/checklists/viewPorfileCssValidation.pdf?ref_type=heads)

### 7. Revisions to the Project

Throughout the development process we had to improve some details in some components. These revisions are detailed in their respective component pages. Below is a summary of the key changes:  

- **ER**: Improve the clarity in the description of the users, concretely the groups post/comment author and group owner/member. We also improve the user story 29 to be more precise but keeping the same meaning
- **EBD**: The data schema was updated to include the status of follow requests in the `follows` table during submission. Also, the `picture` table was removed, as it was redundant; image paths are now stored directly in the `user` and `post` tables. Group pictures were excluded because they were not defined in the user stories or implemented. Additionally, distinctions were made between default pictures for users and posts, attributes in the `follows` table were renamed for clarity, and minor updates were applied to non-null and default attributes for consistency. It is important to note that these changes are not reflected in the class diagram or the population script.  

- **EAP**: No changes in these component

### 8. Implementation Details

#### 8.1. Libraries Used

> Include reference to all the libraries and frameworks used in the product.  
> Include library name and reference, description of the use, and link to the example where it's used in the product.  

#### 8.2 User Stories
| US Identifier | Name                                      | Module                  | Priority | Team Members | State  |
| ------------- | ----------------------------------------- | ----------------------- | -------- | -------------| ------ |
| US01          | View Public Timeline                     | M02: Users             | high     |      Rodrigo, **Diogo** and Paula        |  100%  |
| US02          | View Public Profiles                     | M02: Users             | high     |     **Miguel**         |  100%  |
| US03          | Search for Public Users                  | M06: Search            | high     |         **Rodrigo**     |  100%  |
| US04          | View About Us page                       | M02: Users             | medium   |        **Paula**      |  100%  |
| US05          | View Contacts page                       | M02: Users             | medium   |        **Paula**      |  100%  |
| US06          | View FAQ page                            | M02: Users             | low      |        **Paula**      |  100%  |
| US07          | View Help page                           | M02: Users             | low      |        **Paula**      |  100%  |
| US08          | Sign-up                                  | M01: Authentication    | high     |       **Paula**       |  100%  |
| US09          | Sign-in                                  | M01: Authentication    | high     |       **Paula**       |  100%  |
| US10          | Recover Password                         | M01: Authentication    | high     |       **Paula**       |  100%  |
| US11          | View Personalized Timeline               | M02: Users             | high     |      Rodrigo, Diogo and **Paula**        |  100%  |
| US12          | View User Profiles                       | M02: Users             | high     |       **Miguel**       |  100%  |
| US13          | Create Posts                             | M03: Posts             | high     |       **Diogo**       |  100%  |
| US14          | Sign-out                                 | M01: Authentication    | high     |      **Paula**        |  100%  |
| US15          | View Profile                             | M02: Users             | high     |       **Miguel**       |  100%  |
| US16          | Edit Profile                             | M02: Users             | high     |       **Miguel**       |  100%  |
| US18          | Comment on Posts                         | M04: Comments          | medium   |       **Diogo**       |  100%  |
| US19          | React to Post                            | M03: Posts             | medium   |     **Diogo**         |  100%  |
| US20          | React to Comment                         | M04: Comments          | medium   |      **Diogo**        |  100%  |
| US21          | Create Group                             | M05: Groups            | medium   |      **Rodrigo**        |  100%  |
| US23          | Delete Account                           | M02: Users             | medium   |        **Miguel**      |  100%  |
| US24          | View Personal Notifications              | M02: Users             | medium   |       **Miguel**       |  100%  |
| US25          | Send Follow Requests                     | M02: Users             | medium   |      **Rodrigo**        |  100%  |
| US26          | Manage Received Follow Requests          | M02: Users             | medium   |       **Rodrigo**       |  100%  |
| US28          | Tag Connections in Posts                 | M03: Posts             | low      |      **Diogo**        |  100%  |
| US29          | Join a Public Group                      | M05: Groups            | low      |       **Rodrigo**       |  100%  |
| US30          | Appeal for Unblock                       | M011: Appeals          | low      |       **Miguel**       |  100%  |
| US31          | View All User Accounts                   | M07: Admin             | high     |      **Miguel**        |  100%  |
| US32          | Edit All User Accounts                   | M07: Admin             | high     |       **Miguel**       |  100%  |
| US33          | Create User Accounts                     | M07: Admin             | high     |       **Miguel**       |  100%  |
| US34          | Search All User Accounts                 | M07: Admin             | high     |         **Miguel**     |  100%  |
| US35          | Block and Unblock User Accounts          | M010: Bans             | medium   |       **Miguel**       |  100%  |
| US36          | Delete User Account                      | M07: Admin             | medium   |      **Miguel**        |  100%  |
| US37          | Edit or Delete Posts                     | M07: Admin             | low      |      **Miguel**        |  100%  |
| US38          | Edit or Delete Comments                  | M07: Admin             | low      |      **Miguel**        |  100%  |
| US39          | Edit or Delete Groups                    | M07: Admin             | low      |      **Miguel**        |  100%  |
| US40          | Edit Group Information                   | M07: Admin             | medium   |      **Miguel**        |  100%  |
| US41          | Remove Member                            | M05: Groups            | medium   |       **Rodrigo**       |  100%  |
| US42          | Add Member                               | M05: Groups            | medium   |       **Rodrigo**       |  100%  |
| US43          | Remove Message from Group                | M09: Messages          | low      |       **Rodrigo**       |  100%  |
| US44          | Delete Group                             | M05: Groups            | low      |       **Rodrigo**       |  100%  |
| US45          | View Group Members                       | M05: Groups            | medium   |       **Rodrigo**       |  100%  |
| US46          | Post on Group                            | M09: Messages          | medium   |       **Rodrigo**       |  100%  |
| US47          | Leave Group                              | M05: Groups            | medium   |       **Rodrigo**       |  100%  |
| US48          | Edit Post                                | M03: Posts             | high     |      **Diogo**        |  100%  |
| US49          | Delete Post                              | M03: Posts             | high     |      **Diogo**        |  100%  |
| US50          | Likes on Own Post Notification           | M012: Notifications    | medium   |     **Miguel**         |  100%  |
| US51          | Comments on Own Posts Notification       | M012: Notifications    | medium   |      **Miguel**        |  100%  |
| US52          | Post Notification                        | M012: Notifications    | high     |      **Miguel**        |  100%  |
| US53          | Manage Post Visibility                   | M03: Posts             | high     |      **Diogo**        |  100%  |
| US54          | Edit Comment                             | M04: Comments          | medium   |       **Diogo**       |  100%  |
| US55          | Delete Comment                           | M04: Comments          | medium   |       **Diogo**       |  100%  |
| US56          | Replies on Own Comment Notification      | M012: Notifications    | low      |      **Miguel**        |  100%  |
| US17          | Search for Posts, Comments, Groups, etc. | M06: Search            | medium   |              |   0%   |
| US22          | Manage Group Invitations                 | M02: Users             | medium   |              |   0%   |
| US27          | Manage Followers                         | M02: Users             | medium   |              |   0%   |

---

## A10: Presentation
### 1. Product presentation

PawPals is an online platform designed to bring pet owners together, fostering a supportive and vibrant community. The platform enables users to share daily pet activities, engage in discussions about training, health, and care, and connect with others who have similar pets. It also promotes pet adoption and rescue connections, enhancing animal welfare and social interaction.

PawPals is a scalable, server-side web application designed to foster a vibrant pet community. Built using the Laravel PHP framework and PostgreSQL database, the platform adheres to modern web development practices to ensure performance and reliability. Emphasizing accessibility, the platform follows best practices to provide a user-friendly interface while maintaining compliance with accessibility standards. Additionally, administrators are equipped with advanced tools for moderation, including user blocking and content management, ensuring community guidelines are upheld.

---

# Revision history

Changes made to the first submission:
None

***
GROUP24121, 26/11/2024

* Paula Frindte, up202401597@fe.up.pt 
* Rodrigo Rodrigues, up202108749@fe.up.pt
* Miguel Aréjula Aísa, up202402361@fe.up.pt (Editor)
* Diogo Rocha, up201606166@fe.up.pt