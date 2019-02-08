##  Table: users

|Column Name|Data Type |Details |
|-|-|-|
|id|Integer|Not null, primary key |
|username| String|Not null, indexed, unique|
|password| String| Not null|

## Table: blogs 
|Column Name| Data Type| Details|
|-|-|-|
|blog_id|Integer|Not null, primary key|
|posts| Integer| The total number of posts to this blog|
|title| String| Name of the blog|

## Table: posts

|Column Name| Data Type| Details|
|-|-|-|
|id| Integer| not null, primary key|
|blog_id|Integer| Id of the blog it belongs to|
|user_id|Integer| Id of the user who made the post |
|text_title| Text| Title of the post|
|text_body|Text| Main body of the post|


## Table: blogs_users

|Column Name |Data Type| Details|
|-|-|-|
|blog_id|Integer| Not null,primary Key|
|user_id| Integer|ID of the user being assigned to a blog|

## Table: tags

|Column Name |Data Type |Details |
|-|-|-|
|id| Integer| Not null,primary key|
|name| String| TagName,VarChar|

## Table: posts_tags

|Column Name| DataType| Details |
|-|-|-|
|post_id |Integer| Id of the post being tagged|
| tag_id |Integer| Id of the tag being assigned to a post|

## Table: images
|Column Name| DataType| Details |
|-|-|-|
|id| Integer| Not null, primary key|
| User_id|Integer| Id of the user who uploaded the image|
|url|String| URL to the uploaded image|
|caption| String| Image caption|

## Table: posts_images
|Column Name| DataType| Details |
|-|-|-|
|post_id| Integer| not null, primary key|
|image_id|Integer| ID of the image being assigned to a post|