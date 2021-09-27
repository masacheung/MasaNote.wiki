```js
 {
     entities: {
           users: {
                   1: {
                       id: 1,
                       email: "masa@gmail.com",
                       username: "masa"
                    }
                   2: {
                       id: 2,
                       email: "yu_huan@gmail.com",
                       username: "yu_huan"
                    }
             },
           notes: {
                   1: {
                       id: 1,
                       title: "First Note",
                       body: "Hi",
                       user_id: 1,
                       notebook_id: 1,
                    }
                   2: {
                       id: 2,
                       email: "Second Note",
                       body: "Hi",
                       user_id: 2,
                       notebook_id: 2,
                    }
             },
           notebooks: {
                   1: {
                       id: 1,
                       title: "First Notebook",
                       user_id: 1,
                    },
                   2: {
                       id: 2,
                       email: "Second Note",
                       user_id: 2,
                    }
             },
            tags: {
                   1: {
                       id: 1,
                       name: "First Tag",
                       user_id: 1,
                    },
                   2: {
                       id: 2,
                       name: "Second Tag",
                       user_id: 1,
                    }
             },
            noteTags: {
                   1: {
                       id: 1,
                       tag_id: 1,
                       note_id: 1,
                    }
             }
         },
       ui: {
            modal: true/false,
            loading: true/false
        },
       errors: {
            login: ["Incorect email or password."]
        },
       session: {
           currentUserid: 1
        }
 }
