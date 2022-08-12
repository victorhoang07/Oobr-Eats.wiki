# Sample State

```js

{
    entities: {
        users: {
            1: {id: 1,
            firstName: "Victor",
            lastName: "Hoang",
            email: "vikterhoang@gmail.com",
            phoneNumber: 9172082833
            },
            2: {
                id: 2,
                firstName: "Deborah",
                lastName: "Wei",
                email: "deborah@gmail.com",
                phoneNumber: 1234567890
            }
        },
        restaurants: {
            1: {
                id: 1,
                name: "Chipotle Mexican Grill",
                address: "680 Avenue of Americas, New York, NY 10010",
                description: "",
                rating: 4.3,
                pricingRating: 1,
                hours: "10:45 AM - 9:30 PM"
            },
            2: {
                id: 2,
                name: "Popeye's",
                address: "934 8th Avenue, New York, NY 10019",
                description: "",
                rating: 4.5,
                pricingRating: 1,
                hours: "10:00 AM - 11:59 PM"
            }
        },
        menus: {
            1: {
                id: 1,
                restaurantName: "Chipotle Mexican Grill",
                restaurantId: 1
            },
            2: {
                id: 2,
                restaurantName: "Popeye's",
                restaurantId: 2
            }
        },
        menuItems: {
            1: {
                id: 1,
                itemName: "Spicy Chicken Sandwich Combo",
                itemPrice: 12.99,
                description: "",
                menuId: 2
            },
            2: {
                id: 2,
                itemName: "Regular Cajun Fries",
                itemPrice: 4.99,
                description: "",
                menuId: 2
            }
        },
        transactions: {
            1: {
                id: 1,
                userId: 1,
                total: 4.99
            }
        },
        transactionItems: {
            1: {
                id: 1,
                transactionId: 1,
                menuItemId: 2,
                quantity: 1,
                itemPrice: 4.99,
                total: 4.99
            }
        },
        reviews: {
            1: {
                id: 1,
                userId: 1,
                restaurantId: 2,
                description: "I love their chicken, so good!",
                rating: 5
            }
        }
    },
    ui: {
       loading: true/false,
       modal: true/false
    },
    errors: {
       login: ["Incorrect username/password combination"],
    },
    session: { currentUserId: 1 }
}

```