```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "bcwan",
        email: "bcwan@gmail.com",
        reputation: 122,
        name: "Brian Wan",
        location: "San Francisco, California",
        bronze_points: 10,
        silver_points: 5,
        gold_points: 40,
      },
      82: {
        id: 82,
        username: "sammy_the_redux_slug",
        email: "sammy@ucsc.edu",
        reputation: 12100,
        name: "Sammy Reacts-on-Redux",
        location: "Santa Cruz, California",
        bronze_points: 1011,
        silver_points: 500,
        gold_points: 8000,
      }
    },
    questions: {
      21: {
        title: "How do make a component in React?",
        id: 21,
        questioner_id: 1,
        tags_id: [1, 3],
        reputation: 19,
        description: "I'm having trouble starting my first React component. Any pointers. Thanks.",
        solved: false,
      },
      199: {
        title: "Why is React so cool?",
        id: 199,
        questioner_id: 2,
        tags_id: [1, 3],
        reputation: 8,
        description: "Answer me dudes?",
        solved: false,
      }
    },
    answers: {
      9: {
        id: 9,
        question_id: 21,
        answerer_id: 82,
        description: "Study react docs bro",
        reputation: 900,
      }
    },
    subquestions: {
      10: {
        id: 10,
        question_id: 21,
        description: "How does this question work?",
        reputation: 100,
        user_id: 1,
      }
    },
    subanswers: {
      12: {
        id: 12,
        answer_id: 14,
        question_id: 123,
        user_id: 1,
        description: "Just keep at it my friend.",
      }
    },
    tags: {
      10: {
        id: 10,
        tag_name: "JavaScript",
      },
      15: {
        id: 15,
          tag_name: "React",
      }
    }

  },
  ui: {
      loading: true/false
  },
  errors: {
      login: ["Incorrect username/password combination"],
      questionForm: ["Please fill out question textbox and description"],
      answerForm: ["Please fill an answer"]
  },
  session: { currentUserId: 88 }
}

```