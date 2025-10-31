# EAP: Architecture Specification and Prototype
These artifacts detail the high-level architecture of the information system and the vertical prototype developed to validate it's design.

## A7: Web Resources Specification

This artifact outlines the web resources for the vertical prototype, organized by modules and their associated access permissions. Using the OpenAPI standard, it specifies each resource's URL, HTTP methods, parameters, and response formats. This ensures clear guidelines for implementation and integration.

### 1. Overview

Next, we present the modules that exist in our system.

| Module | Description of Module |
|------|--------------------|
| M01: Authentication | Web resources associated with authentication in the system. Includes the following system features: registration, login, logout, and password recovery. |
| M02: Users | Web resources associated with own or other users' profiles. Includes the following system features: see other users' profiles, follow and unfollow them, see and edit own profile. |
| M03: Posts | Web resources associated with posts. Includes the following system features: see homepage, see other users' posts, see, create and edit own posts. |
| M04: Comments | Web resources associated with comments on posts. Includes the following system features: creating, updating and deleting comments on a post and retrieving all comments on a post. |
| M05: Groups | Web resources associated with groups. Includes the following system features: creating and deleting groups, retrieving and updating group information, creating and deleting messages from groups and retrieving and updating messages from groups. |
| M06: Search | Web resources associated with search functionality. Includes the following system features: searching across all resources. |
| M07: Admin | Web resources associated with administering posts, comments, messages, and users. Includes the following system features: retrieving user lists, retrieving user details, and deleting users.  |
| M08: Pictures | Web resources associated with handling pictures. Includes the following system features: uploading and showing profile pictures and post pictures. |
| M09: Messages | Web resources associated with messaging. Includes the following system features: sending, retrieving, and deleting messages. |
| M010: Bans | 	Web resources associated with user bans. Includes the following system features: creating, retrieving, updating, and deleting bans, and unblocking users. |
| M011: Appeals | Web resources associated with user appeals. Includes the following system features: creating appeals, retrieving appeals, updating appeal statuses, and deleting appeals. |
| M012: Notifications | Web resources associated with notifications. Includes the following system features: creating, retrieving, updating, and deleting notifications for users. |

Table 65: Modules of PawPals

### 2. Permissions

In this section, we define the different permissions in our system.

| Identifier | Permission | Description |
|------|-----|---------------|
| PUB | Public | Non-authenticated user |
| USR | User | Authenticated user |
| OWN | Owner | Authenticated user that owns an instance, e.g. a post, a comment, a group |
| ADM | Admin | System administrator |

Table 66: Permission in PawPals' system

### 3. OpenAPI Specification
Documenting our system is very important, which is why we have created a YAML file where we define the different endpoints. We have listed all the endpoints that have been implemented and the ones we anticipate needing. This document will be updated in the future to correct any mistakes and adapt to the evolving system.
[https://gitlab.up.pt/lbaw/lbaw2425/lbaw24121/-/blob/main/project/a7_openapi.yaml](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24121/-/blob/main/project/a7_openapi.yaml)


```yaml
openapi: 3.0.0
info:
  version: 1.0.0
  title: PawPals API
  description: API for the LBAW 2024/2025 project
externalDocs:
  description: Find more info here.
  url: 'https://gitlab.up.pt/lbaw/lbaw2425/lbaw24121'
tags:
  - name: 'M01: Authentication'
  - name: 'M02: Users'
  - name: 'M03: Posts'
  - name: 'M04: Comments'
  - name: 'M05: Groups'
  - name: 'M06: Search'
  - name: 'M07: Admin'
  - name: 'M08: Pictures'
  - name: 'M09: Messages'
  - name: 'M10: Bans'
  - name: 'M11: Appeals'
  - name: 'M12: Notifications'
  - name: 'M13: Static pages'
paths:
  /register:
   get:
      operationId: R101
      summary: 'R101: Register Form'
      description: 'Provide new user registration form. Access: PUB'
      tags:
       - 'M01: Authentication'
      responses:
       '200':
        description: 'Show Registration Form.'
   post:
      operationId: R102
      summary: 'R102: Register Action'
      description: 'Processes the new user registration form submission. Access: PUB'
      tags:
       - 'M01: Authentication'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                username:
                  type: string
                firstname:
                  type: string
                surname:
                  type: string
                password:
                  type: string
                  format: password
                confirmPassword:
                  type: string
                  format: password
                email:
                  type: string
                  format: email
                bio_description:
                  type: string
                is_public:
                  type: boolean
                type:
                  type: string
                picture:
                  type: string
                  format: binary
              required:
                - username
                - firstname
                - surname
                - password
                - confirmPassword
                - email
                - type
      responses:
        '302':
          description: 'Redirect after processing the new user information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful registration. Redirect to homepage.'
                  value: '/home'
                302Failure:
                  description: 'Failed registration. Redirect to login form.'
                  value: '/login'
  /login:
    get:
      operationId: R103
      summary: 'R103: Login Form'
      description: 'Provide login form. Access: PUB'
      tags:
      - 'M01: Authentication'
      responses:
        '200':
          description: 'Show Login Form.'
    post:
      operationId: R104
      summary: 'R104: Login Action'
      description: 'Processes the login form submission. Access: PUB'
      tags:
      - 'M01: Authentication'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email:
                  type: string
                  format: email
                password:
                  type: string
                  format: password
              required:
              - email
              - password
      responses:
        '302':
          description: 'Redirect after processing the login credentials.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful login. Redirect to homepage.'
                  value: '/home'
                302Error:
                  description: 'Failed login. Redirect to login form.'
                  value: '/login'
  /logout:
    post:
      operationId: R105
      summary: 'R105: Logout Action'
      description: 'Logout the current authenticated user. Access: USR, ADM'
      tags:
      - 'M01: Authentication'
      responses:
        '302':
          description: 'Redirect after processing logout.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful logout. Redirect to homepage.'
                  value: '/home'
  /password/reset:
    post:
      operationId: R106
      summary: 'R106: Request Password Recovery Action'
      description: 'Initiates the password recovery process by sending a token via email to the user.'
      tags:
        - 'M01: Authentication'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email:
                  type: string
                  format: email
              required:
                - email
      responses:
          '200':
            description: 'Success. Password recovery email sent successfully.'
          '400':
            description: 'Failure. Invalid input.'
          '404':
            description: 'Failure. Email does not match any user'
          '500':
            description: 'Failure. Internal Server Error - Unable to process request.'
  /password/set:
    post:
      operationId: R107
      summary: 'R107: Password Recovery Action'
      description: 'Set a new password using the recovery token.'
      tags:
        - 'M01: Authentication'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                token:
                  type: string
                newPassword:
                  type: string
                  format: password
                confirmPassword:
                  type: string
                  format: password
              required:
                - token
                - newPassword
                - confirmPassword
      responses:
        '200':
          description: 'Success. Password updated.'
        '400':
          description: 'Failure. Invalid token or password format'
        '404':
          description: 'Failure. Token not found or expired.'
        '500':
          description: 'Failure. Internal Server Error - Unable to process request'
  /user/{id}:
    get:
      operationId: R201
      summary: 'R201: View User Profile'
      description: 'Show one individual user profile. Access: PUB, USR, ADM'
      tags:
      - 'M02: Users'
      parameters:
        - in: path
          name: id
          schema:
            type: string
          required: true
      responses:
        '200':
          description: 'Success. Show User Profile.'
        '404':
          description: 'Failure. User Profile not found.'
  /user/edit/{id}:
    get:
      operationId: R202
      summary: 'R202: User Profile Edit'
      description: 'Shows the user profile edit page. Access: USR'
      tags:
        - 'M02: Users'
      parameters:
        - in: path
          name: id
          schema:
            type: string
          required: true
      responses:
        '200':
          description: 'Ok. Show edit profile.'
        '401':
          description: 'Unauthorized. You can only edit your own profile.'
          headers:
            Location:
              schema:
                type: string
              examples:
                401Success:
                  description: 'Unauthorized. Redirect to user profile.'
                  value: '/user/{username}'
    put:
      operationId: R203
      summary: 'R203: User Profile Edit Action'
      description: 'Processes and saves the changes made by user. Access: USR'
      tags:
        - 'M02: Users'
      parameters:
        - in: path
          name: id
          schema:
            type: string
          required: true
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                id:
                  type: integer
                username:
                  type: string
                firstname:
                  type: string
                surname:
                  type: string
                password:
                  type: string
                  format: password
                confirmPassword:
                  type: string
                  format: password
                email:
                  type: string
                  format: email
                bio_description:
                  type: string
                is_public:
                  type: boolean
                type:
                  type: string
                picture:
                  type: string
                  format: binary
              required:
                - id
                - username
                - firstname
                - surname
                - password
                - confirmPassword
                - email
                - type
      responses:
        '302':
          description: 'Ok. Redirect after processing the new user information.'
          headers:
            Location:
              schema:
                type: string
              example:
                302Success:
                  description: 'Successful update. Redirect to user profile page.'
                  value: '/user/{id}'
                302Failure:
                  description: 'Failed update. Redirect profile edit page.'
                  value: '/user/edit'
  /user/delete:
    delete:
      operationId: R204
      summary: 'R204: Delete Profile'
      description: 'Delete profile. Access: USR, ADM'
      tags:
        - 'M02: Users'
      requestBody:
          required: true
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  id:
                    type: integer
                required:
                  - id
      responses:
        '302':
          description: 'Ok. Redirect after deleting user profile.'
          headers:
            Location:
              schema:
                type: string
              example:
                302Success:
                  description: 'Successful. Redirect to login page.'
        '403':
          description: 'Failure. Unauthorized action.'
  /home:
    get:
      operationId: R301
      summary: 'R301: View Homepage'
      description: 'Show homepage. Access: PUB, USR, ADM'
      tags:
        - 'M03: Posts'

      responses:
        '200':
          description: 'Ok. Show the home page.'
  /post/{post_id}:
      get:
        operationId: R302
        summary: 'R302: View Post'
        description: 'Show one post. Access: PUB, USR, OWN'
        tags:
          - 'M03: Posts'
        parameters:
        - in: path
          name: post_id
          schema:
            type: integer
          required: true
          description: ID of the post  
  
        responses:
          '200':
            description: 'Ok. Show the post page.'
          '302':
            description: 'Unauthorized. Redirect after unauthorized request.'
            headers:
              Location:
                schema:
                  type: string
                example:
                    302Success:
                      description: 'You need to login or follow this profile if it is private.'
                      value: '/home'

  /post/create:

    post:
      operationId: R303
      summary: 'R303: Create Post Action'
      description: 'Create post. Access: USR'
      tags:
        - 'M03: Posts'

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                description:
                  type: string
                picture:
                  type: string
              required:
                - description
                - picture

      responses:
        '302':
          description: 'Ok. Redirect after processing the new post.'
          headers:
            Location:
              schema:
                type: string
              example:
                302Success:
                  description: 'Success. Post created. Redirect back.'
                302Failure:
                  description: 'Failed. Redirect back.'
  
  /post/{post_id}/edit:
  
    post:
      operationId: R304
      summary: 'R304: Edit Post Action'
      description: 'Edit post. Access: OWN'
      tags:
        - 'M03: Posts'
      parameters:
      - in: path
        name: post_id
        required: true
        schema:
          type: integer
        description: 'ID of the post to edit'

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                description:
                  type: string
                picture:
                  type: string
              required:
                - description
                - picture

      responses:
        '200':
          description: 'Success. Edit saved.'
        '403':
          description: 'Failure. Unauthorized action.'
  
  /post/{post_id}/delete:

    post:
      operationId: R305
      summary: 'R305: Delete Post Action'
      description: 'Delete post. Access: OWN, ADM'
      tags:
        - 'M03: Posts'
      parameters:
      - in: path
        name: post_id
        required: true
        schema:
          type: integer
        description: 'ID of the post to delete'

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                post_id:
                  type: integer
              required:
                  - post_id

      responses:
        '200':
          description: 'Redirect after deleting post.'
        '403':
          description: 'Failure. Unauthorized action.'

  '/post/{id}/comments/create':
    post:
      operationId: R0401
      summary: 'R0401: Create a new comment on a post'
      description: Adds a comment to a post with a given ID
      tags:
        - 'M04: Comments'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: ID of the post
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                postId:
                  type: integer
                  description: ID of the post
                content:
                  type: string
                  description: Content of the comment
              required:
                - postId
                - content
      responses:
        '200':
          description: Comment successfully posted.
        '403':
          description: Post not found. The specified post ID does not exist.
  
  '/post/{postId}/comments/{commentId}':
    get:
      operationId: R0402
      summary: 'R0402: Retrieve all comments from a post'
      description: Fetch all the comments from post with a given ID
      tags:
        - 'M04: Comments'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: ID of the post
      responses:
        '200':
          description: Successfully retrieved post comments.
        '403':
          description: Post not found. The specified post ID does not exist.
    delete:
      operationId: R0404
      summary: 'R0404: Delete a comment from a post'
      description: Removes a comment from a post by specifying the comment ID.
      tags:
        - 'M04: Comments'
      parameters:
        - in: path
          name: postId
          schema:
            type: integer
          required: true
          description: ID of the post
        - in: path
          name: commentId
          schema:
            type: integer
          required: true
          description: ID of the comment to remove
      responses:
        '200':
          description: Comment successfully removed.
        '403':
          description: Unauthorized. You do not have permission to remove this comment.
        '404':
          description: Resource not found. Either the post ID or comment ID does not exist.
    
  '/post/{postId}/comments/{commentId}/edit':
    put:
      operationId: R0403
      summary: 'R0403: Update a comment on a post'
      description: Updates the content of a comment with a given ID
      tags: 
        - 'M04: Comments'
      parameters:
        - in: path
          name: postId
          schema:
            type: integer
          required: true
          description: ID of the post
        - in: path
          name: commentId
          schema:
            type: integer
          required: true
          description: ID of the comment
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                content:
                  type: string
                  description: Content of updated comment
              required:
                - content
      responses:
        '200':
          description: Comment successfully updated.
        '403':
          description: Unauthorized. You do not have permission to perform this action.

##### GROUPS
  
  /group/create:
    post:
      operationId: R0501
      summary: 'R0501: Create a new group'
      description: Creates a new group by creating a new group entry.
      tags: 
        - 'M05: Groups'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                  description: Name of the group
                isPublic:
                  type: boolean
                  description: Privacy status of the group (False is private).
                description:
                  type: string
                  description: Description of the group
                imgId:
                  type: integer
                  description: Image of the group
              required:
                - name
                - description
      responses:
        '200':
          description: Group successfully created.
  
  '/group/{id}/edit':
    put:
      operationId: R0502
      summary: 'R0502: Update group information'
      description: Updated group's information with new values
      tags:
        - 'M05: Groups'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: ID of the group
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                  description: Name of the group
                isPublic:
                  type: boolean
                  description: Privacy status of the group (False is private).
                description:
                  type: string
                  description: Description of the group
                imgId:
                  type: integer
                  description: Image of the group
      responses:
        '200':
          description: Group successfully updated.
        '403':
          description: Unauthorized. You do not have permission to perform this action.
        '404':
          description: Group not found. The specified group ID does not exist.
  
  '/group/{id}':
    get:
      operationId: R0503
      summary: 'R0503: Retrieve group information'
      description: Fetch all group information associated to the group ID.
      tags: 
        - 'M05: Groups'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: ID of the group
      responses:
        '200':
          description: Successfully retrieved group's information.
        '403':
          description: Unauthorized. You do not have permission to access this resource.
        '404':
          description: Group not found. The specified group ID does not exist.
    delete:
      operationId: R0504
      summary: 'R0504: Delete a group'
      description: Delete a group with a specific ID.
      tags:
        - 'M05: Groups'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: ID of the group to delete
      responses:
        '200':
          description: Successfully retrieved group's information.
        '403':
          description: Unauthorized. You do not have permission to perform this action.
        '404':
          description: Group not found. The specified group ID does not exist.
      
  '/group/{id}/message/create':
    post:
      operationId: R0505
      summary: 'R0505: Create message on group'
      description: Create a new message on a group with a given ID.
      tags: 
        - 'M05: Groups'
      parameters: 
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: ID of the group
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                content:
                  type: string
                  description: Content of the message
              required: 
                - content
      responses:
        '200':
          description: Message successfully posted.
        '403':
          description: Unauthorized. You do not have permission to create this message.
        '404':
          description: Group not found. The specified group ID does not exist.
  '/group/{id}/message':  
    get:
      operationId: R0506
      summary: 'R0506: Retrieve messages from group'
      description: Fetch all messages associated to the group ID.
      tags: 
        - 'M05: Groups'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: ID of the group
      responses:
        '200':
          description: Successfully retrieved group's information.
        '403':
          description: Unauthorized. You do not have permission to access this resource.
        '404':
          description: Group not found. The specified group ID does not exist.
  '/group/{groupId}/message/{messageId}':
    delete:
      operationId: R0507
      summary: 'R0507: Delete a message from group'
      description: Delete a message with a specific ID from a group with a specific ID.
      tags:
        - 'M05: Groups'
      parameters:
        - in: path
          name: groupId
          schema:
            type: integer
          required: true
          description: ID of the group to delete
        - in: path
          name: messageId
          schema:
            type: integer
          required: true
          description: ID of the message to delete
      responses:
        '200':
          description: Successfully deleted message.
        '403':
          description: Unauthorized. You do not have permission to perform this action.  
        '404':
          description: Resource not found. Either the group ID or message ID does not exist.
  
  '/group/{groupId}/message/{messageId}/edit':
    put:
      operationId: R0508
      summary: 'R0508: Update a message from group'
      description: Update a message with a specific ID from a group with a specific ID.
      tags:
        - 'M05: Groups'
      parameters:
        - in: path
          name: groupId
          schema:
            type: integer
          required: true
          description: ID of the group to update
        - in: path
          name: messageId
          schema:
            type: integer
          required: true
          description: ID of the message to update
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                content:
                  type: string
                  description: Content of the message
              required: 
                - content
      responses:
        '200':
          description: Successfully updated content of message.
        '403':
          description: Unauthorized. You do not have permission to perform this action.  
        '404':
          description: Resource not found. Either the group ID or message ID does not exist.

### SEARCH
  /search:
    get:
      operationId: R0601
      summary: 'R0601: Search across all resources'
      description: Allows users to search for posts, users, or groups using a single endpoint.
      tags:
        - 'M06: Search'
      parameters:
        - in: query
          name: query
          schema:
            type: string
          required: true
          description: The search keyword or phrase
        - in: query
          name: type
          schema:
            type: string
            enum: [posts, users, groups]
          description: Filter results by resource type (posts, users, groups).
      responses:
        '200':
          description: Successfully retrieved search results.
        '400':
          description: Invalid search query.
### M07: Admin
  /admin/users:
    get:
      operationId: R0701
      summary: 'R0701: Retrieve list of all users'
      description: Returns a list of all users registered in the system.
      tags: 
        - 'M07: Admin'
      responses:
        '200':
          description: Successfully retrieved users list.
        '403':
          description: Unauthorized. You do not have permission to access this resource.
  
  /admin/users/{id}:
    get:
      operationId: R0702
      summary: 'R0702: Retrieve user details'
      description: Returns details of a specific user by ID.
      tags: 
        - 'M07: Admin'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: ID of the user
      responses:
        '200':
          description: Successfully retrieved user details.
        '403':
          description: Unauthorized. You do not have permission to access this resource.
        '404':
          description: User not found. The specified user ID does not exist.

    delete:
      operationId: R0703
      summary: 'R0703: Delete a user'
      description: Deletes a user by ID.
      tags: 
        - 'M07: Admin'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: ID of the user to delete
      responses:
        '200':
          description: User successfully deleted.
        '403':
          description: Unauthorized. You do not have permission to perform this action.
        '404':
          description: User not found. The specified user ID does not exist.

  ### M08: Pictures
  /pictures:
    post:
      operationId: R0801
      summary: 'R0801: Upload a new picture'
      description: Allows users to upload a new picture.
      tags: 
        - 'M08: Pictures'
      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              type: object
              properties:
                file:
                  type: string
                  format: binary
                  description: Picture file to upload
      responses:
        '200':
          description: Picture successfully uploaded.
        '403':
          description: Unauthorized. You do not have permission to upload pictures.

  '/pictures/{id}':
    get:
      operationId: R0802
      summary: 'R0802: Retrieve picture details'
      description: Retrieves details of a specific picture by ID.
      tags: 
        - 'M08: Pictures'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: ID of the picture
      responses:
        '200':
          description: Successfully retrieved picture details.
        '404':
          description: Picture not found. The specified picture ID does not exist.

    delete:
      operationId: R0803
      summary: 'R0803: Delete a picture'
      description: Deletes a picture by ID.
      tags: 
        - 'M08: Pictures'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: ID of the picture to delete
      responses:
        '200':
          description: Picture successfully deleted.
        '403':
          description: Unauthorized. You do not have permission to delete this picture.
        '404':
          description: Picture not found. The specified picture ID does not exist.

  ### M09: Messages
  /messages:
    post:
      operationId: R0901
      summary: 'R0901: Send a message'
      description: Allows a user to send a message.
      tags: 
        - 'M09: Messages'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                recipientId:
                  type: integer
                  description: ID of the message recipient
                content:
                  type: string
                  description: Content of the message
              required:
                - recipientId
                - content
      responses:
        '200':
          description: Message successfully sent.
        '403':
          description: Unauthorized. You do not have permission to send this message.

  '/messages/{id}':
    get:
      operationId: R0902
      summary: 'R0902: Retrieve message details'
      description: Retrieves details of a specific message by ID.
      tags: 
        - 'M09: Messages'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: ID of the message
      responses:
        '200':
          description: Successfully retrieved message details.
        '403':
          description: Unauthorized. You do not have permission to view this message.
        '404':
          description: Message not found. The specified message ID does not exist.

    delete:
      operationId: R0903
      summary: 'R0903: Delete a message'
      description: Deletes a message by ID.
      tags: 
        - 'M09: Messages'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: ID of the message to delete
      responses:
        '200':
          description: Message successfully deleted.
        '403':
          description: Unauthorized. You do not have permission to delete this message.
        '404':
          description: Message not found. The specified message ID does not exist.

  /bans:
    post:
      operationId: R1001
      summary: 'R1001: Create a new ban for a user'
      description: Blocks a user by creating a new ban entry.
      tags:
        - 'M10: Bans'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                id:
                  type: integer
                  description: Id of the user to ban
              required:
                - id
      responses:
        '302':
          description: Redirect after processing the ban.
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Ban successfully created. Redirect to bans list.'
                  value: '/bans'
                302Error:
                  description: 'Failed to create ban. Redirect to ban creation form.'
                  value: '/bans/create'
        '403':
          description: Unauthorized. You do not have permission to perform this action.
  '/bans/{id}':
    get:
      operationId: R1002
      summary: 'R1002: Show all bans for a user'
      description: Get all ban records associated with a user by id and show it.
      tags:
        - 'M10: Bans'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: Id of the user
      responses:
        '200':
          description: Successfully gotten user bans.
        '403':
          description: Unauthorized. You do not have permission to access this resource.
    delete:
      operationId: R1003
      summary: 'R1003: Delete a specific ban'
      description: Removes a ban for a user by specifying the ban id.
      tags:
        - 'M10: Bans'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: Id of the ban to delete
      responses:
        '200':
          description: Ban successfully deleted.
        '403':
          description: Unauthorized. You do not have permission to delete this ban.
        '404':
          description: Ban not found. The specified ban id does not exist.
  /bans/unblock:
    put:
      operationId: R1004
      summary: 'R1004: Unblock a user'
      description: Updates a ban to set it as inactive
      tags:
        - 'M10: Bans'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                id:
                  type: integer
                  description: Id of the user to unblock
              required:
                - id
      responses:
        '200':
          description: User successfully unblocked.
        '403':
          description: Unauthorized. You do not have permission to perform this action.
  /bans/reason:
    put:
      operationId: R1005
      summary: 'R1005: Update ban reason'
      description: Modifies the reason for an existing ban.
      tags:
        - 'M10: Bans'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                id:
                  type: integer
                  description: Id of the ban to update
                reason:
                  type: string
                  description: New reason for the ban
              required:
                - id
                - reason
      responses:
        '200':
          description: Ban reason successfully updated.
        '403':
          description: Unauthorized. You do not have permission to perform this action.
  /appeals:
    post:
      operationId: R1101
      summary: 'R1101: Create a new appeal for a ban'
      description: Submits a new appeal for a ban.
      tags:
        - 'M11: Appeals'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                ban_id:
                  type: integer
                  description: Id of the ban to appeal
                reason:
                  type: string
                  description: Reason for the appeal
                date:
                  type: string
                  format: date
                  description: Date of the appeal
              required:
                - ban_id
                - reason
      responses:
        '200':
          description: Appeal successfully created.
        '403':
          description: Unauthorized. You do not have permission to perform this action.

  '/appeals/{ban_id}':
    get:
      operationId: R1102
      summary: 'R1102: Get and show all appeals for a ban'
      description: Returns all appeals associated with a specific ban id.
      tags:
        - 'M11: Appeals'
      parameters:
        - in: path
          name: ban_id
          schema:
            type: integer
          required: true
          description: Id of the ban
      responses:
        '200':
          description: Successfully retrieved appeals.
        '403':
          description: Unauthorized. You do not have permission to access this resource.

  '/appeals/{id}/status':
    put:
      operationId: R1103
      summary: 'R1103: Update the status of an appeal'
      description: Changes the status of an existing appeal.
      tags:
        - 'M11: Appeals'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                status:
                  type: boolean
                  description: New status of the appeal 
              required:
                - status
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: Id of the appeal to update
      responses:
        '200':
          description: Appeal status successfully updated.
        '403':
          description: Unauthorized. You do not have permission to perform this action.

  '/appeals/{id}/reason':
    put:
      operationId: R1104
      summary: 'R1104: Update the reason of an appeal'
      description: Modifies the reason of an existing appeal.
      tags:
        - 'M11: Appeals'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                reason:
                  type: string
                  description: New reason of the appeal
              required:
                - reason
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: Id of the appeal to update
      responses:
        '200':
          description: Appeal reason successfully updated.
        '403':
          description: Unauthorized. You do not have permission to perform this action.

  '/appeals/{id}':
    delete:
      operationId: R1105
      summary: 'R1105: Delete an appeal'
      description: Removes an appeal by specifying the appeal id.
      tags:
        - 'M11: Appeals'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: Id of the appeal to delete
      responses:
        '200':
          description: Appeal successfully deleted.
        '403':
          description: Unauthorized. You do not have permission to delete this appeal.
        '404':
          description: Appeal not found. The specified appeal id does not exist.

  /notifications:
    post:
      operationId: R1201
      summary: 'R1201: Create a notification'
      description: Creates a new notification for a user.
      tags:
        - 'M12: Notifications'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                userId:
                  type: integer
                  description: Id of the user to notify
                description:
                  type: string
                  description: Notification message
              required:
                - userId
                - description
      responses:
        '200':
          description: Notification successfully created.
        '403':
          description: Unauthorized. You do not have permission to perform this action.

  '/notifications/{id}':
    put:
      operationId: R1202
      summary: 'R1202: Update a notification'
      description: Updates an existing notification.
      tags:
        - 'M12: Notifications'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                description:
                  type: string
                  description: New notification message
              required:
                - description
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: Id of the notification to update
      responses:
        '200':
          description: Notification successfully updated.
        '403':
          description: Unauthorized. You do not have permission to perform this action.

    delete:
      operationId: R1203
      summary: 'R1203: Delete a notification'
      description: Deletes a notification by specifying the notification id.
      tags:
        - 'M12: Notifications'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: Id of the notification to delete
      responses:
        '200':
          description: Notification successfully deleted.
        '403':
          description: Unauthorized. You do not have permission to delete this notification.
        '404':
          description: Notification not found. The specified notification id does not exist.

  '/notifications/user/{userId}':
    get:
      operationId: R1204
      summary: 'R1204: Get and show notifications for a user'
      description: Retrieves all notifications for a specific user, optionally filtered.
      tags:
        - 'M12: Notifications'
      parameters:
        - in: path
          name: userId
          schema:
            type: integer
          required: true
          description: Id of the user
        - in: query
          name: filter
          schema:
            type: string
          description: Optional filter for notifications
      responses:
        '200':
          description: Successfully retrieved notifications.
        '403':
          description: Unauthorized. You do not have permission to access this resource.

  /about:
    get:
      operationId: R1301
      summary: 'R1301: About Us'
      description: 'Show information about us.'
      tags:
        - 'M13: Static pages'
      responses:
        '200':
          description: 'Successfully shown information about us.'

  /faq:
    get:
      operationId: R1302
      summary: 'R1302: FAQ'
      description: 'Show asked questions.'
      tags:
        - 'M13: Static pages'
      responses:
        '200':
          description: 'Successfully shown FAQ.'

  /contacts:
    get:
      operationId: R1303
      summary: 'R1303: Contacts'
      description: 'Show contact information.'
      tags:
        - 'M13: Static pages'
      responses:
        '200':
          description: 'Successfully shown contact information.'

  /help:
    get:
      operationId: R1304
      summary: 'R1304: Help'
      description: 'Show help information.'
      tags:
        - 'M13: Static pages'
      responses:
        '200':
          description: 'Successfully shown help information.'
```

---


## A8: Vertical prototype

The vertical prototype is a functional representation of a core feature of our system, focusing on providing a working model of the key functionality. It includes the essential elements.

This prototype aims to gather feedback, identify potential issues, and refine the system design before moving on to full-scale development. It allows stakeholders to visualize the end product and ensures alignment with the intended user experience.

### 1. Implemented Features

#### 1.1. Implemented User Stories

| User Story reference | Name      | Priority    | Responsible        | Description                                           |
| -------------------- | --------- | ----------- | ------------------ | ----------------------------------------------------- |
|US01|View Public Timeline|high|Miguel|As a *User*, I want to view the public timeline, so that I can see the latest posts by public profiles|
|US03|Search for Public Users|high|Rodrigo |As a *User*, I want to search for public profiles, so that I can find them and see their profiles and posts|
|US08|Sign-up|high|Paula|As a *Guest*, I want to register myself into the system, so that I can sign-in to the system|
|US09|Sign-in|high|Paula|As a *Guest*, I want to sign-in to the system, so that I can access priviliged information|
|US12|View User profiles|high|Miguel|As an *Authenticated User*, I want to view user profiles, so that I can see their profile details and posts|
|US13|Create Posts|high|Diogo|As an *Authenticated User*, I want to create posts, so that I can share content with my followers|
|US14|Sign-out|high|Paula|As an *Authenticated User*, I want to sign-out, so that I can either sign-in with another profile or finish the interaction with PawPals|
|US15|View Profile|high|Miguel| As an *Authenticated User*, I want to view my profile, so that I can see all my profile details and my profile picture|
|US16|Edit Profile|high|Miguel|As an *Authenticated User*, I want to edit my profile, so that I can edit all my profile details and change my profile picture|
|US17|Search for Posts, Comments, Groups and Users|medium|Rodrigo|As an *Authenticated User*, I want to search for users, groups, posts and comments, so that I can find and look at them|
|US31|View All User Accounts|high|Miguel|As an *Administrator*, I want to view all user accounts, so that I can monitor user accounts and detect undesired accounts|
|US32|Edit All User Accounts|high|Miguel|As an *Administrator*, I want to edit all user accounts , so that I can change undesired or wrong profile information or give them administrator rights|
|US33|Create User Accounts|high|Miguel|As an *Administrator*, I want to create user accounts, so that I can appoint additional normal and administrator accounts|
|US34|Search All User Accounts|high|Miguel|As an *Administrator*, I want to search for all user accounts, so that I can find and investigate inappropriate accounts|
| US48 | Edit post | high |Diogo| As a *Post Author*, I want to edit my post, so that I can correct a mistake I made.|
| US49 | Delete post | high |Diogo| As a *Post Author*, I want to delete my own post, so that I can remove content that is outdated, incorrect, or no longer relevant.|



#### 1.2. Implemented Web Resources



Module M01: Authentication  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R0101: Login Form | GET /login |
| R0102: Login Action | POST /login |
| R0103: Logout Action | GET /logout |
| R0104: Register Form | GET /register |
| R0105: Register Action | POST /register |



Module M02: Users  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R0201: View User Profile | GET /user/{id} |
| R0202: Edit Profile Form | GET /user/edit/{id} |
| R0203: Edit Profile Action | PUT /user/edit/{id} |



Module M03: Posts  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R0301: List Posts | GET /posts |
| R0302: View Post | GET /posts/{id} |
| R0303: Create Post Form | GET /posts/create |
| R0304: Create Post Action | POST /posts |
| R0305: Edit Post Form | GET /posts/{id}/edit |
| R0306: Edit Post Action | PUT /posts/{id} |
| R0307: Delete Post | DELETE /posts/{id} |



Module M05: Groups  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R0501: List Posts | GET /groups/search |
| R0502: View Post | GET /groups |
| R0503: Create Post Form | GET /groups/create |
| R0504: Create Post Action | POST /groups |
| R0505: Edit Post Form | GET /groups/{id}/edit |
| R0506: Edit Post Action | PUT /groups/{id} |
| R0507: Delete Post | GET /groups/{id} |
| R0508: Group Messages | GET /groups/{id}/messages |



Module M06: Search  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R0601: User/Admin Search | GET /search |

### 2. Prototype
To run our system using the published image, execute the following command:
 ```bash
 docker run -d --name lbaw24121 -p 8000:80 gitlab.up.pt:5050/lbaw/lbaw2425/lbaw24121
```

**Credentials:**
    
- Admin User: **admin@admin.com / 12345678**
    
- Regular User: **are@gmail.com / 12345678**


This is the link to the prototype code:
[https://gitlab.up.pt/lbaw/lbaw2425/lbaw24121/-/tree/main/project](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24121/-/tree/main/project)


---


# Revision history

Changes made to the first submission:
None

***
GROUP24121, 26/11/2024

* Paula Frindte, up202401597@fe.up.pt 
* Rodrigo Rodrigues, up202108749@fe.up.pt
* Miguel Aréjula Aísa, up202402361@fe.up.pt
* Diogo Rocha, up201606166@fe.up.pt (Editor)