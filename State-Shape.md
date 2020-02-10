```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        first_name: "pizza",
        last_name: "rat",
        email: "cheese@gmail.com"
        imgUrl: "generic_profile.jpg"
      },
      2: {
        id: 2,
        first_name: "marvin",
        last_name: "marmot",
        email: "marmot@gmail.com"
        imgUrl: "generic_profile.jpg"
      }
    }
    ratRoutes: {
      1: {
        id: 1,
        route_name: "pizza loop"
        scale: 34394839,
        latitude: 092349034,
        longitude: 349834938,
        duration: 434,
        distance: 4.4,
        rodent_count: 43,
        waypoints: "[123,456]",
        userId: 1
      },
      3: {
        id: 3,
        route_name: "prairie crawl"
        scale: 3434243,
        latitude: 4324234,
        longitude: 245345,
        duration: 44,
        distance: 2.4,
        rodent_count: 13,
        waypoints: "[]",
        userId: 2
      }
    },
    waypoints: {
      123: {
        id: 123,
        route_id: 1
        latitude: 32232,
        longitude: 1232323
      },
       456: {
        id: 123,
        route_id: 1
        latitude: 344345,
        longitude: 23452345
      },
    },
    comments: {
      1: {
        id: 1,
        body: "Woah, nice rat count",
        authorId: 2,
        response_id: null,
        runId: 1
      },
      2: {
        id: 2,
        body: "Thanks bro",
        authorId: 1,
        response_id: 1,
        runId: 1
      }
    }
  },
  errors: {
    login: ["Incorrect username/password"]
  },
  session: { currentUser: 2 }
}