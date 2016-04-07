# HTTP web service API Overview
This page will contain an overview of our initial thoughts on the API structure for the HTTP web service layer. We base these considerations on UML diagrams, specifically use-case and system sequence diagrams. So far, the top level objects consist of posts, tags,  favourites, users, and search_users. Of specific note and uncertainty are search_users, which basically correspond to a local personalized login. How exactly we implement this is unclear as of yet.

## To-do
* Figure out how many top-level objects are required and what they should contain.
* Build Post class in C# containing all sub-classes and corresponding attributes.
* Figure out the exact nature of search_users (possibly Troels' lecture next week?)

Collections
- [[Posts|internal-posts]]
- [[Annotations|internal-annotations]]

internal-posts
## api/v1.0.0/Posts
Our web service contains Post objekts, that can be requested in serveral ways.
The Post objekt represents a StackOverflow post.

A Post objekt contains these attributes:
- Id
- CreationDate
- Score
- Body
- OwnerUserId
- Favorites
- TagPosts

A Post have to subcategories, both subcategories contains additional attributes.
- Answers 
 - Id
 - ParentId
- Questions
 - Id
 - Title
 - CloseDate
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
Searching posts by a user's id.
user id refers to the id of a stackoverflow user.

Returns JSON objects that has been created by the userid, that contains all attributes of the post.

### api/v1.0.0/Posts?searchuserfavorits
Searching posts by a search user's id.
user id refers to the id of a user that searches for solutions on stackoverflow.

Returns Post JSON objects that a search user, has marked as their favorites.

### api/v1.0.0/Posts?searchuserannotation
Searching posts by a search user's id.
user id refers to the id of a user that searches for solutions on stackoverflow.

Returns Post JSON objects that a search user, has added a annotation to.

### api/v1.0.0/Posts?questionspost
Searching posts by a question post id.
question post id refers to the id of a question post stackoverflow.

Returns Post JSON objects that answers the question post.

### api/v1.0.0/Posts?postid
Searching posts that is linked to the post id.
linked posts is stackoverflow posts that is linked to fra the post id.

Returns Post JSON objects is linked to fra the post id.

## api/v1.0.0/Comments
Our web service contains Comment objekts, that can be requested in serveral ways.
The Comment objekt represents a StackOverflow comment to a post.

A Comment objekt contains these attributes:
- Id
- Postid
- Score
- Body
- CreationDate
- UserId

### api/v1.0.0/Comments/id
Searching a comment by it's id.

Return a Comment JSON object that matches the id.

### api/v1.0.0/Comments?postid
Searching comments by a post id.

Returns Comment JSON objects that is attached to the post.

### api/v1.0.0/Comments?userid
Searching comments by a user id.

Returns Comment JSON objects that the user id has created.

### api/v1.0.0/Comments?searchstring
Searching comments by a search string.

Returns Comment JSON objects that contains a sequence of the words and symbols contained in the search string.

## api/v1.0.0/Tags
Our web service contains Tag objekts, that can be requested in serveral ways.
The Tag objekt represents a StackOverflow tag, that can be attached to a Post.

A Tag objekt contains these attributes:
- Id
- Tag

### api/v1.0.0/Tags/id
Searching posts by tag id. 

Returns a Tag JSON object containing all it's attributes.

### api/v1.0.0/Tags?searchtag
Searching tags by a search string. 

Returns Tag JSON objects that contains the string in its tag body.

## api/v1.0.0/Users
Our web service contains User objekts.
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

### api/v1.0.0/Users?searchstring
Searching users by a search string. 

Returns User JSON objects where the search string is contained in the user name.

## api/v1.0.0/search_users
Our web service contains SearchUser objekts.
The SearchUser objekt represents a user that searchs StackOverflow and can add annotations to a post.

A SearchUser objekt contains these attributes:
- Id
- MacAdresse

### api/v1.0.0/search_users/id
Searching a search user by id. 

Return a SearchUser JSON objects matching the id and contains the search user attributes.

### api/v1.0.0/search_users?favoritpostid
Searching search users by post id. 

Returns SearchUser JSON objects that have marked the post id as their favorit. 

### api/v1.0.0/search_users?macadresse
Searching search users by a macadresse. 

Returns SearchUser JSON objects that matches the macadresse. 

internal-annotations
## api/v1.0.0/annotations
Our web service contains annotation objekts.
The Annotation objekt represents a annotation that a user serarching on StackOverflow made on a post or comment.

A SearchUser objekt contains these attributes:
- Id
- Body
- Postid
- Commentid
- Search_User_id

### api/v1.0.0/annotations/id
Searching a annotation by it's id. 

Return a Annotation JSON object with the id. 

### api/v1.0.0/annotations?searchstring
Searching annotations by a searchstring. 

Returns Annotation JSON objects containing the collention of words and symbols the searchstring consists of. 

### api/v1.0.0/annotations?postid
Searching annotations by a post id. 
Post id is the id of the post that the annotation object is connected to.  

Returns Annotation JSON objects where the post id attribute matches the searched post id. 

### api/v1.0.0/annotations?commentid
Searching annotations by a comment id. 
Comment id is the id of the comment that the annotation object is connected to.  

Returns Annotation JSON objects where the comment id attribute matches the searched post id. 

### api/v1.0.0/annotations?searchuserid
Searching annotations by a search user id. 
search user id is the id of the search user that created the annotation object.  

Returns Annotation JSON objects where the searchuserid attribute matches the searchuserid. 