## Frontend Routes
### When Not logged in
- `/`
  - splash
- `/login`
  - SessionForm
- `/signup`
  - SignUpForm

### When logged in 

- `/feed`
  - `feedComponent`
   - feedIndex

- `/profile/:id` 
    - User profile page
    - User's activity feed(eduction, experience, skills, etc)
    - `ProfileComponent`
      - ProfileForm
      - ProfileIndex

- `/profile/:id/connections`
   - List of connection requests
   - `ConnectionsComponent`
      - ConnectionsIndex

- `/profile/:id/:posts` 
  - User's post index page
  - `PostsComponent`
     -  PostForm
     -  PostsIndex


- `/profile/:id/:postId` 
   - Details of a specific post
   - `/posts/:id/comments`
   - `CommentsComponent`
      - CommentForm




