# EBD: Database Specification Component

> These artifacts describe PawPals' database model, its entities and relations. It includes the conceptual database model, as well as its relational schema, indexes, triggers and transactions and its SQL creation and population scripts.


## A4: Conceptual Data Model

> The conceptual data model for PawPals describes all relevant entities and their relations. It lays the foundation for the database of PawPal.

### 1. Class diagram

> The UML diagram for PawPals is presented in Figure 5. It describes the relevant classes, their associations, multiplicity and roles. Each class is described by its attributes, their constraints and its associations or generalizations with other classes.

![DB.drawio__1_](uploads/c5291a233b2a19f033076a7d26f798a0/DB.drawio__1_.png)
Figure 5: UML diagram of data model

### 2. Additional Business Rules
 
> The following business rules must be considered for but cannot be conveyed in the UML diagram of PawPals’ data model.


|**Identifier**|**Description**|
| ------------------ | ------------------------------------------------ |
|BR07|A user cannot follow themselves.|
|BR08|A user cannot request to follow a user that they already follow.|
|BR09|A user cannot request to join a group that they are already a part of.|
|BR10|A group owner is also a member of the relevant group.|
|BR11|A user can only like a post once.|
|BR12|A user can only like a comment once.|
|BR13|A user can only like or comment posts from users with public profiles or users that they follow.|
|BR14|A user can only message or share a post to a group that they belong to.|

Table 13: PawPals' Additional Business Rules

---


## A5: Relational Schema, validation and schema refinement

> The relational schema represents the structure of our database, defining its tables, primary keys, foreign keys, and attributes. It is the translation of the conceptual data model into a logical model. The corresponding SQL creation script can be found in Appendix A.1.

### 1. Relational Schema

| Relation reference | Relation Compact Notation |
|------|-----|
| R01  | user(<ins>id</ins>, username **UK NN**, firstname **NN**, surname **NN**, password **NN**, email **NN**, bio_description **DF NULL**, is_public **NN DF** True, admin **NN DF** False, type **NN CK** type **IN** Profile_types, profile_picture **NN DF** default_profile_picture) |
| R02  | _discontinued_ |
| R03  | group_participant(<ins>user_id</ins> -> user **NN**, <ins>group_id </ins>-> group **NN**)|
| R04  | groups(<ins>id</ins>, name **NN**, is_public **NN DF** False, description **NN**, owner_id -> user **NN**) |
| R05  | post(<ins>id</ins>, creation_date **NN DF** Today **CK** date <= today, description **DF NULL**, user_id -> user **NN**, post_picture **NN DF** default_post_picture)|
| R06  | comment(<ins>id</ins>, content **NN**, date **NN CK** date <= today, post_id -> post **NN**, user_id -> user **NN**, previous_comment_id -> comment **DF NULL**)|
| R07  | post_like(<ins>post_id</ins> -> post **NN**, <ins>user_id</ins> -> user **NN**)|
| R08  | comment_like(<ins>comment_id</ins> -> comment **NN**, <ins>user_id</ins> -> user **NN**)|
| R09  | post_tag(<ins>post_id</ins> -> post **NN**, <ins>user_id</ins> -> user **NN**)|
| R10  | comment_tag(<ins>comment_id</ins> -> comment **NN**, <ins>user_id</ins>  -> user **NN**)|
| R11  | message(<ins>id</ins>, content **NN**, date **NN DF** Today **CK** date <= today, sender_id -> user **NN**, group_id -> group **NN**)|
| R12  | ban(<ins>id</ins>, reason **NN**, date **NN DF** Today **CK** date <= Today, active **NN DF** True, user_id -> user **NN**)|
| R13  | appeal(<ins>id</ins>, reason **NN**, date **NN DF** Today **CK** date <= Today, status **NN DF** False, ban_id -> ban **NN**)|
| R14  | notification(<ins>id</ins>, description **NN**, date **NN DF** Today **CK** date <= Today, user_id -> user **NN**)|
| R15  | user_notification(<ins>id</ins> -> notification, trigger_user_id  -> user **NN**, response_type **CK** response_type **IN** response_type, user_notification_type **NN CK** user_notification_type **IN** user_notification_type)|
| R16  | post_notification(<ins>id</ins> -> notification, trigger_post_id  -> post **NN**, post_notification_type **NN CK** post_notification_type **IN** post_notification_type)|
| R17  | comment_notification(<ins>id</ins> -> notifications, trigger_comment_id -> comment **NN**, comment_notification_type **NN CK** comment_notification_type **IN** comment_notification_type)|
| R18  | group_owner_notification(<ins>id</ins> -> notification, trigger_group_id -> groups **NN**, group_owner_notification_type **NN CK** group_owner_notification_type **IN** group_owner_notification_type)|
| R19  | group_member_notification(<ins>id</ins> -> notifications, trigger_group_id -> groups **NN**, response_type **CK** response_type **IN** response_type, group_member_notification_type **NN CK** group_member_notification_type **IN** group_member_notification_type)|
| R20  | follows(<ins>user1_id</ins> -> user, <ins>user2_id</ins> -> user, request_status **CK** request_status **IN** response_type **NN**)|


Table 14: PawPals' Relational Schema


Legend:
- UK = UNIQUE KEY
- NN = NOT NULL
- DF = DEFAULT
- CK = CHECK

Our conceptual data model includes a specialization in the notifications class. This means that all notifications share common attributes, but each type also has additional unique attributes or relationships. Therefore, we decided to resolve this by creating a parent class with the common attributes, related to the user, and then child classes with their own specific attributes and relationships, all connected to the parent class. This approach improves our model by simplifying and clarifying its structure through centralized shared data, and it enhances flexibility for future expansion as new notification types or features are added.
### 2. Domains

> We define additional domains for the Date, Default Picture, Profile and Response Type and different Notification Types.

| Domain Name | Domain Specification           |
| ----------- | ------------------------------ |
| Today | DATE DEFAULT CURRENT_DATE |
| Default Profile Picture | PICTURE DEFAULT DEFAULT_PICTURE |
| Default Post Picture | PICTURE DEFAULT DEFAULT_PICTURE |
| Profile Type | ENUM ('pet owner', 'admin', 'veterinarian', 'adoption organization', 'rescue organization') |
| Response Type | ENUM (‘accepted', 'rejected', 'pending') |
| User Notification Type | ENUM('follow_request', 'follow_response', 'start_following') |
| Post Notification Type | ENUM('post_likes', 'post_comments', 'post_tags') |
| Comment Notification Type | ENUM('comment_answer', 'comment_likes', 'comment_tags') |
| Group Owner Notification Type | ENUM('join_request', 'member_leave') |
| Group Member Notification Type | ENUM('join_response', 'new_message', 'group_removed', 'member_removed') |

Table 15: Additional Domains

### 3. Schema validation

> In the following, all functional dependencies are identified and the normalization of all relation schemas is accomplished.  

| **TABLE R01**   | user |
| --------------  | ------------------ |
| **Keys**        | { id, username }     |
| **Functional Dependencies:** |          |
| FD0101             | { id } -> { username, firstname, surname, password, email, bio_description, is_public, admin, type, profile_picture_id } |
| FD0102             | { username } -> { id, firstname, surname, password, email, bio_description, is_public, admin, type, profile_picture_id } |
| **NORMAL FORM**    | BCNF |

Table 16: user schema validation

| **TABLE R02**   | picture |
| --------------  | ------------------ |
| **Keys**        | { id } |
| **Functional Dependencies:** |     |
| FD0103 | { id } -> { image_path } |
| **NORMAL FORM**    | BCNF |

Table 17: picture schema validation

| **TABLE R03**   | group_participant |
| --------------  | ------------------ |
| **Keys**        | { user_id, group_id} |
| **Functional Dependencies:** |   *None*  |
| **NORMAL FORM**    | BCNF |

Table 18: group participant schema validation

| **TABLE R04**   | group |
| --------------  | ------------------ |
| **Keys**        | { id } |
| **Functional Dependencies:** |     |
| FD0104 | { id } -> { name, is_public, description, owner_id, img_id } |
| **NORMAL FORM**    | BCNF |

Table 19: group schema validation

| **TABLE R05**   | post |
| --------------  | ------------------ |
| **Keys**        | { id } |
| **Functional Dependencies:** |     |
| FD0105 | { id } -> { creation_date, description, user_id, post_picture_id } |
| **NORMAL FORM**    | BCNF |

Table 20: post schema validation

| **TABLE R06**   | comment |
| --------------  | ------------------ |
| **Keys**        | { id } |
| **Functional Dependencies:** |     |
| FD0106 | { id } -> { content, date, post_id, user_id, previous_comment_id } |
| **NORMAL FORM**    | BCNF |

Table 21: comment schema validation

| **TABLE R07**   | post like |
| --------------  | ------------------ |
| **Keys**        | { post_id, user_id } |
| **Functional Dependencies:** | *None* |
| **NORMAL FORM**    | BCNF |

Table 22: post like schema validation

| **TABLE R08**   | comment like |
| --------------  | ------------------ |
| **Keys**        | { comment_id, user_id } |
| **Functional Dependencies:** | *None* |
| **NORMAL FORM**    | BCNF |

Table 23: comment like schema validation

| **TABLE R09**   | post tag |
| --------------  | ------------------ |
| **Keys**        | { post_id, user_id } |
| **Functional Dependencies:** | *None* |
| **NORMAL FORM**    | BCNF |

Table 24: post tag schema validation

| **TABLE R10**   | comment tag |
| --------------  | ------------------ |
| **Keys**        | { comment_id, user_id } |
| **Functional Dependencies:** | *None* |
| **NORMAL FORM**    | BCNF |

Table 25: comment tag schema validation

| **TABLE R11**   | message               |
| --------------  | ---                |
| **Keys**        | { id } |
| **Functional Dependencies:** |       |
| FD0107          | {id} → {content,date,sender_user,group_id} |
| **NORMAL FORM** | BCNF               |

Table 26: message schema validation

| **TABLE R12**   | ban               |
| --------------  | ---                |
| **Keys**        | { id } |
| **Functional Dependencies:** |       |
| FD0108          | {id} → {reason,date,active,user_id} |
| **NORMAL FORM** | BCNF               |

Table 27: ban schema validation

| **TABLE R13**   | appeal               |
| --------------  | ---                |
| **Keys**        | { id } |
| **Functional Dependencies:** |       |
| FD0109          | {id} → {reason,date,status,ban_id} |
| **NORMAL FORM** | BCNF               |

Table 28: appeal schema validation

| **TABLE R14**   | notification    |
| --------------  | ---                |
| **Keys**        | { id } |
| **Functional Dependencies:** |       |
| FD0110          | {id} → {description,date,user_id} |
| **NORMAL FORM** | BCNF               |

Table 29: notification schema validation

| **TABLE R15**   | user_notification    |
| --------------  | ---                |
| **Keys**        | { id } |
| **Functional Dependencies:** |       |
| FD0111          | {id} → {trigger_user,response_type,user_notification_type} |
| **NORMAL FORM** | BCNF               |

Table 30: user_notification schema validation

| **TABLE R16**   | post_notification    |
| --------------  | ---                |
| **Keys**        | { id } |
| **Functional Dependencies:** |       |
| FD0112          | {id} → {trigger_post,post_notification_type} |
| **NORMAL FORM** | BCNF               |

Table 31: comment_notification schema validation

| **TABLE R17**   | comment_notification|
| --------------  | ---                |
| **Keys**        | { id } |
| **Functional Dependencies:** |       |
| FD0113          | {id} → {trigger_comment,comment_notification_type} |
| **NORMAL FORM** | BCNF               |

Table 32: comment_notification schema validation

| **TABLE R18**   | group_owner_notification|
| --------------  | ---                |
| **Keys**        | { id } |
| **Functional Dependencies:** |       |
| FD0114          | {id} → {trigger_group,group_owner_notification_type} |
| **NORMAL FORM** | BCNF               |

Table 33: group_owner_notification schema validation

| **TABLE R19**   | group_member_notification|
| --------------  | ---                |
| **Keys**        | { id } |
| **Functional Dependencies:** |       |
| FD0115          | {id} → {trigger_group,response_type,group_member_notification_type} |
| **NORMAL FORM** | BCNF               |

Table 34: group_member_notification schema validation

| **TABLE R20**   | follows|
| --------------  | ---                |
| **Keys**        | { id } |
| **Functional Dependencies:** |       |
| FD0116          | {id} → {user2_id} |
| **NORMAL FORM** | BCNF               |

Table 35: follows schema validation


Changes necessary to convert the schema to BNCF:
- All tables are in **First Normal Form (1NF)** because they contain atomic values, with no repeating groups or arrays. 
- They also satisfy **Second Normal Form (2NF)**, as each non-prime attribute is fully functionally dependent on the entire primary key, and no partial dependencies exist, including in composite key tables such as group_participant and post_like. 
- Furthermore, all tables are in **Third Normal Form (3NF)**, as there are no transitive dependencies, meaning no non-prime attributes are indirectly dependent on the primary key via other non-prime attributes. 
- Finally, each table is in **Boyce-Codd Normal Form (BCNF)**, as every functional dependency has a superkey as its determinant, and no functional dependencies violate BCNF principles. 

As a result, all tables respect the highest level of normalization, and the entire relational schema is in **BCNF**, and therefore, the schema does not need to be further normalized.

---


## A6: Indexes, triggers, transactions and database population

> This artifact contains the physical schema of the database, its database workload, the resulting performance indices and its full-text search indices, its triggers and transactions. The population script for the database can be found in Appendix A.2.

### 1. Database Workload
 
> In order to develop a database with good design, it is essential to comprehend the growth of a table and how many times it will be accessed. The table below shows said predictions:

| **Relation reference** | **Relation Name** | **Order of magnitude**        | **Estimated growth** |
| ------------------ | ------------- | ------------------------- | -------- |
| RS01                | user        | 1M|10K|hundreds|etc | order per time |
| RS02                | picture        | 5M|15K|hundreds|etc | dozens per month |
| RS03                | group_participant        | units|dozens|hundreds|etc | hundreds per day |
| RS04                | group        | 100K|500|hundreds|etc | no growth |
| RS05                | post        | 20M|70K|hundreds|etc | no growth |
| RS06                | comment        | 100M|500K|hundreds|etc | no growth |
| RS07                | post_like        | 500M|2M|hundreds|etc | no growth |
| RS08                | comment_like        | 200M|1M|hundreds|etc | no growth |
| RS09                | post_tag        | 50M|200K|hundreds|etc | no growth |
| RS10                | comment_tag        | 10M|50K|hundreds|etc | no growth |
| RS11                | message        | 1B|5M|hundreds|etc | no growth |
| RS12                | ban        | 500K|1K|hundreds|etc | no growth |
| RS13                | appeal        | 50K|200|hundreds|etc | no growth |
| RS14                | notification        | 600M|10M|hundreds|etc | no growth |
| RS15                | user_notification        | 150M|2M|hundreds|etc | no growth |
| RS16                | post_notification        | 300M|4M|hundreds|etc | no growth |
| RS17                | comment_notification | 100M|1M|hundreds|etc | no growth |
| RS18                | group_owner_notification        | 25M|200K|hundreds|etc | no growth |
| RS19                | group_member_notification        | 25M|200K|hundreds|etc | no growth |
| RS20                | follows        | 200M|3M|hundreds|etc | no growth |

Table 36: PawPals workload


### 2. Proposed Indices

> We use performance and full-text search indices to enhance data base performance by finding and retrieving specific rows faster. They can also benefit UPDATE and DELETE commands with search conditions.
> After an index is created, the system has to keep it synchronized with the table, which adds overhead to data manipulation operations. Therefore, indexes are used sensibly.

#### 2.1. Performance Indices
 
> We propose three indexes to enhance the performance of the three most used queries for PetPawls' website.

| **Index**           | IDX01 |
| ---                 | ---    |
| **Relation**        | R05: post    |
| **Attribute**       | creation_date, user_id |
| **Type**            | B-tree |
| **Cardinality**     | Medium |
| **Clustering**      | Yes |
| **Justification**   | The table post is frequently accessed according to the latest posts and the posts' author as the posts represent the main content of the website. Update frequency is low and cardinality is medium so it's a good candidate for clustering. Filtering is done by a range query and an exact match, thus a b-tree type is best suited. B-tree also supports clustering. |
| **SQL code** |
```sql
CREATE INDEX index_post ON post USING btree (creation_date,user_id);
CLUSTER post USING index_post;
```

Table 37: Description of Index IDX01


| **Index**           | IDX02 |
| ---                 | --- |
| **Relation**        | R06: comment    |
| **Attribute**       | post_id, date |
| **Type**            | B-tree |
| **Cardinality**     | Medium |
| **Clustering**      | Yes |
| **Justification**   | The table post is frequently accessed as comments are displayed with every post in order. Update frequency is low and cardinality is medium so it's a good candidate for clustering. Filtering is done by a range query and an exact match, thus a b-tree type is best suited. B-tree also supports clustering. |
| **SQL code** |
```sql
CREATE INDEX index_comment ON comment USING btree (post_id,date);
CLUSTER comment USING index_comment;
```

Table 38: Description of Index IDX02


| **Index**           | IDX03 |
| ---                 | --- |
| **Relation**        | R14: notification    |
| **Attribute**       | user_id, date   |
| **Type**            | B-tree |
| **Cardinality**     | Medium|
| **Clustering**      | Yes |
| **Justification**   | The table notification is very large. Update frequency is low and cardinality is medium so it's a good candidate for clustering. Filtering is done by exact match, thus an hash type index would be best suited. However, since we also want to apply clustering, and clustering is not possible on hash type indexes, we opted for a b-tree index. |
| **SQL code** |
```sql
CREATE INDEX index_notification ON notification USING btree (user_id,date);
CLUSTER notification USING index_notification;
```

Table 39: Description of Index IDX03


#### 2.2. Full-text Search Indices 

> The system provides full-text search feature for searching posts, comments, groups and users. We define all fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.

| **Index**           | IDX04 |
| ---                 | --- |
| **Relation**        | R01: user |
| **Attribute**       | username, firstname, surname, type |
| **Type**            | GIN |
| **Clustering**      | No |
| **Justification**   | To provide full-text search features to look for users based on their username, real name or type. The index type is GIN because the indexed fields are not expected to change often. |
| **SQL code** | 
```sql
-- Add column to user to store computed ts_vectors.
ALTER TABLE users
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to automatically update ts_vectors.
CREATE FUNCTION user_search_update() RETURNS TRIGGER AS $$
BEGIN
    -- Set weights and create the tsvector for new records
    IF TG_OP = 'INSERT' THEN
        NEW.tsvectors := (
            setweight(to_tsvector('english', COALESCE(NEW.username, '')), 'A') ||
            setweight(to_tsvector('english', COALESCE(NEW.firstname, '')), 'B') ||
            setweight(to_tsvector('english', COALESCE(NEW.surname, '')), 'B') ||
            setweight(to_tsvector('english', COALESCE(NEW.type, '')), 'C')
        );
    END IF;

    -- Update the tsvector for existing records if relevant fields change
    IF TG_OP = 'UPDATE' THEN
        IF (NEW.username <> OLD.username OR NEW.firstname <> OLD.firstname OR
            NEW.surname <> OLD.surname OR NEW.type <> OLD.type) THEN
            NEW.tsvectors := (
                setweight(to_tsvector('english', COALESCE(NEW.username, '')), 'A') ||
                setweight(to_tsvector('english', COALESCE(NEW.firstname, '')), 'B') ||
                setweight(to_tsvector('english', COALESCE(NEW.surname, '')), 'B') ||
                setweight(to_tsvector('english', COALESCE(NEW.type, '')), 'C')
            );
        END IF;
    END IF;

    RETURN NEW;
END $$ LANGUAGE plpgsql;

-- Create a trigger before insert or update on user
CREATE TRIGGER user_search_update
BEFORE INSERT OR UPDATE ON users
FOR EACH ROW
EXECUTE PROCEDURE user_search_update();

-- Create a GIN index for ts_vectors.
CREATE INDEX search_user ON users USING GIN (tsvectors);

```

Table 40: Description of Index IDX04

| **Index**           | IDX05 |
| ---                 | --- |
| **Relation**        | R04: groups |
| **Attribute**       | name, description |
| **Type**            | GIN 
| **Clustering**      | No |
| **Justification**   | To provide full-text search features to look for groups based on their name or description. The index type is GIN because the indexed fields are not expected to change often. |
| **SQL code** | 

```sql
-- Add column to groups to store computed ts_vectors.
ALTER TABLE groups
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to automatically update ts_vectors.
CREATE FUNCTION groups_search_update() RETURNS TRIGGER AS $$
BEGIN
 IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
         setweight(to_tsvector('english', NEW.name), 'A') ||
         setweight(to_tsvector('english', NEW.description), 'B')
        );
 END IF;
 IF TG_OP = 'UPDATE' THEN
         IF (NEW.name <> OLD.name OR NEW.description <> OLD.description) THEN
           NEW.tsvectors = (
             setweight(to_tsvector('english', NEW.name), 'A') ||
             setweight(to_tsvector('english', NEW.description), 'B')
           );
         END IF;
 END IF;
 RETURN NEW;
END $$
LANGUAGE plpgsql;

-- Create a trigger before insert or update on groups.
CREATE TRIGGER groups_search_update
 BEFORE INSERT OR UPDATE ON groups
 FOR EACH ROW
 EXECUTE PROCEDURE groups_search_update();


-- Finally, create a GIN index for ts_vectors.
CREATE INDEX search_idx ON groups USING GIN (tsvectors);
```

Table 41: Description of Index IDX05

| **Index**           | IDX06 |
| ---                 | --- |
| **Relation**        | R05: post |
| **Attribute**       | description |
| **Type**            | GIN 
| **Clustering**      | No |
| **Justification**   | To provide full-text search features to look for post based on their description. In a later version that includes tags, this attribute may be added. The index type is GIN because the indexed fields are not expected to change often. |
| **SQL code** | 

```sql
-- Add column to post to store computed ts_vectors.
ALTER TABLE post
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to automatically update ts_vectors.
CREATE FUNCTION post_search_update() RETURNS TRIGGER AS $$
BEGIN
 IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = to_tsvector('english', NEW.description);
 END IF;
 IF TG_OP = 'UPDATE' THEN
         IF (NEW.description <> OLD.description) THEN
         NEW.tsvectors = to_tsvector('english', NEW.description);
         END IF;
 END IF;
 RETURN NEW;
END $$
LANGUAGE plpgsql;

-- Create a trigger before insert or update on post.
CREATE TRIGGER post_search_update
 BEFORE INSERT OR UPDATE ON post
 FOR EACH ROW
 EXECUTE PROCEDURE post_search_update();


-- Finally, create a GIN index for ts_vectors.
CREATE INDEX search_idx ON post USING GIN (tsvectors);
```

Table 42: Description of Index IDX06

| **Index**           | IDX07 |
| ---                 | --- |
| **Relation**        | R06: comment |
| **Attribute**       | content |
| **Type**            | GIN 
| **Clustering**      | No |
| **Justification**   | To provide full-text search features to look for comments based on their content. The index type is GIN because the indexed fields are not expected to change often. |
| **SQL code** | 

```sql
-- Add column to comment to store computed ts_vectors.
ALTER TABLE comment
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to automatically update ts_vectors.
CREATE FUNCTION comment_search_update() RETURNS TRIGGER AS $$
BEGIN
 IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = to_tsvector('english', NEW.content);
 END IF;
 IF TG_OP = 'UPDATE' THEN
         IF (NEW.content <> OLD.content) THEN
         NEW.tsvectors = to_tsvector('english', NEW.content);
         END IF;
 END IF;
 RETURN NEW;
END $$
LANGUAGE plpgsql;

-- Create a trigger before insert or update on comment.
CREATE TRIGGER comment_search_update
 BEFORE INSERT OR UPDATE ON comment
 FOR EACH ROW
 EXECUTE PROCEDURE comment_search_update();


-- Finally, create a GIN index for ts_vectors.
CREATE INDEX search_idx ON comment USING GIN (tsvectors);
```

Table 43: Description of Index IDX07

### 3. Triggers
 
> Triggers ensure data consistency through automated procedures executed by specific events. In this section, we identify the necessary triggers to enforce our business rules effectively. The SQL code including comments can be found in Appendix A.3.
> 
| **Trigger**| TRIGGER01|
|---|---|
| **Description**| A user cannot follow themselves|
| **SQL Code**| |
```sql
CREATE FUNCTION prevent_self_follow()
RETURNS TRIGGER AS 
$BODY$
BEGIN
    IF NEW.user1_id = NEW.user2_id THEN
        RAISE EXCEPTION 'A user cannot follow themselves';
    END IF;
    RETURN NEW;
END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER check_self_follow
    BEFORE INSERT ON follows
    FOR EACH ROW
    EXECUTE FUNCTION prevent_self_follow();
```
Table 44: Check self follow  trigger

| **Trigger**| TRIGGER02|
|---|---|
| **Description**|Anonymize user data after delete the account |
| **SQL Code**| |
```sql
CREATE OR REPLACE FUNCTION anonymize_user_data()
RETURNS TRIGGER AS 
$BODY$
BEGIN
    UPDATE users
    SET 
        username = CONCAT('deleted_user_', OLD.id),
        firstname = 'Anonymous',
        surname = 'User',
        bio_description = NULL,
        email = NULL,
        is_public = FALSE,
        profile_picture = NULL
    WHERE id = OLD.id;
    DELETE FROM group_participant
    WHERE user_id = OLD.id;

    RETURN NULL; 
END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER anonymize_user_on_delete
AFTER DELETE ON users
FOR EACH ROW
EXECUTE FUNCTION anonymize_user_data();
```

Table 45: Anonymizar user data trigger

| **Trigger**| TRIGGER03|
|---|---|
| **Description**| Prevent a user like a post multiple times |
| **SQL Code**| |

```sql
CREATE FUNCTION prevent_more_post_likes() 
RETURNS TRIGGER AS 
$BODY$
BEGIN
    
    IF EXISTS (
        SELECT 1 
        FROM post_like 
        WHERE post_id = NEW.post_id AND user_id = NEW.user_id
    ) THEN
        RAISE EXCEPTION 'A user can only like a post once';
    END IF;
    RETURN NEW;
END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER check_more_post_likes
    BEFORE INSERT ON post_like
    FOR EACH ROW
    EXECUTE FUNCTION prevent_more_post_likes();
```
Table 46:  Prevent duplicate likes trigger

| **Trigger**       | TRIGGER04                          |
|-------------------|------------------------------------|
| **Description**   | Add a notification to the post owner whenever their post receives a like. |
| **SQL Code**|  |

```sql
CREATE FUNCTION notify_post_like() 
RETURNS TRIGGER AS 
$BODY$
BEGIN

    INSERT INTO notification (description, date, user_id)
    VALUES ('Your post received a like!', CURRENT_DATE, (SELECT user_id FROM post WHERE id = NEW.post_id));


    INSERT INTO post_notification (notification_id, trigger_post_id, post_notification_type)
    VALUES (currval('notification_id_seq'), NEW.post_id, 'post_likes'); 
    
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER post_like_notification
    AFTER INSERT ON post_like
    FOR EACH ROW
    EXECUTE FUNCTION notify_post_like();
```
Table 47:  Post notification trigger



| **Trigger**       | TRIGGER05                          |
|-------------------|------------------------------------|
| **Description**   | Add a notification to the post owner when a new comment is added to their post. |
| **SQL Code**      |                                   |

```sql
CREATE FUNCTION notify_post_comment() 
RETURNS TRIGGER AS 
$BODY$
BEGIN

    INSERT INTO notification (description, date, user_id)
    VALUES ('Your post received a new comment!', CURRENT_DATE, (SELECT user_id FROM post WHERE id = NEW.post_id));


    INSERT INTO post_notification (notification_id, trigger_post_id, post_notification_type)
    VALUES (currval('notification_id_seq'), NEW.post_id, 'post_comments');
    
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER post_comment_notification
    AFTER INSERT ON comment
    FOR EACH ROW
    EXECUTE FUNCTION notify_post_comment();
```
Table 48:  New comment notification trigger


| **Trigger**       | TRIGGER06                          |
|-------------------|------------------------------------|
| **Description**   | Add a notification to the comment owner when their comment receives a like. |
| **SQL Code**      | |

```sql
CREATE FUNCTION notify_comment_like() 
RETURNS TRIGGER AS 
$BODY$
BEGIN

    INSERT INTO notification (description, date, user_id)
    VALUES ('Your comment received a like!', CURRENT_DATE, (SELECT user_id FROM comment WHERE id = NEW.comment_id));


    INSERT INTO comment_notification (notification_id, trigger_comment_id, comment_notification_type)
    VALUES (currval('notification_id_seq'), NEW.comment_id, 'comment_likes');
    
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER comment_like_notification
    AFTER INSERT ON comment_like
    FOR EACH ROW
    EXECUTE FUNCTION notify_comment_like();
```
Table 49:  Comment liked notification trigger


| **Trigger**       | TRIGGER07                          |
|-------------------|------------------------------------|
| **Description**   | Add a notification to a tagged user when they are tagged in a post. |
| **SQL Code**|  |

```sql
CREATE FUNCTION notify_post_tag() 
RETURNS TRIGGER AS 
$BODY$
BEGIN

    INSERT INTO notification (description, date, user_id)
    VALUES ('You were tagged in a post!', CURRENT_DATE, NEW.user_id);


    INSERT INTO post_notification (notification_id, trigger_post_id, post_notification_type)
    VALUES (currval('notification_id_seq'), NEW.post_id, 'post_tags');
    
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER post_tag_notification
    AFTER INSERT ON post_tag
    FOR EACH ROW
    EXECUTE FUNCTION notify_post_tag();
```
Table 50:  Tagged user notification trigger

| **Trigger**       | TRIGGER08                          |
|-------------------|------------------------------------|
| **Description**   | Add a notification to the followed user when they receive a follow request. |
| **SQL Code**      |  |

```sql
CREATE FUNCTION notify_follow_request() 
RETURNS TRIGGER AS 
$BODY$
BEGIN
    followed
    INSERT INTO notification (description, date, user_id)
    VALUES ('You have a new follow request!', CURRENT_DATE, NEW.user2_id);

    INSERT INTO user_notification (notification_id, trigger_user_id, user_notification_type)
    VALUES (currval('notification_id_seq'), NEW.user1_id, 'follow_request');
    
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER follow_request_notification
    AFTER INSERT ON follows
    FOR EACH ROW
    EXECUTE FUNCTION notify_follow_request();
```
Table 51:  Follow request notification trigger

| **Trigger**       | TRIGGER09                          |
|-------------------|------------------------------------|
| **Description**   | Add a notification to the group owner when a user requests to join a private group. |
| **SQL Code**   |  |

```sql
CREATE FUNCTION notify_group_join_request()
RETURNS TRIGGER AS
$BODY$
BEGIN

    IF NOT (SELECT is_public FROM groups WHERE id = NEW.group_id) THEN

        INSERT INTO notification (description, date, user_id)
        VALUES ('A user has requested to join your group.', CURRENT_DATE, (SELECT owner_id FROM groups WHERE id = NEW.group_id));


        INSERT INTO group_owner_notification (notification_id, trigger_group_id, group_owner_notification_type)
        VALUES (currval('notification_id_seq'), NEW.group_id, 'join_request');
    END IF;

    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER group_join_request_notification
    AFTER INSERT ON group_participant
    FOR EACH ROW
    EXECUTE FUNCTION notify_group_join_request();
```
Table 52:  Request group join notification trigger



| **Trigger**       | TRIGGER10                          |
|-------------------|------------------------------------|
| **Description**   | Add a notification to group members when a new message is posted in the group. |
| **SQL Code**      | |

```sql
CREATE FUNCTION notify_group_message() 
RETURNS TRIGGER AS 
$BODY$
BEGIN

    INSERT INTO notification (description, date, user_id)
    SELECT 'New message in your group.', CURRENT_DATE, user_id
    FROM group_participant
    WHERE group_id = NEW.group_id AND user_id != NEW.sender_id;


    INSERT INTO group_member_notification (notification_id, trigger_group_id, group_member_notification_type)
    SELECT currval('notification_id_seq'), NEW.group_id, 'new_message'
    FROM group_participant
    WHERE group_id = NEW.group_id AND user_id != NEW.sender_id;
    
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER group_message_notification
    AFTER INSERT ON message
    FOR EACH ROW
    EXECUTE FUNCTION notify_group_message();
```
Table 53:  New message notification trigger


| **Trigger**       | TRIGGER11                          |
|-------------------|------------------------------------|
| **Description**   | Add a notification to the comment owner when their comment receives a reply. |
| **SQL Code**      | |

```sql
CREATE FUNCTION notify_comment_reply() 
RETURNS TRIGGER AS 
$BODY$
BEGIN

    INSERT INTO notification (description, date, user_id)
    VALUES ('Your comment received a reply!', CURRENT_DATE, (SELECT user_id FROM comment WHERE id = NEW.previous_comment_id));


    INSERT INTO comment_notification (notification_id, trigger_comment_id, comment_notification_type)
    VALUES (currval('notification_id_seq'), NEW.id, 'comment_answer');
    
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER comment_reply_notification
    AFTER INSERT ON comment
    FOR EACH ROW
    WHEN (NEW.previous_comment_id IS NOT NULL)
    EXECUTE FUNCTION notify_comment_reply();
```
Table 54: Comment reply  notification trigger


| **Trigger**       | TRIGGER12                          |
|-------------------|------------------------------------|
| **Description**   | Add a notification to a user when their follow request is accepted. |
| **SQL Code**      |  |
```sql
CREATE FUNCTION notify_follow_accepted() 
RETURNS TRIGGER AS 
$BODY$
BEGIN
    INSERT INTO notification (description, date, user_id)
    VALUES ('Your follow request has been accepted!', CURRENT_DATE, NEW.user1_id);


    INSERT INTO user_notification (notification_id, trigger_user_id, user_notification_type)
    VALUES (currval('notification_id_seq'), NEW.user2_id, 'follow_response');
    
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER follow_accepted_notification
    AFTER UPDATE ON follows
    FOR EACH ROW
    WHEN (OLD.user2_id IS DISTINCT FROM NEW.user2_id)
    EXECUTE FUNCTION notify_follow_accepted();
```
Table 55:  Follow request accepted notification trigger

### 4. Transactions
 
> Transactions ensure data consistency and integrity by grouping multiple related operations into single, atomic units, which either fully complete or are entirely rolled back if any step fails. This approach is crucial for maintaining reliable interactions in multi-user environments and handling complex actions like deleting accounts, creating posts, or reacting to content.   

| Transaction   | TRAN01 |
|---------------|--------|
| **Description**   | Create a new group and add the creator as a participant |
| **Justification** | Ensures that when a group is created, the creator is automatically added as a participant, maintaining consistency. `READ COMMITTED` is chosen to ensure the creation of the group and immediate visibility of the group record without dirty reads. This level allows other transactions to access the group information once committed, without requiring high isolation since group creation typically doesn’t conflict with other operations. |
| **Isolation level** | READ COMMITTED |
| **SQL code** |
```sql 
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

INSERT INTO groups (name, description, is_public, img_id, owner_id)
VALUES ($name, $description, $is_public, $img_id, $owner_id)

INSERT INTO group_participant (user_id, group_id)
VALUES ($owner_id, CURRVAL('groups_id_seq'));

END TRANSACTION;
```

Table 56: Description of Transaction TRAN01

| Transaction   | TRAN02 |
|---------------|--------|
| **Description**   | Create a new post with initial tags |
| **Justification** | Ensures that a new post is created with associated metadata and optional tags, with these tagged users being notified. `READ COMMITTED` is chosen here to allow other users to read committed posts without delays while this transaction inserts related tags and notifications. This level prevents "dirty reads" and is sufficient for creating a post without interference from other operations that might modify post data. |
| **Isolation level** | READ COMMITTED |
| **SQL code** |
```sql 
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

INSERT INTO post (creation_date, description, user_id, post_picture_id)
VALUES (CURRENT_DATE, $description, $user_id, $picture_id);

IF :tag_user_id IS NOT NULL THEN
    INSERT INTO post_tag (post_id, user_id)
    VALUES (CURRVAL('post_id_seq'), $tag_user_id);
    
    INSERT INTO notification(id, description, date, user_id)
    VALUES (NEXTVAL('notification_id_seq'), 'Post tag', CURRENT_DATE, $tag_user_id)
    
    INSERT INTO post_notification (notification_id, trigger_post_id, post_notification_type)
    VALUES (CURRVAL('notification_id_seq'), CURRVAL('post_id_seq'), 'post_tags');
END IF;


END TRANSACTION;
```

Table 57: Description of Transaction TRAN02

| Transaction   | TRAN03 |
|---------------|--------|
| **Description**   | Comment on a post |
| **Justification** | Allows users to comment on posts while notifying the post owner. `READ COMMITTED` is chosen because it’s sufficient to ensure that once the comment is inserted, it’s immediately available for others to read without any risk of dirty reads. No other transactions are expected to modify the comment during this operation. |
| **Isolation level** | READ COMMITTED |
| **SQL code** |
```sql 
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

INSERT INTO comment (content, date, post_id, user_id)
VALUES ($content, CURRENT_DATE, $post_id, $user_id);

INSERT INTO notification(id, description, date, user_id)
VALUES (NEXTVAL('notification_id_seq'), 'New Comment on Post', CURRENT_DATE, (SELECT user_id FROM post WHERE id = $post_id));

INSERT INTO post_notification (notification_id, trigger_post_id, post_notification_type)
VALUES (CURRVAL('notification_id_seq'), $post_id, 'post_comments');

END TRANSACTION;
```

Table 58: Description of Transaction TRAN03

| Transaction   | TRAN04 |
|---------------|--------|
| **Description**   | Delete Account |
| **Justification** | Ensures that a user's data is removed consistently across the database to prevent partial deletions. `SERIALIZABLE` to prevent any concurrent modifications or interactions with the user's data during the deletion process. This level guarantees a consistent removal of all the records and avoids leaving lost data. |
| **Isolation level** | SERIALIZABLE |
| **SQL code** |
```sql 
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

DELETE FROM group_participant WHERE user_id = $user_id;
DELETE FROM follows WHERE user1_id = $user_id OR user2_id = $user_id;
DELETE FROM user_notification WHERE trigger_user_id = $user_id;
DELETE FROM post_notification WHERE notification_id IN 
      (SELECT id FROM notification WHERE user_id = $user_id);
DELETE FROM comment_notification WHERE notification_id IN 
      (SELECT id FROM notification WHERE user_id = $user_id);
DELETE FROM group_owner_notification WHERE notification_id IN 
      (SELECT id FROM notification WHERE user_id = $user_id);
DELETE FROM group_member_notification WHERE notification_id IN 
      (SELECT id FROM notification WHERE user_id = $user_id);
DELETE FROM post_like WHERE user_id = $user_id;
DELETE FROM comment_like WHERE user_id = $user_id;
DELETE FROM post_tag WHERE user_id = $user_id;
DELETE FROM comment_tag WHERE user_id = $user_id;
DELETE FROM message WHERE sender_id = $user_id;
DELETE FROM appeal WHERE ban_id IN (SELECT id FROM ban WHERE user_id = $user_id);
DELETE FROM ban WHERE user_id = $user_id;
DELETE FROM notification WHERE user_id = $user_id;
DELETE FROM comment WHERE user_id = $user_id;
DELETE FROM post WHERE user_id = $user_id;
DELETE FROM users WHERE id = $user_id;

END TRANSACTION;
```

Table 59: Description of Transaction TRAN04

| Transaction   | TRAN05 |
|---------------|--------|
| **Description**   | Leave a group |
| **Justification** | Ensures that a user leaves a group cleanly, removing them as a participant and notifying the owner if necessary. `READ COMMITTED` prevents dirty reads while allowing the deletion of the user’s membership without unnecessarily high isolation. There’s no need to block other operations on the group. |
| **Isolation level** | READ COMMITTED |
| **SQL code** |
```sql 
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

DELETE FROM group_participant WHERE user_id = $user_id AND group_id = $group_id;

INSERT INTO notification(id, description, date, user_id)
VALUES (NEXTVAL('notification_id_seq'), 'Member left the group', CURRENT_DATE, (SELECT owner_id FROM groups WHERE id = $group_id));

INSERT INTO group_owner_notification (notification_id, trigger_group_id, group_owner_notification_type)
VALUES (CURRVAL('notification_id_seq'), $group_id, 'member_leave');

END TRANSACTION;
```

Table 60: Description of Transaction TRAN05

| Transaction   | TRAN06 |
|---------------|--------|
| **Description**   | Allows a user to like a post, preventing duplicate likes, and notifies the post owner about the new like. |
| **Justification** | Ensures that each user can only like a post once, and sends a notification to the post owner when their post is liked. `REPEATABLE READ` is used to ensure that the existence check for a like remains consistent throughout the transaction. This level avoids duplicate likes by preventing concurrent transactions from inserting likes for the same post and user simultaneously. |
| **Isolation level** | REPEATABLE READ |
| **SQL code** |
```sql 
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

IF (SELECT COUNT(*) FROM post_like WHERE post_id = :post_id AND user_id = :user_id) = 0 THEN
    INSERT INTO post_like (post_id, user_id)
    VALUES ($post_id, $user_id);

    INSERT INTO notification(id, description, date, user_id)
    VALUES (NEXTVAL('notification_id_seq'), 'New Like on Post', CURRENT_DATE, (SELECT user_id FROM post WHERE id = $post_id));
    
    INSERT INTO post_notification (notification_id, trigger_post_id, post_notification_type)
    VALUES (CURRVAL('notification_id_seq'), $post_id, 'post_likes');
ELSE
    RAISE EXCEPTION 'You have already liked this post';
END IF;

END TRANSACTION;
```

Table 61: Description of Transaction TRAN06

| Transaction   | TRAN07 |
|---------------|--------|
| **Description**   | Edit Profile |
| **Justification** | Ensures that multiple profile fields are updated together to prevent partial changes. `READ COMMITTED` to prevent dirty reads, as only the user's own data is affected, with minimal risk of interference from other transactions. |
| **Isolation level** | READ COMMITTED |
| **SQL code** |
```sql 
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

UPDATE users
SET username = $new_username,
    firstname = $new_firstname,
    surname = $new_surname,
    email = $new_email,
    bio_description = $new_bio_description
WHERE id = $user_id;

UPDATE users
SET is_public = $new_is_public
WHERE id = $user_id;

IF $new_profile_picture IS NOT NULL THEN
    UPDATE users
    SET profile_picture = $new_profile_picture
    WHERE id = $user_id;
END IF;

END TRANSACTION;
```

Table 62: Description of Transaction TRAN07

| Transaction   | TRAN08 |
|---------------|--------|
| **Description**   | React to a comment |
| **Justification** | Ensures that the reaction is added only if it doesn't already exist, and notifies the comment owner in case of new reactions. `REPEATABLE READ` to avoid duplicate reactions by ensuring the existance check remains consistent throughout the transaction. |
| **Isolation level** | REPEATABLE READ |
| **SQL code** |
```sql 
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

IF (SELECT COUNT(*) FROM comment_like WHERE comment_id = $comment_id AND user_id = $user_id) = 0 THEN
    INSERT INTO comment_like (comment_id, user_id) 
    VALUES ($comment_id, $user_id);

    INSERT INTO notification(id, description, date, user_id)
    VALUES (NEXTVAL('notification_id_seq'), 'New Like on Comment', CURRENT_DATE, (SELECT user_id FROM comment WHERE id = $comment_id));
    
    INSERT INTO comment_notification (notification_id, trigger_comment_id, comment_notification_type, user_id)
    VALUES (CURRVAL('notification_id_seq'), $comment_id, 'comment_likes');
ELSE
    RAISE EXCEPTION 'You have already liked this comment';
END IF;

END TRANSACTION;
```

Table 62: Description of Transaction TRAN08

| Transaction   | TRAN09 |
|---------------|--------|
| **Description**   | Remove Member from Group |
| **Justification** | Ensures that the member is removed cleanly from the group, updating all necessary records to prevent inconsistencies and notifying the removed member. `SERIALIZABLE` to prevent role conditions where the group member could rejoin or have conflicting statuses |
| **Isolation level** | SERIALIZABLE |
| **SQL code** |
```sql 
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

INSERT INTO notification(id, description, date, user_id)
VALUES (NEXTVAL('notification_id_seq'), 'Removed from group', CURRENT_DATE, (SELECT user_id FROM group_participant WHERE group_id = $group_id));

INSERT INTO group_member_notification (notification_id, trigger_group_id, group_member_notification_type)
VALUES (CURRVAL('notification_id_seq'), $group_id, 'member_removed');

DELETE FROM group_participant WHERE user_id = $member_id AND group_id = $group_id;

END TRANSACTION;
```

Table 63: Description of Transaction TRAN09

| Transaction   | TRAN10 |
|---------------|--------|
| **Description**   | Add Member to Group |
| **Justification** | Ensures the new member is added as a group participant and notified of their group membership consistently. Prevents issues if the member is already in the group. `SERIALIZABLE` to prevent conflicting updates, ensuring that the new member addition is accurately recorded and that there is no duplication. |
| **Isolation level** | SERIALIZABLE |
| **SQL code** |
```sql 
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

INSERT INTO group_participant (user_id, group_id)
VALUES ($user_id, $group_id);

INSERT INTO notification(id, description, date, user_id)
VALUES (NEXTVAL('notification_id_seq'), 'Joined group', CURRENT_DATE, (SELECT user_id FROM group_participant WHERE group_id = $group_id));

INSERT INTO group_member_notification (notification_id, trigger_group_id, response_type, group_member_notification_type)
VALUES (CURRVAL('notification_id_seq'), $group_id, 'accepted', 'join_response');

END TRANSACTION;
```

Table 64: Description of Transaction TRAN10

---

## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component. The complete code of each script is included in the [git repository](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24121/-/tree/main/project/sql?ref_type=heads).

### A.1 Database schema

> This creation script includes the code necessary to build (and rebuild) the database. 

```sql

-----------------------------------------
--
-- Use this code to drop and create a schema.
-- In this case, the DROP TABLE statements can be removed.
--
-- DROP SCHEMA lbaw24121 CASCADE;
-- CREATE SCHEMA lba24121;
-- SET search_path TO lbaw24121
-----------------------------------------
CREATE SCHEMA if NOT EXISTS lbaw24121;
SET search_path TO lbaw24121;

SET DateStyle TO European;

-----------------------------------------
-- Drop old schema
-----------------------------------------

DROP TABLE IF EXISTS group_participant;
DROP TABLE IF EXISTS group_member_notification;
DROP TABLE IF EXISTS group_owner_notification;
DROP TABLE IF EXISTS post_notification;
DROP TABLE IF EXISTS comment_notification;
DROP TABLE IF EXISTS user_notification;
DROP TABLE IF EXISTS notification;
DROP TABLE IF EXISTS follows;
DROP TABLE IF EXISTS message;
DROP TABLE IF EXISTS appeal;
DROP TABLE IF EXISTS ban;
DROP TABLE IF EXISTS comment_tag;
DROP TABLE IF EXISTS post_tag;
DROP TABLE IF EXISTS comment_like;
DROP TABLE IF EXISTS post_like;
DROP TABLE IF EXISTS comment;
DROP TABLE IF EXISTS post;
DROP TABLE IF EXISTS groups;
DROP TABLE IF EXISTS users;
DROP TABLE IF EXISTS picture;

DROP TYPE IF EXISTS profile_type;
DROP TYPE IF EXISTS response_type;
DROP TYPE IF EXISTS user_notification_type;
DROP TYPE IF EXISTS post_notification_type;
DROP TYPE IF EXISTS comment_notification_type;
DROP TYPE IF EXISTS group_owner_notification_type;
DROP TYPE IF EXISTS group_member_notification_type;

-----------------------------
--------TYPES---------------
-----------------------------

CREATE TYPE profile_type AS ENUM ('pet owner', 'admin', 'veterinarian', 'adoption organization', 'rescue organization','deleted');
CREATE TYPE response_type AS ENUM ('accepted', 'rejected', 'pending');
CREATE TYPE user_notification_type AS ENUM('follow_request', 'follow_response', 'start_following');
CREATE TYPE post_notification_type AS ENUM('post_likes', 'post_comments', 'post_tags');
CREATE TYPE comment_notification_type AS ENUM('comment_answer', 'comment_likes', 'comment_tags');
CREATE TYPE group_owner_notification_type AS ENUM('join_request', 'member_leave', 'new_user_join');
CREATE TYPE group_member_notification_type AS ENUM('join_response', 'new_message', 'group_removed');

-----------------------------
--------CREATE---------------
-----------------------------

CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username TEXT UNIQUE,
    firstname TEXT,
    surname TEXT,
    password TEXT,
    email TEXT ,
    bio_description TEXT,
    is_public BOOLEAN NOT NULL DEFAULT TRUE,
    admin BOOLEAN NOT NULL DEFAULT FALSE,
    type profile_type NOT NULL,
    profile_picture TEXT NOT NULL DEFAULT 'default.png'
);

CREATE TABLE groups (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    description TEXT NOT NULL,
    is_public BOOLEAN NOT NULL DEFAULT FALSE,
    owner_id INT NOT NULL,
    FOREIGN KEY (owner_id) REFERENCES users(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE group_participant (
    user_id INT NOT NULL,
    group_id INT NOT NULL,
    PRIMARY KEY (user_id, group_id),
    FOREIGN KEY (user_id) REFERENCES users(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (group_id) REFERENCES groups(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE post (
    id SERIAL PRIMARY KEY,
    creation_date DATE NOT NULL DEFAULT CURRENT_DATE,
    description TEXT,
    user_id INT NOT NULL,
    post_picture TEXT,
    is_public BOOLEAN NOT NULL DEFAULT TRUE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE comment (
    id SERIAL PRIMARY KEY,
    content TEXT NOT NULL,
    date DATE NOT NULL DEFAULT CURRENT_DATE,
    post_id INT NOT NULL,
    user_id INT NOT NULL,
    previous_comment_id INT,
    FOREIGN KEY (post_id) REFERENCES post(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (previous_comment_id) REFERENCES comment(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE post_like (
    post_id INT NOT NULL,
    user_id INT NOT NULL,
    FOREIGN KEY (post_id) REFERENCES post(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE comment_like (
    comment_id INT NOT NULL,
    user_id INT NOT NULL,
    FOREIGN KEY (comment_id) REFERENCES comment(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE post_tag (
    post_id INT NOT NULL,
    user_id INT NOT NULL,
    PRIMARY KEY (post_id, user_id),
    FOREIGN KEY (post_id) REFERENCES post(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE comment_tag(
    comment_id INT NOT NULL,
    user_id INT NOT NULL,
    PRIMARY KEY(comment_id, user_id),
    FOREIGN KEY (comment_id) REFERENCES comment(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE message (
    id SERIAL PRIMARY KEY,
    content TEXT NOT NULL,
    date DATE NOT NULL DEFAULT CURRENT_DATE,
    sender_id INT NOT NULL,
    group_id INT NOT NULL,
    FOREIGN KEY (sender_id) REFERENCES users(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (group_id) REFERENCES groups(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE ban (
    id SERIAL PRIMARY KEY,
    reason TEXT NOT NULL,
    date DATE NOT NULL DEFAULT CURRENT_DATE,
    active BOOLEAN NOT NULL DEFAULT TRUE,
    user_id INT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE appeal (
    id SERIAL PRIMARY KEY,
    reason TEXT NOT NULL,
    date DATE NOT NULL DEFAULT CURRENT_DATE,
    status BOOLEAN NOT NULL DEFAULT FALSE,
    ban_id INT NOT NULL,
    FOREIGN KEY (ban_id) REFERENCES ban(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE notification (
    id SERIAL PRIMARY KEY,
    description TEXT NOT NULL,
    date DATE NOT NULL DEFAULT CURRENT_DATE,
    user_id INT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE user_notification (
    notification_id INT PRIMARY KEY,
    trigger_user_id INT NOT NULL,
    response_type response_type,
    user_notification_type user_notification_type NOT NULL,
    FOREIGN KEY (notification_id) REFERENCES notification(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (trigger_user_id) REFERENCES users(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE post_notification (
    notification_id INT PRIMARY KEY,
    trigger_post_id INT NOT NULL,
    post_notification_type post_notification_type NOT NULL,
    FOREIGN KEY (notification_id) REFERENCES notification(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (trigger_post_id) REFERENCES post(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE comment_notification (
    notification_id INT PRIMARY KEY,
    trigger_comment_id INT NOT NULL,
    comment_notification_type comment_notification_type NOT NULL,
    FOREIGN KEY (notification_id) REFERENCES notification(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (trigger_comment_id) REFERENCES comment(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE group_owner_notification (
    notification_id INT PRIMARY KEY,
    trigger_group_id INT NOT NULL,
    group_owner_notification_type group_owner_notification_type NOT NULL,
    FOREIGN KEY (notification_id) REFERENCES notification(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (trigger_group_id) REFERENCES groups(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE group_member_notification (
    notification_id INT PRIMARY KEY,
    trigger_group_id INT NOT NULL,
    response_type response_type,
    group_member_notification_type group_member_notification_type,
    FOREIGN KEY (notification_id) REFERENCES notification(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (trigger_group_id) REFERENCES groups(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE follows (
    user1_id INT NOT NULL,
    user2_id INT NOT NULL,
    request_status response_type NOT NULL,
    PRIMARY KEY (user1_id, user2_id),
    FOREIGN KEY (user1_id) REFERENCES users(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (user2_id) REFERENCES users(id) ON UPDATE CASCADE ON DELETE CASCADE
);
```

### A.2 Database population

> The population script includes an amount of tuples suitable for testing and with plausible values for the fields of the database. Only a sample of the database population script is included here, namely the first ten rows of each table population.

```sql
INSERT INTO users (id, username, firstname, surname, password, email, bio_description, is_public, admin, type, profile_picture)
VALUES
-- Admin users
(1, 'admin_tina', 'Tina', 'Wright', 'Admin1234!', 'tina.wright@admin.com', 'Platform admin. Here to keep things safe and friendly!', TRUE, TRUE, 'admin', 1),
(2, 'admin_jake', 'Jake', 'Miller', 'SecurePass@89', 'jake.miller@admin.com', 'Community administrator. Reach out for support!', TRUE, TRUE, 'admin', 2),
(3, 'admin_alex', 'Alex', 'Taylor', 'AdminPass#101', 'alex.taylor@admin.com', 'Ensuring a great experience for all pet lovers!', TRUE, TRUE, 'admin', 3),
(4, 'admin_sara', 'Sara', 'Moore', 'P@ssword2023', 'sara.moore@admin.com', 'Helping moderate and improve your experience here.', TRUE, TRUE, 'admin', 4),
(5, 'admin_chris', 'Chris', 'Hall', 'ChAdmin2024!', 'chris.hall@admin.com', 'Happy to support this community of animal lovers.', TRUE, TRUE, 'admin', 5),
-- Normal users
(6, 'furryfriend95', 'Ella', 'Johnson', 'DogLover123!', 'ella.johnson@gmail.com', 'Dog mom of two. Looking for playdates!', TRUE, FALSE, 'pet owner', 6),
(7, 'pawsnclaws', 'Liam', 'Brown', 'Paws@123!', 'liam.brown@outlook.com', 'Dog trainer and animal lover. Happy to share tips!', TRUE, FALSE, 'pet owner', 7),
(8, 'vet_lisa', 'Lisa', 'Martinez', 'HealingPaws@2022', 'lisa.martinez@vetcare.com', 'Veterinarian specializing in exotic pets. Here to help with health tips!', TRUE, FALSE, 'veterinarian', 8),
(9, 'felinefrenzy', 'Emma', 'Davis', 'CatsRule#2023', 'emma.davis@adoptpets.com', 'Managing an adoption agency for cats. Find your new friend today!', TRUE, FALSE, 'adoption organization', 9),
(10, 'rescuecharlie', 'Charlie', 'Wilson', 'SafePaws789?', 'charlie.wilson@rescuehub.org', 'Animal rescuer focused on rehabilitating strays.', TRUE, FALSE, 'rescue organization', 10);

INSERT INTO groups (id, name, description, is_public, img_id, owner_id)
VALUES
(1, 'Walking Routes for Dogs', 'I created this group so we can exchange nice walking routes for our dogs (or other animals) and maybe go for a walk together!', TRUE, 101, 62),
(2, 'Pet Adoptions & Fostering', 'Join us to discuss fostering and adopting pets in need, share resources, and support each other!', TRUE, 102, 58),
(3, 'Aquarium Lovers', 'This group is for all those who love keeping aquariums! Share tips, tank setups, and fish care advice.', TRUE, 103, 95),
(4, 'Parrot Enthusiasts', 'A community for parrot owners to discuss training, care, and share stories about these intelligent birds!', FALSE, 104, 57),
(5, 'Dog Training Tips', 'Here we discuss all things dog training, from obedience to agility and tricks. Lets help each other raise well-behaved pups!', FALSE, 105, 99),
(6, 'Cat Café Fans', 'A group for cat lovers and café goers! Share recommendations and discuss all things feline over a cup of coffee.', TRUE, 106, 59),
(7, 'Reptile Keepers', 'A safe space for reptile owners to share knowledge on proper care, enclosure setups, and feeding tips.', TRUE, 107, 70),
(8, 'Pet Photography', 'Dedicated to those who love capturing moments with their pets. Share tips, gear advice, and your favorite shots!', FALSE, 108, 54),
(9, 'Lost & Found Pets', 'A community effort to reunite lost pets with their owners. Share missing pet posts and volunteer in search efforts.', TRUE, 109, 91),
(10, 'Pet-Friendly Travel', 'Love traveling with your pets? This group is for sharing tips, pet-friendly locations, and travel stories.', TRUE, 110, 83);

INSERT INTO group_participant (user_id, group_id)
VALUES 
(61, 1), (62, 1), (63, 1), (72, 1), (83, 1), 
(88, 1), (93, 1), (97, 1), (99, 1), (58, 2);

INSERT INTO message (id, content, date, sender_id, group_id)
VALUES
-- Group 1: Walking Routes for Dogs
(1, 'Hi, I am new here, does anybody know any good walking routes I can do with my dog?', '2024-11-01 08:55:23', 99, 1),
(2, 'Welcome! I usually take my dog to Sunset Park. It has a nice, shaded trail.', '2024-11-01 09:02:15', 62, 1),
(3, 'Oh, I love that park too! There’s a dog-friendly café nearby as well.', '2024-11-01 09:18:42', 97, 1),
(4, 'Does anyone know if the trails are okay for smaller dogs? Mine is only 5 pounds!', '2024-11-01 10:12:30', 63, 1),
(5, 'Definitely! I’ve seen lots of small dogs there. Just bring water as some parts are steep.', '2024-11-01 10:24:53', 83, 1),
-- Group 2: Pet Adoptions & Fostering
(6, 'Hello everyone! I’m interested in fostering cats. Any advice for a first-timer?', '2024-11-02 14:45:12', 92, 2),
(7, 'Hi! Make sure to give them their own space at first. Cats need a safe spot to adjust.', '2024-11-02 15:01:47', 91, 2),
(8, 'Absolutely! And be patient; some cats need a bit more time to feel comfortable.', '2024-11-02 15:12:31', 58, 2),
(9, 'Thanks, I’ll try setting up a cozy corner for them.', '2024-11-02 15:45:10', 92, 2),
(10, 'Don’t hesitate to reach out if you have any questions. Fostering is so rewarding!', '2024-11-02 16:02:20', 94, 2);

INSERT INTO follows (user1_id, user2_id)
VALUES
(1, 2), (2, 1), (3, 4), (4, 3), 
(5, 6), (6, 5), (7, 8), (8, 7), 
(9, 10), (10, 9);

INSERT INTO post (id, creation_date, description, user_id, post_picture_id) 
VALUES
(1, '2024-10-30 08:00:00', 'Welcome to the platform! We hope you have a fantastic experience connecting with fellow pet lovers.', 1, 131),
(2, '2024-10-30 09:00:00', 'Reminder: Always be respectful and kind to others. Let’s keep this community positive!', 2, 132),
(3, '2024-10-30 10:00:00', 'New safety features are live! Check out the latest updates in your settings.', 3, 133),
(4, '2024-10-30 11:00:00', 'Community guidelines have been updated. Make sure to review the latest changes.', 4, 134),
(5, '2024-10-30 12:00:00', 'Looking for feedback! Let us know how we can improve your experience.', 5, 135),
(6, '2024-10-30 13:00:00', 'Anyone interested in a playdate for small dogs in the park this weekend?', 6, 136),
(7, '2024-10-30 14:00:00', 'Sharing some training tips for reactive dogs. Happy to answer any questions!', 6, 137),
(8, '2024-10-30 15:00:00', 'Exotic pet health advice available here! Ask your questions in the comments.', 7, 138),
(9, '2024-10-30 16:00:00', 'Check out my new tarantula! Super fascinating creatures.', 7, 139),
(10, '2024-10-30 17:00:00', 'Who else is a bird lover here? Share your best parrot pictures!', 7, 140);

INSERT INTO post_like (post_id, user_id)
VALUES
(1, 15), (1, 22), (1, 34), (2, 16), (2, 24), (2, 35), 
(3, 17), (3, 25), (3, 45), (4, 19);

INSERT INTO post_tag (post_id, user_id)
VALUES
(1, 22), (1, 34), 
(2, 16),
(3, 45), (3, 25), 
(5, 30),
(6, 22), 
(7, 33), (7, 18),
(9, 50);

INSERT INTO comment (id, content, date, post_id, user_id, previous_comment_id)
VALUES
(1, 'This sounds so fun! What kind of pets do you have?', '2024-11-04 11:15:00', 1, 15, NULL),
(2, 'I agree! Would love to know more about it.', '2024-11-04 11:20:00', 1, 22, 1),
(3, 'I’ve had a sugar glider for two years! They’re adorable!', '2024-11-04 12:30:00', 2, 30, NULL),
(4, 'What kind of setup do you use for them?', '2024-11-04 12:40:00', 2, 45, 3),
(5, 'They need lots of room to glide! Make sure to set up high spaces.', '2024-11-04 12:55:00', 2, 30, 4),
(6, 'I use clumping litter – it’s a life-saver!', '2024-11-04 15:30:00', 5, 56, NULL),
(7, 'Same here! It makes cleaning so much easier.', '2024-11-04 15:45:00', 5, 64, 6),
(8, 'I’d love to see the videos! Here’s one of my cat being silly.', '2024-11-04 18:10:00', 9, 59, NULL),
(9, 'Your cat is so cute! Mine just stares at the screen.', '2024-11-04 18:25:00', 9, 67, 8),
(10, 'What kind of plants did you get? I need some ideas.', '2024-11-05 08:15:00', 12, 61, NULL);

INSERT INTO comment_like (comment_id, user_id)
VALUES
(26, 55), (26, 12),
(27, 55),
(28, 55), (28, 34),
(29, 60), (29, 45),
(30, 60),
(31, 70),
(32, 70);

INSERT INTO comment_tag (comment_id, user_id)
VALUES
(26, 11),
(27, 55),
(28, 34),
(29, 12),
(30, 60),
(31, 70),
(32, 29),
(33, 14),
(34, 72),
(35, 95);

INSERT INTO ban (id, reason, date, active, user_id)
VALUES
(1, 'Inappropriate behavior', '2024-10-15 09:00:00', FALSE, 5),
(2, 'Spamming posts', '2024-10-16 10:30:00', FALSE, 13),
(3, 'Harassment of other users', '2024-10-17 11:00:00', FALSE, 20),
(4, 'Using offensive language', '2024-10-18 12:15:00', FALSE, 25),
(5, 'Sharing inappropriate content', '2024-10-19 13:20:00', FALSE, 33),
(6, 'Impersonation', '2024-10-20 14:45:00', FALSE, 42),
(7, 'Inactivity (over 6 months)', '2024-10-21 15:30:00', FALSE, 56),
(8, 'Violation of community guidelines', '2024-10-22 16:00:00', FALSE, 64),
(9, 'Using multiple accounts', '2024-10-23 17:10:00', FALSE, 72),
(10, 'Excessive negativity', '2024-10-24 18:20:00', TRUE, 81);

INSERT INTO appeal (id, reason, date, status, ban_id)
VALUES
(1, 'I promise to follow the rules.', '2024-10-28 09:30:00', TRUE, 1),
(2, 'I misunderstood the guidelines.', '2024-10-29 10:00:00', TRUE, 2),
(3, 'I will change my behavior.', '2024-10-30 11:00:00', TRUE, 3),
(4, 'I didn’t mean to offend anyone.', '2024-10-31 12:00:00', TRUE, 4),
(5, 'I have learned from my mistakes.', '2024-11-01 13:00:00', TRUE, 5),
(6, 'I will be more careful in the future.', '2024-11-02 14:00:00', TRUE, 6),
(7, 'My absence was due to personal issues.', '2024-11-03 15:00:00', TRUE, 7),
(8, 'I will adhere to the guidelines.', '2024-11-04 16:00:00', TRUE, 8),
(9, 'I did not realize it was against the rules.', '2024-11-05 17:00:00', TRUE, 9),
(10, 'I believe the ban was unfair.', '2024-11-06 18:00:00', FALSE, 10);

INSERT INTO notification (id, description, date, user_id)
VALUES
-- User Notifications
(1, 'admin_tina started following you.', '2024-10-08 02:40:31', 1),
(2, 'admin_jake started following you.', '2024-10-24 07:48:10', 2),
(3, 'admin_alex started following you.', '2024-10-03 02:13:53', 3),
(4, 'admin_sara started following you.', '2024-10-03 07:37:53', 4),
(5, 'admin_chris started following you.', '2024-09-05 11:35:11', 5),
(6, 'furryfriend95 started following you.', '2024-09-20 01:57:03', 6),
(7, 'pawsnclaws started following you.', '2024-10-23 04:46:39', 7),
(8, 'vet_lisa started following you.', '2024-10-01 02:06:02', 8),
(9, 'felinefrenzy started following you.', '2024-09-22 10:24:00', 9),
(10, 'rescuecharlie started following you.', '2024-09-22 09:44:33', 10);

INSERT INTO user_notification (notification_id, trigger_user_id, response_type, user_notification_type)
VALUES
(1, 2, NULL, 'start_following'),
(2, 1, NULL, 'start_following'),
(3, 4, NULL, 'start_following'),
(4, 3, NULL, 'start_following'),
(5, 6, NULL, 'start_following'),
(6, 5, NULL, 'start_following'),
(7, 8, NULL, 'start_following'),
(8, 7, NULL, 'start_following'),
(9, 10, NULL, 'start_following'),
(10, 9, NULL, 'start_following');

INSERT INTO post_notification (notification_id, trigger_post_id, post_notification_type)
VALUES
-- Post Likes
(255, 1, 'post_likes'),
(256, 1, 'post_likes'),
(257, 1, 'post_likes'),
(258, 2, 'post_likes'),
(259, 2, 'post_likes'),
(260, 2, 'post_likes'),
(261, 3, 'post_likes'),
(262, 3, 'post_likes'),
(263, 3, 'post_likes'),
(264, 4, 'post_likes');

INSERT INTO comment_notification (notification_id, trigger_comment_id, comment_notification_type)
VALUES
-- Comment Answers
(497, 2, 'comment_answer'),
(498, 4, 'comment_answer'),
(499, 5, 'comment_answer'),
(500, 7, 'comment_answer'),
(501, 9, 'comment_answer'),
(502, 11, 'comment_answer'),
(503, 14, 'comment_answer'),
(504, 16, 'comment_answer'),
(505, 19, 'comment_answer'),
(506, 21, 'comment_answer');

INSERT INTO group_owner_notification (notification_id, trigger_group_id, group_owner_notification_type)
VALUES
-- Join Requests
(568, 4, 'join_request'),
(570, 4, 'join_request'),
(572, 4, 'join_request'),
(574, 4, 'join_request'),
(576, 4, 'join_request'),
(578, 5, 'join_request'),
(580, 5, 'join_request'),
(582, 5, 'join_request'),
(584, 5, 'join_request'),
(586, 5, 'join_request');

INSERT INTO group_member_notification (notification_id, trigger_group_id, response_type, group_member_notification_type)
VALUES
-- Join Response
(569, 4, 'accepted', 'join_response'),
(571, 4, 'accepted', 'join_response'),
(573, 4, 'accepted', 'join_response'),
(575, 4, 'accepted', 'join_response'),
(577, 4, 'accepted', 'join_response'),
(579, 5, 'accepted', 'join_response'),
(581, 5, 'accepted', 'join_response'),
(583, 5, 'accepted', 'join_response'),
(585, 5, 'accepted', 'join_response'),
(587, 5, 'accepted', 'join_response');
```
---

### A.3. Triggers
> The SQL code for triggers including additional comments can be found here.

```sql
-- Prevent users from following themselves
CREATE FUNCTION prevent_self_follow()
RETURNS TRIGGER AS 
$BODY$
BEGIN
    IF NEW.user1_id = NEW.user2_id THEN
        RAISE EXCEPTION 'A user cannot follow themselves';
    END IF;
    RETURN NEW;
END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER check_self_follow
    BEFORE INSERT ON follows
    FOR EACH ROW
    EXECUTE FUNCTION prevent_self_follow();


----------------------------------------
-- Anonymizar user data when a user is deleted
CREATE OR REPLACE FUNCTION anonymize_user_data()
RETURNS TRIGGER AS 
$BODY$
BEGIN
    -- Anonymize user data in the 'users' table
    UPDATE users
    SET 
        username = CONCAT('deleted_user_', OLD.id),
        firstname = 'Anonymous',
        surname = 'User',
        bio_description = NULL,
        email = NULL,
        is_public = FALSE,
        profile_picture = NULL
    WHERE id = OLD.id;

    -- Remove user from any groups they were part of
    DELETE FROM group_participant
    WHERE user_id = OLD.id;

    RETURN NULL; 
END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER anonymize_user_on_delete
AFTER DELETE ON users
FOR EACH ROW
EXECUTE FUNCTION anonymize_user_data();


----------------------------------------
--Prevent like more than one time a post
CREATE FUNCTION prevent_more_post_likes() 
RETURNS TRIGGER AS 
$BODY$
BEGIN
    -- Check if the like already exists for the post by the same user
    IF EXISTS (
        SELECT 1 
        FROM post_like 
        WHERE post_id = NEW.post_id AND user_id = NEW.user_id
    ) THEN
        RAISE EXCEPTION 'A user can only like a post once';
    END IF;
    -- If no duplicate, allow the like insertion
    RETURN NEW;
END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER check_more_post_likes
    BEFORE INSERT ON post_like
    FOR EACH ROW
    EXECUTE FUNCTION prevent_more_post_likes();


----------------------------------------
-- Like post notification
CREATE FUNCTION notify_post_like() 
RETURNS TRIGGER AS 
$BODY$
BEGIN
    -- Insert a notification for the post owner
    INSERT INTO notification (description, date, user_id)
    VALUES ('Your post received a like!', CURRENT_DATE, (SELECT user_id FROM post WHERE id = NEW.post_id));

    -- Get the notification ID of the created notification
    INSERT INTO post_notification (notification_id, trigger_post_id, post_notification_type)
    VALUES (currval('notification_id_seq'), NEW.post_id, 'post_likes'); 
    
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER post_like_notification
    AFTER INSERT ON post_like
    FOR EACH ROW
    EXECUTE FUNCTION notify_post_like();


----------------------------------------
-- Comment post notification
CREATE FUNCTION notify_post_comment() 
RETURNS TRIGGER AS 
$BODY$
BEGIN
    -- Insert a notification for the post owner
    INSERT INTO notification (description, date, user_id)
    VALUES ('Your post received a new comment!', CURRENT_DATE, (SELECT user_id FROM post WHERE id = NEW.post_id));

    -- Insert post-specific notification
    INSERT INTO post_notification (notification_id, trigger_post_id, post_notification_type)
    VALUES (currval('notification_id_seq'), NEW.post_id, 'post_comments');
    
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER post_comment_notification
    AFTER INSERT ON comment
    FOR EACH ROW
    EXECUTE FUNCTION notify_post_comment();


----------------------------------------
-- Comment lile notification
CREATE FUNCTION notify_comment_like() 
RETURNS TRIGGER AS 
$BODY$
BEGIN
    -- Insert a notification for the comment owner
    INSERT INTO notification (description, date, user_id)
    VALUES ('Your comment received a like!', CURRENT_DATE, (SELECT user_id FROM comment WHERE id = NEW.comment_id));

    -- Insert comment-specific notification
    INSERT INTO comment_notification (notification_id, trigger_comment_id, comment_notification_type)
    VALUES (currval('notification_id_seq'), NEW.comment_id, 'comment_likes');
    
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER comment_like_notification
    AFTER INSERT ON comment_like
    FOR EACH ROW
    EXECUTE FUNCTION notify_comment_like();


----------------------------------------
-- Tag in a post notification
CREATE FUNCTION notify_post_tag() 
RETURNS TRIGGER AS 
$BODY$
BEGIN
    -- Insert a notification for the tagged user
    INSERT INTO notification (description, date, user_id)
    VALUES ('You were tagged in a post!', CURRENT_DATE, NEW.user_id);

    -- Insert post-specific notification
    INSERT INTO post_notification (notification_id, trigger_post_id, post_notification_type)
    VALUES (currval('notification_id_seq'), NEW.post_id, 'post_tags');
    
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER post_tag_notification
    AFTER INSERT ON post_tag
    FOR EACH ROW
    EXECUTE FUNCTION notify_post_tag();


----------------------------------------
-- Follow request notification
CREATE FUNCTION notify_follow_request() 
RETURNS TRIGGER AS 
$BODY$
BEGIN
    -- Insert a notification for the user being followed
    INSERT INTO notification (description, date, user_id)
    VALUES ('You have a new follow request!', CURRENT_DATE, NEW.user2_id);

    -- Insert user-specific notification
    INSERT INTO user_notification (notification_id, trigger_user_id, user_notification_type)
    VALUES (currval('notification_id_seq'), NEW.user1_id, 'follow_request');
    
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER follow_request_notification
    AFTER INSERT ON follows
    FOR EACH ROW
    EXECUTE FUNCTION notify_follow_request();


----------------------------------------
-- Group join request notification
CREATE FUNCTION notify_group_join_request()
RETURNS TRIGGER AS
$BODY$
BEGIN
    -- Check if the group is public
    IF NOT (SELECT is_public FROM groups WHERE id = NEW.group_id) THEN
        -- Insert a notification for the group owner
        INSERT INTO notification (description, date, user_id)
        VALUES ('A user has requested to join your group.', CURRENT_DATE, (SELECT owner_id FROM groups WHERE id = NEW.group_id));

        -- Insert group-owner-specific notification
        INSERT INTO group_owner_notification (notification_id, trigger_group_id, group_owner_notification_type)
        VALUES (currval('notification_id_seq'), NEW.group_id, 'join_request');
    END IF;

    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER group_join_request_notification
    AFTER INSERT ON group_participant
    FOR EACH ROW
    EXECUTE FUNCTION notify_group_join_request();


----------------------------------------
-- New message notification
CREATE FUNCTION notify_group_message() 
RETURNS TRIGGER AS 
$BODY$
BEGIN
    -- Insert a notification for each group member except the sender
    INSERT INTO notification (description, date, user_id)
    SELECT 'New message in your group.', CURRENT_DATE, user_id
    FROM group_participant
    WHERE group_id = NEW.group_id AND user_id != NEW.sender_id;

    -- Insert group-member-specific notification
    INSERT INTO group_member_notification (notification_id, trigger_group_id, group_member_notification_type)
    SELECT currval('notification_id_seq'), NEW.group_id, 'new_message'
    FROM group_participant
    WHERE group_id = NEW.group_id AND user_id != NEW.sender_id;
    
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER group_message_notification
    AFTER INSERT ON message
    FOR EACH ROW
    EXECUTE FUNCTION notify_group_message();


----------------------------------------
-- Answer in your comment notification
CREATE FUNCTION notify_comment_reply() 
RETURNS TRIGGER AS 
$BODY$
BEGIN
    -- Insert a notification for the comment owner of the previous comment
    INSERT INTO notification (description, date, user_id)
    VALUES ('Your comment received a reply!', CURRENT_DATE, (SELECT user_id FROM comment WHERE id = NEW.previous_comment_id));

    -- Insert comment-specific notification
    INSERT INTO comment_notification (notification_id, trigger_comment_id, comment_notification_type)
    VALUES (currval('notification_id_seq'), NEW.id, 'comment_answer');
    
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER comment_reply_notification
    AFTER INSERT ON comment
    FOR EACH ROW
    WHEN (NEW.previous_comment_id IS NOT NULL)
    EXECUTE FUNCTION notify_comment_reply();


----------------------------------------
-- Follow request accepted notification
CREATE FUNCTION notify_follow_accepted() 
RETURNS TRIGGER AS 
$BODY$
BEGIN
    -- Insert a notification for the user who sent the follow request
    INSERT INTO notification (description, date, user_id)
    VALUES ('Your follow request has been accepted!', CURRENT_DATE, NEW.user1_id);

    -- Insert user-specific notification
    INSERT INTO user_notification (notification_id, trigger_user_id, user_notification_type)
    VALUES (currval('notification_id_seq'), NEW.user2_id, 'follow_response');
    
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER follow_accepted_notification
    AFTER UPDATE ON follows
    FOR EACH ROW
    WHEN (OLD.user2_id IS DISTINCT FROM NEW.user2_id)
    EXECUTE FUNCTION notify_follow_accepted();

```

### A.4. Transactions
```sql

--| TRAN01 - Create a new group and add the creator as a participant
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

INSERT INTO groups (name, description, is_public, img_id, owner_id)
VALUES ($name, $description, $is_public, $img_id, $owner_id)

INSERT INTO group_participant (user_id, group_id)
VALUES ($owner_id, CURRVAL('groups_id_seq'));

END TRANSACTION;

--| TRAN02 - Create a new post with initial tags

BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

INSERT INTO post (creation_date, description, user_id, post_picture_id)
    VALUES (CURRENT_DATE, $description, $user_id, $picture_id);

IF $tag_user_id IS NOT NULL THEN
    INSERT INTO post_tag (post_id, user_id)
        VALUES (CURRVAL('post_id_seq'), $tag_user_id);
    INSERT INTO notification(id, description, date, user_id)
        VALUES (NEXTVAL('notification_id_seq'), 'Post tag', CURRENT_DATE, $tag_user_id)
    INSERT INTO post_notification (notification_id, trigger_post_id, post_notification_type)
        VALUES (CURRVAL('notification_id_seq'), CURRVAL('post_id_seq'), 'post_tags');

END IF;

END TRANSACTION;

--| TRAN03 - Comment on a post

BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

INSERT INTO comment (content, date, post_id, user_id)
    VALUES ($content, CURRENT_DATE, $post_id, $user_id);
INSERT INTO notification(id, description, date, user_id)
    VALUES (NEXTVAL('notification_id_seq'), 'New Comment on Post', CURRENT_DATE, (SELECT user_id FROM post WHERE id = $post_id));
INSERT INTO post_notification (notification_id, trigger_post_id, post_notification_type)
    VALUES (CURRVAL('notification_id_seq'), $post_id, 'post_comments');

END TRANSACTION;

--| TRAN04 - Delete Account

BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

DELETE FROM group_participant WHERE user_id = $user_id;
DELETE FROM follows WHERE user1_id = $user_id OR user2_id = $user_id;
DELETE FROM user_notification WHERE trigger_user_id = $user_id;
DELETE FROM post_notification WHERE notification_id IN
    (SELECT id FROM notification WHERE user_id = $user_id);
DELETE FROM comment_notification WHERE notification_id IN
    (SELECT id FROM notification WHERE user_id = $user_id);
DELETE FROM group_owner_notification WHERE notification_id IN
    (SELECT id FROM notification WHERE user_id = $user_id);
DELETE FROM group_member_notification WHERE notification_id IN
    (SELECT id FROM notification WHERE user_id = $user_id);
DELETE FROM post_like WHERE user_id = $user_id;
DELETE FROM comment_like WHERE user_id = $user_id;
DELETE FROM post_tag WHERE user_id = $user_id;
DELETE FROM comment_tag WHERE user_id = $user_id;
DELETE FROM message WHERE sender_id = $user_id;
DELETE FROM appeal WHERE ban_id IN (SELECT id FROM ban WHERE user_id = $user_id);
DELETE FROM ban WHERE user_id = $user_id;
DELETE FROM notification WHERE user_id = $user_id;
DELETE FROM comment WHERE user_id = $user_id;
DELETE FROM post WHERE user_id = $user_id;
DELETE FROM users WHERE id = $user_id;

END TRANSACTION;

--| TRAN05 - Leave a group

BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
DELETE FROM group_participant WHERE user_id = $user_id AND group_id = $group_id;

INSERT INTO notification(id, description, date, user_id)
    VALUES (NEXTVAL('notification_id_seq'), 'Member left the group', CURRENT_DATE, (SELECT owner_id FROM groups WHERE id = $group_id));
INSERT INTO group_owner_notification (notification_id, trigger_group_id, group_owner_notification_type)
    VALUES (CURRVAL('notification_id_seq'), $group_id, 'member_leave');

END TRANSACTION;

--| TRAN06 - Allows a user to like a post, preventing duplicate likes, and notifies the post owner about the new like.

BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

IF (SELECT COUNT(*) FROM post_like WHERE post_id = $post_id AND user_id = $user_id) = 0 THEN
    INSERT INTO post_like (post_id, user_id)
        VALUES ($post_id, $user_id);
    INSERT INTO notification(id, description, date, user_id)
        VALUES (NEXTVAL('notification_id_seq'), 'New Like on Post', CURRENT_DATE, (SELECT user_id FROM post WHERE id = $post_id));
    INSERT INTO post_notification (notification_id, trigger_post_id, post_notification_type)
        VALUES (CURRVAL('notification_id_seq'), $post_id, 'post_likes');

ELSE
    RAISE EXCEPTION 'You have already liked this post';
END IF;

END TRANSACTION;

--| TRAN07 - Edit Profile

BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

UPDATE users

SET username = $new_username,
    firstname = $new_firstname,
    surname = $new_surname,
    email = $new_email,    
    bio_description = $new_bio_description
    WHERE id = $user_id;

UPDATE users
SET is_public = $new_is_public
    WHERE id = $user_id;

IF $new_profile_picture IS NOT NULL THEN

UPDATE users
SET profile_picture = $new_profile_picture
    WHERE id = $user_id;
END IF;

END TRANSACTION;

--| TRAN08 - React to a comment

BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

IF (SELECT COUNT(*) FROM comment_like WHERE comment_id = $comment_id AND user_id = $user_id) = 0 THEN

INSERT INTO comment_like (comment_id, user_id)
    VALUES ($comment_id, $user_id);
INSERT INTO notification(id, description, date, user_id)
    VALUES (NEXTVAL('notification_id_seq'), 'New Like on Comment', CURRENT_DATE, (SELECT user_id FROM comment WHERE id = $comment_id));
INSERT INTO comment_notification (notification_id, trigger_comment_id, comment_notification_type, user_id)
    VALUES (CURRVAL('notification_id_seq'), $comment_id, 'comment_likes');
ELSE
    RAISE EXCEPTION 'You have already liked this comment';
END IF;

END TRANSACTION;

--| TRAN09 - Remove Member from Group

BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

INSERT INTO notification(id, description, date, user_id)
    VALUES (NEXTVAL('notification_id_seq'), 'Removed from group', CURRENT_DATE, (SELECT user_id FROM group_participant WHERE group_id = $group_id));
INSERT INTO group_member_notification (notification_id, trigger_group_id, group_member_notification_type)
    VALUES (CURRVAL('notification_id_seq'), $group_id, 'member_removed');
DELETE FROM group_participant WHERE user_id = $member_id AND group_id = $group_id;

END TRANSACTION;

--| TRAN10 - Add Member to Group

BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

INSERT INTO group_participant (user_id, group_id)
    VALUES ($user_id, $group_id);
INSERT INTO notification (id, description, date, user_id)
    VALUES (NEXTVAL('notification_id_seq'), 'Joined group', CURRENT_DATE, (SELECT user_id FROM group_participant WHERE group_id = $group_id));
INSERT INTO group_member_notification (notification_id, trigger_group_id, response_type, group_member_notification_type)
    VALUES (CURRVAL('notification_id_seq'), $group_id, 'accepted', 'join_response');

END TRANSACTION;
```

---



# Revision history

Changes made to the first submission:
1. Change the data schema, the follows table did not store the status of the follow request in A5.1 (6/11/2024) 
2. Adjust EDB according to final Product (18/12/2024 & 22/12/2024)
- Delete picture table as it is redundant to store img_ids and the paths, now we store the paths in the user and post tables respectively
- Exclude group pictures, not defined in user stories and not implemented
- Distinguish between user and post default picture
- Rename attribute in follows table
- Minor changes to non-null and default attributes
- Changes will not be reflected in the population script, database population will be done via web interface

***
GROUP24121, 5/11/2024

* Paula Frindte, up202401597@fe.up.pt (Editor)
* Rodrigo Rodrigues, up202108749@fe.up.pt
* Miguel Aréjula Aísa, up202402361@fe.up.pt
* Diogo Rocha, up201606166@fe.up.pt