# API EndPoints 

HTML API 

Root 
<b>GET/</b>
<br/>
Loads React web app

# JSON API 
### User Methods
* /info - Retrieve Blog Info (GET)
This method returns general information about the blog, such as the title, number of posts, and other high-level data. 

* /likes — Retrieve Blog's Likes (GET)
This method can be used to retrieve the publicly exposed likes from a blog.

* /following — Retrieve Users's following (GET)
This method can be used to retrieve the publicly exposed list of blogs that a blog follows, in order from most recently-followed to first.

* /followers — Retrieve a Users's Followers (GET)
		List of all the people the blog is following as a list.
 
* /posts/submission — Retrieve Submission Posts (GET)
		Return a list of all the posts a user has posted

* /posts - Create a Post (POST)
This  allows you to create posts and posted right away.

* /posts/{post-id} - Editing a Post (Patch)
Allows you to edit posts

* /post/delete – Delete a Post (Post)
Allows you to delete a single post

FOLLOWS
* /user/following – Retrieve the Blogs a User Is Following (GET)
Retrieve the blogs followed by the user 


POST
* /user/follow – Follow a user(id)(POST)
	This will follow a user

* /user/unfollow – Unfollow a user(id) (POST)
This will unfollow a blog


LIKES
* /user/like – Like a Post (POST)
This will a like an individual post. Referencing the user(id) and the post(id) 

* /user/unlike – Unlike a Post (POST)
This will a like an individual post. Referencing the user(id) and the post(id) 


### Search bar
* /tagged – Get Posts with Tag (GET)
*  
