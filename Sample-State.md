# Sample State

```js

{
    entities: {
        users: {
            1: {id: 1,
            first_name: "Victor",
            last_name: "Hoang",
            email: "vikterhoang@gmail.com",
            phone_number: 9172082833
            },
            2: {
                id: 2,
                first_name: "Deborah",
                last_name: "Wei",
                email: "deborah@gmail.com",
                phone_number: 1234567890
            }
        },
        restaurants: {
            1: {
                id: 1,
                name: "Chipotle Mexican Grill",
                address: "680 Avenue of Americas, New York, NY 10010",
                description: "",
                rating: 4.3,
                pricing_rating: 1,
                hours: "10:45 AM - 9:30 PM"
            },
            2: {
                id: 2,
                name: "Popeye's",
                address: "934 8th Avenue, New York, NY 10019",
                description: "",
                rating: 4.5,
                pricing_rating: 1,
                hours: "10:00 AM - 11:59 PM"
            }
        },
        menus: {
            1: {
                id: 1,
                restaurant_name: "Chipotle Mexican Grill",
                restaurant_id: 1,
            },
            2: {
                id: 2,
                restaurant_name: "Popeye's",
                restaurant_id: 2,
            }
        },
        menu_items: {
            1: {
                id: 1,
                item_name: "Spicy Chicken Sandwich Combo"
                item_price: 12.99
                description: "",
                menu_id: 2
            }
            2: {
                id: 2,
                item_name: "Regular Cajun Fries"
                item_price: 4.99
                description: "",
                menu_id: 2
            }
        },
        transactions: {
            1: {
                id: 1,
                user_id: 1
                total: 4.99
            }
        },
        transaction_items: {
            1: {
                id: 1,
                transaction_id: 1,
                menu_item_id: 2,
                quantity: 1,
                item_price: 4.99,
                total: 4.99
            }
        },
        reviews: {
            1: {
                id: 1,
                user_id: 1,
                restaurant_id: 2,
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