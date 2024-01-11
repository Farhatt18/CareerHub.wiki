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
  - `postsIndex`
  - `postsIndexItem`

- `/profile/:id` 
    - `User profile page`
    - `User's activity feed`

- `/profile/:id/experiences` 
  - `User's professional experiences show page`

- `/profile/:id/connections`
   - `List of connection requests`

- `/profile/:id/:posts` 
  - `User's post index page`

- `/profile/:id/:postId` 
   - `Details of a specific post`
   - `/posts/:id/comments`


