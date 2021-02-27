```js
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "kevin.park02@gmail.com",
                fname: "Kevin",
                lname: "Park"
            }
        },
        clients: {
            1: {
                id: 1,
                email: "john.doe@gmail.com",
                fname: "John",
                lname: "Doe",
                income: 85000,
                accountantId: 1
            },
            2: {
                id: 2,
                email: "jane.doe@gmail.com",
                fname: "Jane",
                lname: "Doe",
                income: 95000,
                accountantId: 1
            }
        },
        brackets: {
            10000: {
                id: 1,
                boundary: 10000,
                rate: 0,
                accountantId: 1
            },
            20000: {
                id: 2,
                boundary: 20000,
                rate: 10,
                accountantId: 1
            },
            50000: {
                id: 3,
                boundary: 50000,
                rate: 20,
                accountantId: 1
            },
        },
        lowerBrackets: {
            50000: {
                id: 1,
                boundary: 50000,
                rate: 30,
                accountantId: 1
            }
        },
    errors: {
        session: ["Incorrect username/password combination"]
    },
    session: { id: 1 }
}
```