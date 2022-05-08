```javascript
{
    entities {
            users: {
                1: {
                    id: 1,
                    email: "person1@gmail.com",
                    fname: "Person One",
                    productIds: [1,2,3]
                },

                2: {
                    id: 2,
                    email: "person2@gmail.com",
                    fname: "Person Two",
                    productIds: [6,7,8]
                },
            },

            products: {
                1: {
                    id: 1,
                    name: "Climbing Arch with Pillow, Baby standing walking toys",
                    description: "The Wooden Climbing Arch provides an unique opportunity to meet toddlers developmental needs in a safe and supervised way.",
                    price: $19.99,
                    quantity: 20,
                    details: "wood",
                    category: "Baby & Toddler Toys",
                    sellerId: 2,
                },

                2: {
                    id: 2,
                    name: "Small Bow and Arrows - Natural Wood Toy Bow",
                    description: "Imaginative fun for archers of all ages, this bow and arrow is easy to use, safe to shoot, and exciting to play with! Arrows are tipped with soft wool balls and have painted stripes on the ends. Each has a notch to fit onto the bow string and a hole in the bow itself helps guide the arrow for even the youngest shooter to be successful.",
                    price: $29.99,
                    quantity: 30,
                    details: "wood",
                    category: "Baby & Toddler Toys",
                    sellerId: 2,
                }
            },

            reviews: {
                1: {
                    id: 1
                    buyerId: 3, 
                    productId: 2
                    rating: 4, 
                    comments: "my daughter loves this so much."
                },
           
                2: {
                    id: 2
                    buyerId: 2,
                    productId: 10 
                    rating: 5, 
                    feedback: "best toy ever"
                },

                3: {
                    id: 3
                    buyerId: 1, 
                    rating: 2, 
                    feedback: "smelly paint."
                }
            }

            orders: {
                1: {
                    productId: 1,
                    seller_id: 2,
                    buyer_id: 1,
                    order_date: "2/10/2022"
                }

                2: {
                    productId: 1,
                    seller_id: 2,
                    buyer_id: 1,
                    order_date: "2/11/2022"
                },
            },

            cart: {
                1: {
                    productId: 2,
                    quantity: 3
                },

                2: {
                    productId: 3,
                    quantity: 1
                }
            }
        
    ui: {
        modalOpen: true/false
    },

    errors: {
            login: ["Incorrect username/password combination"],
            feedbackForm: ["form cannot be blank"]
    },

    session: { currentUser: user }           
}