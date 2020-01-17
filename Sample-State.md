{
  entities: {
    servers: {
      1: {
        id: 1,
        name: "ok",
        admin_id: 1
      },
      2: {
        id: 2,
        name: "oo",
        admin_id: 2
      },
    },
    channels: {
      1: {
        id: 1,
        name: "general",
        server_id: 1
      },
      2: {
        id: 2,
        name: "general",
        server_id: 2
      },
      3: {
        id: 3,
        name: "ew",
        server_id:3
      }
    },
    users: {
      3: {
        id: 3,
        username: "user3",
        email: "user3@gmail.com",
        servers: [1, 2]
      },
      2: {
        id: 2,
        username: "user2",
        servers: [1, 3]
      }
    }
  },
  errors: {
    session: ["Incorrect username/password combination"],
    server: ["Server name cannot be blank"],
    channel: ["Channel name cannot be blank"],
  },
  session: { 
    id: 2 
  }
}