# HTML

- `GET /` - FrontendIndex (StaticPagesController#FrontendIndex) - Static HTML page

# API Endpoints

## Users

- `GET /api/users/:id` - Fetch user's information
- `POST /api/users` - Add user to the database after signup
- `PATCH /api/users` - Update user information
- `DELETE /api/users` - Delete user account (cannot delete demo user, but can delete a new user)

## SessionController

- `GET /api/session` - Restore session
- `POST /api/session` - Sign in
- `DELETE /api/session` - Sign out

## Profiles

- `GET /api/profiles/:id` - Fetch user profile information
- `PATCH /api/profiles/:id` - Update user profile information

## Connections

- `GET /api/connections` - Fetch user's connections
- `POST /api/connections` - Create a connection request
- `DELETE /api/connections/:id` - Remove/reject a connection

## Experiences

- `GET /api/experiences` - Fetch experiences for the current profile page (filtered by data/params)
- `POST /api/experiences` - Add user experience (must be on the current user's profile)
- `PATCH /api/experiences/:id` - Update user experience (must be on the current user's profile)
- `DELETE /api/experiences/:id` - Delete user experience (must be on the current user's profile)

## Education

- `GET /api/education` - Fetch education for the current profile page (filtered by data/params)
- `POST /api/education` - Add user education (must be on the current user's profile)
- `PATCH /api/education/:id` - Update user education (must be on the current user's profile)
- `DELETE /api/education/:id` - Delete user education (must be on the current user's profile)

## Posts

- `GET /api/posts` - Fetch relevant posts (user's feed or activity)
- `GET /api/posts/:id` - Fetch post information (only if post has an Image - post will render as a modal)
- `POST /api/posts` - Add a post created by the user
- `PATCH /api/posts/:id` - Edit a post
- `DELETE /api/posts/:id` - Delete a post

## Comments

- `GET /api/comments` - Fetch relevant comments (for post or comment)
- `POST /api/comments` - Add a comment to a post (comment or reply)
- `PATCH /api/comments/:id` - Edit a comment
- `DELETE /api/comments/:id` - Delete a comment

## Likes

- `POST /api/likes` - Add a like to a post or comment
- `DELETE /api/likes/:id` - Remove a like from a post or comment
