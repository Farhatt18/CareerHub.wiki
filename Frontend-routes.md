## Frontend Routes
### When Not logged in
- `/`
  - `splash`
- `/login`
  - `SessionForm`
-`/signup`
  - `SessionForm`
`
### When logged in 

- `/feed`
  - `feedComponent`
   - `PostForm`
    -`PostsIndex`
      - `PostItem`
       - `PostDetail`

- `/profile/:id` 
    - User profile page
    - User's activity feed
    - `ProfileComponent`
      - ` PostIndex`
        - `PostIndexitem`
      
- `/profile/:id/experiences` 
  - User's professional experiences show page
  - `ExperienceComponent`
    - `ExperienceIndex`
      - `ExperienceItem`

- `/profile/:id/connections`
   - List of connection requests
   - `ConnectionComponent`
      - `ConnectionsIndex`
        - `ConnectionsItem`

- `/profile/:id/:posts` 
  - User's post index page
  - `UserPostComponent`
     -  `UserPostsIndex`
        - `UserPostIndexItem`

- `/profile/:id/:postId` 
   - Details of a specific post
   - `/posts/:id/comments`
   - `CommentsComponent`
    - `CommentForm`
     - `CommentIndex'
       - `CommentItem`



