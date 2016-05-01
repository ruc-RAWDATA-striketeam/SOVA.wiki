# HTTP web service API Overview
This page will contain an overview of our initial thoughts on the API structure for the HTTP web service layer. We base these considerations on UML diagrams, specifically use-case and system sequence diagrams. So far, the top level objects consist of posts, tags,  favourites, users, and search_users. Of specific note and uncertainty are search_users, which basically correspond to a local personalized login. How exactly we implement this is unclear as of yet.

## To-do
* Figure out how many top-level objects are required and what they should contain.
* Build Post class in C# containing all sub-classes and corresponding attributes.
* Figure out the exact nature of search_users (possibly Troels' lecture next week?)

## Questions
Our web service contains Questions objekts, that can be requested in serveral ways.
The Question objekt represents a StackOverflow question.

A Question objekt contains these attributes:
- Url
- CreationDate
- Score
- Title
- Body
- UserUri
- ClosedDate
- AcceptedAnswerId
- TagsUri
- CommentsUri
- LinkedPostsUri
- AnswersUri

### api/v1.0.0/Questions

Returns all Questions as JSON objects with paging, 10 pr. page as default.

### api/v1.0.0/Questions/{questionId}

Return a Question JSON object that matches the id.

### api/v1.0.0/Questions/{questionId}/Answers

Return a list of all Answer JSON objects that matches the question Id.

### api/v1.0.0/Questions/{questionId}/Comments

Return a list of all Comment JSON objects that matches the question Id.

### api/v1.0.0/Questions/{questionId}/Linkedposts

Return a list of all Answer and Question JSON objects that is linked to in the Question matching the question Id.

### api/v1.0.0/Questions/{questionId}/Tags

Return a list of all Tag JSON objects that is matching the question Id.

### api/v1.0.0/Questions/{questionId}/{searchUserId}/Annotations

Return a list of all Annotation JSON objects that is matching the Question Id and the SearchUser Id.


## Answers
Our web service contains Answers objekts, that can be requested in serveral ways.
The Answer objekt represents a StackOverflow Answer to a Question.

A Answer objekt contains these attributes:
- Url
- CreationDate
- Score
- Body
- UserUri
- QuestionUri
- TagsUri
- CommentsUri
- LinkedPostsUri

### api/v1.0.0/Answers - DONE

Returns all Answers as JSON objects with paging, 10 pr. page as default.

### api/v1.0.0/Answers/{answerId} - DONE

Return a Answer JSON object that matches the id.

### api/v1.0.0/Answers/{answerId}/Comments - DONE

Return a list of all Comment JSON objects that matches the Answer Id.

### api/v1.0.0/Answers/{answerId}/SearchUserId/{searchUserId}/Annotations

Return a list of all Annotation JSON objects that is matching the Answer Id and the SearchUser Id.


## Comments
Our web service contains Comment objekts, that can be requested in serveral ways.
The Comment objekt represents a StackOverflow comment to a post.

A Comment objekt contains these attributes:
- Id
- Postid
- Score
- Body
- CreationDate
- UserId

### api/v1.0.0/Comments

Returns all Comments as JSON objects with paging, 10 pr. page as default.

### api/v1.0.0/Comments/{id}
Searching a comment by it's id.

Return a Comment JSON object that matches the id.

### api/v1.0.0/Comments/{commentId}/{searchUserId}/Annotations

Return a list of all Annotation JSON objects that is matching the Question Id and the SearchUser Id.


## Tags
Our web service contains Tag objekts, that can be requested in serveral ways.
The Tag objekt represents a StackOverflow tag, that can be attached to a Post.

A Tag objekt contains these attributes:
- Id
- Tag
- QuestionsUri

### api/v1.0.0/Tags
Returns all Comments as JSON objects with paging, 10 pr. page as default.

### api/v1.0.0/Tags/{tagId}
Searching tags by id. 

Returns a Tag JSON object containing all it's attributes.

### api/v1.0.0/Tags/{tagId}/Questions 
Returns all Questions with the Tag as JSON objects with paging.


## Users
Our web service contains User objekts.
The User objekt represents a StackOverflow user, that has and can create a Post and a Comment.

A User objekt contains these attributes:
- Id
- DisplayName
- CreationDate
- Location
- Age

### api/v1.0.0/Users
Searching users by id. 

Return a User JSON objects matching the id and contains the user attributes.

### api/v1.0.0/Users?searchstring
Searching users by a search string. 

Returns User JSON objects where the search string is contained in the user name.

## Search Users
Our web service contains SearchUser objekts.
The SearchUser objekt represents a user that searchs StackOverflow and can add annotations to a post.

A SearchUser objekt contains these attributes:
- Id
- MacAdresse

### api/v1.0.0/searchUsers - DONE
Returns all Search User as JSON objects with paging, 10 pr. page as default.

### api/v1.0.0/searchUsers/{searchUserId} - DONE
Return a Search User JSON object that matches the search user Id.

### api/v1.0.0/searchUsers/{searchUserId}/Annotations - DONE
Return all Annotation JSON objects that matches the search user Id.


## Annotations
Our web service contains Annotation objekts, that can be requested in serveral ways.
The Annotation objekt represents a annotation to a StackOverflow question, answer or comment.

A Annotation objekt contains these attributes:
- Url
- Body
- MarkingStart
- MarkingEnd
- QuestionUri
- AnswerUri
- CommentsUri
- SearchUserUri

## api/v1.0.0/annotations - DONE
Returns all Annotaitons as JSON objects with paging, 10 pr. page as default.

### api/v1.0.0/annotations/{annotationId} - DONE
Return a Annotation JSON object that matches the Annotation Id.