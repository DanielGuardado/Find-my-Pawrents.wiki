```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "DogLover@gmail.com",
        first_name: "Oliver",
        last_name: "Tree",
        comment_ids: [94, 234],
        appointmentIds: [12, 23, 14],
      },
      2: {
        id: 2,
        email: "Puppy123@gmail.com",
        first_name: "Sean",
        last_name: "White",
        comment_ids: [23, 45],
        appointmentIds: [10, 13, 16],
      },
      3: {
        id: 3,
        email: "Woof123@gmail.com",
        first_name: "George",
        last_name: "Rodriguez",
        comment_ids: [47, 59],
        appointmentIds: [7, 24, 32],
      },
    dogs: {
      24: {
        id: 24,
        shelter_id: 13,
        description: "Adopt me",
        name: "Sam",
        age: 2,
        breed: "golden retriever",
        strength: "Cuteness Overload",
        color: "Black",
        views: 456,
        adopted: false,     
      },
      31: {
        id: 26,
        shelter_id: 16,
        description: "I'm cute and cuddly",
        name: "Polly",
        age: 4,
        breed: "Pitbull",
        strength: "Super cute",
        color: "White",
        views: 46,
        adopted: false, 
      },
    },
    shelter: {
      50: {
        id: 50,
        shelter_name: "Pups For All",
        shelter_addres: "63 New Lake Drive, NYC, 11453",
        email: "puplover@puppy.com",
        comment_ids: [46, 67],
        dogIds: [4, 12, 23],     
      },
      54: {
        id: 54,
        shelter_name: "Doggos For All",
        shelter_addres: "12 Slow Street, NYC, 11433",
        email: "Doggies@dog.com",
        comment_ids: [56, 90],
        dogIds: [2, 15, 28],
      },
    },
    appointments: {
      55: {
        id: 55,
        user_id: 3,
        dog_id: 2,
        date: "4/12/2021",
        time: "7:40",
        description: "OMG SO CUTE",
        question: "What's hi's favorite dog toy??",
      },
      69: {
        id: 69,
        user_id: 6,
        dog_id: 8,
        date: "4/29/2021"
        time: "4:30",
        description: "I want her!",
      },
    },
    comments: {
      20: {
        id: 20,
        body: "wow so cute",
        authorId: 3,
        dogId: 3,  
      },
      25: {
        id: 25,
        body: "omg i want him",
        authorId: 12,
        dogId: 20,  
      },
    },
  },
  errors: {
    login: ["Incorrect account or password"],
    loggedOut: ["Log in to LitTok"],
  },
  session: { currentUserId: 13 },
}
```