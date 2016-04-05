# HTTP web service API Overview
This page will contain an overview of our initial thoughts on the API structure for the HTTP web service layer. We base these considerations on UML diagrams, specifically use-case and system sequence diagrams. So far, the top level objects consist of posts, tags,  favourites, users, and search_users. Of specific note and uncertainty are search_users, which basically correspond to a local personalized login. How exactly we implement this is unclear as of yet.

## To-do
* Figure out how many top-level objects are required and what they should contain.
* Build Post class in C# containing all sub-classes and corresponding attributes.
* Figure out the exact nature of search_users (possibly Troels' lecture next week?)

## api/v1.0.0/Posts
Our database contains Post objekts, that can be requested in serveral ways.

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
Returns JSON objects containing all attributes 
### api/v1.0.0/Posts/tag
### api/v1.0.0/Posts?search
### api/v1.0.0/Posts?userid

## api/v1.0.0/Tags
### api/v1.0.0/Tags/id
### api/v1.0.0/Tags?search

## api/v1.0.0/Favorites
### api/v1.0.0/Favorites/search_user_id

## api/v1.0.0/Users
### api/v1.0.0/Users/id

## api/v1.0.0/search_users
### api/v1.0.0/search_users/id