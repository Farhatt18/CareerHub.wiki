```js
{
  entities : {
   users: {
     1: {
      id: 1,
      username: "fast_runner",
      email: "runner@example.com",
      password_digest: "hashed_password_1",
      session_token: "session_token_1",
    },
    2: {
      id: 2,
      username: "biking_king",
      email: "biker@example.com",
      password_digest: "hashed_password_2",
      session_token: "session_token_2",
    }
  },
  profiles: {
    1: {
      id: 1,
      user_id: 1,
      first_name: "John",
      last_name: "Doe",
      profile_picture_url: "url_to_profile_picture_1",
      bio: "Passionate runner and fitness enthusiast.",
      skills: "Running, Endurance, Fitness",
      education: "Bachelor's in Sports Science",
      work-experience: "Running Coach at XYZ Fitness",
      achievements: "Completed 5 marathons",
      privacy_settings: "Custom privacy settings JSON",
      
    },
    2: {
      id: 2,
      user_id: 2,
      first_name: "Jane",
      last_name: "Smith",
      profile_picture_url: "url_to_profile_picture_2",
      bio: "Cycling enthusiast and adventure seeker.",
      skills: "Cycling, Mountain Biking, Adventure Sports",
      education: "Master's in Outdoor Recreation",
      work-experience: "Adventure Tour Guide at AdventureCo",
      achievements: "Crossed the country on a bike tour",
      privacy_settings: "Custom privacy settings JSON",
    }
  },
  "connections": {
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
    sign-in: ["Couldn't find a CareerHub account associated with this email. Please try again."],
    sign-up: ["Username is already taken. Please choose another one.", "Invalid email format. Please use a valid email address."],
    create-post: ["Please enter some content before posting."],
    update-profile: ["Error updating profile. Please try again later."],
  },
  session: { currentUserId: 2 }
   }
}

```