# HTTP web service API Overview
This page will contain an overview of our initial thoughts on the API structure for the HTTP web service layer. We base these considerations on UML diagrams, specifically use-case and system sequence diagrams. So far, the top level objects consist of posts, tags,  favourites, users, and search_users. Of specific note and uncertainty are search_users, which basically correspond to a local personalized login. How exactly we implement this is unclear as of yet.

## To-do
* Figure out how many top-level objects are required and what they should contain.
* Build Post class in C# containing all sub-classes and corresponding attributes.
* Figure out the exact nature of search_users (possibly Troels' lecture next week?)

## api/v1.0.0/Posts
Our database contains Post objekts, that can be requested in serveral ways.
The Post objekt represents a StackOverflow post.

A Post objekt contains these attributes:
- Id
- CreationDate
- Score
- Body
- CloseDate
- Title
- OwnerUserId
- Favorites
- TagPosts

A Post have to subcategories, both subcategories contains additional attributes.
- Answers 
 - Id
 - ParentId
- Questions
 - Id
 - AcceptedAnswerId

### api/v1.0.0/Posts/id
Searching posts by their id's.
 
Returns a JSON object with the id, that contains all attributes of the post.

### api/v1.0.0/Posts?tag
Searching posts by tag's. 

Returns JSON objects with the tag, that contains all attributes of the post.

### api/v1.0.0/Posts?search
Searching posts by a search string. 

Returns JSON objects with words from the search string in its body, that contains all attributes of the post.
//Need to be specified, when we have implemented our search.

### api/v1.0.0/Posts?userid
Searching posts by a userid.
userid referes to the id of a stackoverflow user.

Returns JSON objects that has been created by the userid, that contains all attributes of the post.

## api/v1.0.0/Tags
Our database contains Tag objekts, that can be requested in serveral ways.
The Tag objekt represents a StackOverflow tag, that can be attached to a Post.

A Tag objekt contains these attributes:
- Id
- Tag

### api/v1.0.0/Tags/id
Searching posts by tag id. 

Returns Post JSON objects containing the tag id and other post attributes.

### api/v1.0.0/Tags?search
Searching tags by a search string. 

Returns Post JSON objects that contains the tags which matches the search string and other post attributes.
//Need to be specified, when we have implemented our search.

## api/v1.0.0/Favorites
Our database contains a table that combines search_users and posts.
The Favorites table represents the relation between users and their favorit posts.

A Tag objekt contains these attributes:
- SearchUserId
- PostId

### api/v1.0.0/Favorites/search_user_id
Searching posts by a search user id. 

Returns Post JSON objects that a search user has marked as their favorit.

## api/v1.0.0/Users
Our database contains User objekts.
The User objekt represents a StackOverflow user, that has and can create a Post and a Comment.

A User objekt contains these attributes:
- Id
- DisplayName
- CreationDate
- Location
- Age

### api/v1.0.0/Users/id
Searching users by id. 

Return a User JSON objects matching the id and contains the user attributes.

## api/v1.0.0/search_users
Our database contains SearchUser objekts.
The SearchUser objekt represents a user that searchs StackOverflow and can add annotations to a post.

A SearchUser objekt contains these attributes:
- Id
- MacAdresse

### api/v1.0.0/search_users/id
Searching search users by id. 

Return a SearchUser JSON objects matching the id and contains the search user attributes.