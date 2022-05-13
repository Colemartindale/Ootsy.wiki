```javascript
entities: {
            users: {
                1: {
                    id: 1,
                    name: "Dennis",
                    email: "dennis@sample.com",
                    productIds: [1, 2]
                },

                2: {
                    id: 2,
                    name: "Ernest",
                    email: "ernest@sample.com",
                    productIds: [3, 4]
                }
            },

            products: {
                1: {
                    id: 1,
                    productName: "Fox McCloud Super Smash Bros Ultimate Amiibo",
                    description: "Equipped with NFC tags, scan this little figurine to battle and train Fox McCloud. Level 
                                  up as you go and see if you can defeat him.",
                    price: $15.99,
                    category: "Toys, Video Games",
                    quantity: 50,
                    tags: "Star Fox, Video games, Nintendo, Smash Bros",
                    shopId: 1
                },

                2: {
                    id: 2,
                    name: "Gamecube Controller",
                    description: "With notches around the joystick this controller will give any gamer the precision they 
                                  need for success",
                    price: $59.99,
                    category: "Video Games, Controllers",
                    quantity: 10,
                    tags: "Video Games, Controllers, Nintendo, GameCube, Switch",
                    shopId: 2,
                }
            },

            order_items: {
                1: {
                    productId: 1,
                    shopId: 1,
                    orderId: 1
                    orderDate: "5/13/2022"
                },

                2: {
                    productId: 2,
                    shopId: 2,
                    orderId: 2
                    order_date: "6/10/2022"
                }
            },

            orders: {
                1: {
                    buyerId: 2,
                    orderDate: "5/13/2022"
                },

                2: {
                    buyerId: 1,
                    order_date: "6/10/2022"
                }
            },

            cart_items: {
                1: {
                    productId: 1,
                    buyerId: 1,
                    quantity: 20
                },

                2: {
                    productId: 2,
                    buyerId: 2,
                    quantity: 5
                }
            },

            reviews: {
                1: {
                    id: 1,
                    buyerId: 1, 
                    productId: 1,
                    rating: 5, 
                    comment: "These madmen have done it again, they've constructed the most glorious replica of Fox 
                              McCloud I've ever seen."
                },
           
                2: {
                    id: 2,
                    buyerId: 2,
                    productId: 2, 
                    rating: 1, 
                    comment: "Can't believe these bozos would still be selling a 20 year old controller thats not even 
                               ergonomic. >:("
                }
            },

            ui: {
                loading: true/false,
                modal: true/false
            },
            errors: {
                login: ["Incorrect username/password combination"],
                cartForm: ["Invalid quantity"],
            },
            session: { 
                currentUserId: 13 
            }    
    }