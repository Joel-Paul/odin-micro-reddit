# Task
Users need to be able to:
- Submit links ("posts"),
- Comment on links.

Users do NOT need to be able to comment on comments.

# Basic model:
## Users
username:string [unique, 4-12 chars, present]
email:string [unique, present]
password:string [6-16 chars, present]
has_many posts
has_many comments

## Posts
title:string [present]
body:text [present]
belongs_to user
has_many comments

## Comments
body:text [present]
belongs_to user
belongs_to post
