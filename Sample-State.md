```js
{
  entities : {
   users: {
     1: {
      id: 1,
      username: "john_doe",
      email: "runner@example.com",
      password_digest: "hashed_password_1",
      session_token: "session_token_1",
    },
    2: {
      id: 2,
      username: "jane_smith",
      email: "biker@example.com",
      password_digest: "hashed_password_2",
      session_token: "session_token_2",
    },
   20: {
        "id": 20,
        "fname": "Bake",
        "lname": "Reepuff",
        "headline": "Best Baker in NY"
      }
  },
  work_experiences: {
      "1": {
        "id": 1,
        "user_id": 1,
        "title": "CTO",
        "employmentType": "full-time",
        "company": "AlgoLand",
        "location": "New York, New York, United States",
        "startDate": "June 2021",
        "endDate": null,
        "industry": "Computer Software",
        "headline": "CTO at AlgoLand",
        "description": "Lead technological development"
      },
      "2": {
        "id": 2,
        "user_id": 20,
        "title": "Baker",
        "employmentType": "full-time",
        "company": "Breads & Spreads",
        "location": "New York, New York, United States",
        "startDate": "March 2002",
        "endDate": null,
        "industry": "Food",
        "headline": "Best Baker in NY",
        "description": "I baked everything from bagels to souffle."
      }
  },
  education: {
      "1": {
        "id": 1,
        "user_id": 1,
        "school": "Stony Brook University",
        "degree": "Bachelor of Science - BS",
        "field": "Health Science",
        "startYear": 2015,
        "endYear": 2019,
        "grade": 4.0,
        "activities": null,
        "description": null
      },
      "2": {
        "id": 2,
        "user_id": 20,
        "school": "University at Baking",
        "degree": "Bachelor of Baking - BB",
        "field": "Culinary",
        "startYear": 1995,
        "endYear": 1999,
        "grade": 4.0,
        "activities": "Volleyball",
        "description": null
      },
  connections: {
    1: {
      id: 1,
      user_id_1: 1,
      user_id_2: 2,
      status: "accepted",

    }
  },
  posts: {
    1: {
      id: 1,
      author_id: 1,
      content: "Excited to join the local running club!",

    },
    2: {
      id: 2,
      author_id: 2,
      content: "Just completed a thrilling mountain biking trail!",
    }
  },
  likes: {
    1: {
      id: 1,
      user_id: 2,
      post_id: 1,
    },
    2: {
      id: 2,
      user_id: 1,
      post_id: 2,
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    sign_in: ["Couldn't find a CareerHub account associated with this email. Please try again."],
    sign_up: ["Username is already taken. Please choose another one.", "Invalid email format. Please use a valid email address."],
    create_post: ["Please enter some content before posting."],
    update_profile: ["Error updating profile. Please try again later."],
  },
  session: { currentUserId: 2 }
   }
}

```