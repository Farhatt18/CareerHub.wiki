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
   - `feedIndex`

- `/profile/:id` 
    - User profile page
    - User's activity feed(eduction, experience, skills, etc)
    - `ProfileComponent`
      - `ProfileForm`
      - `ProfileIndex`
      
- `/profile/:id/experiences` 
  - User's professional experiences show page
  - `ExperiencesComponent`
    - `ExperiencesIndex`
      - `ExperienceItem`

- `/profile/:id/connections`
   - List of connection requests
   - `ConnectionsComponent`
      - `ConnectionsIndex`
        - `ConnectionItem`

- `/profile/:id/:posts` 
  - User's post index page
  - `PostsComponent`
     -  `PostForm`
     -  `PostsIndex`
         - `PostIndexItem`

- `/profile/:id/:postId` 
   - Details of a specific post
   - `/posts/:id/comments`
   - `CommentsComponent`
      - `CommentForm`
      - `CommentIndex`
        - `CommentItem`



