```javascript
{
    entities: {
        users: {
            1: {
                id: 1, 
                email: 'chefboiiiiiardi@gmail.com'
            }
        },
        movies: {
            2: {
                id: 2, 
                title: 'Inception', 
                year: 2009,
                description: 'much wow', 
                videoUrl: `.....`,
                imageUrl: `.....`,
            }, 
            6: {
                id: 6, 
                title: 'Interstellar', 
                year: 2014,
                description: 'much wow', 
                videoUrl: `.....`,
                imageUrl: `.....`,
            }, 
            3: {
                id: 3, 
                title: 'SpongeBob SquarePants Movie', 
                year: 2004,
                description: 'much wow', 
                videoUrl: `.....`,
                imageUrl: `.....`,
            }, 
            14: {
             id: 14, 
                title: 'Uncut Gems', 
                year: 2019,
                description: 'much wow', 
                videoUrl: `.....`,
                imageUrl: `.....`,
            }
        },
        userList: {
            4: {
                id: 4, 
                movieId: 11,
                listId: 4 
            }, 
            6: {
                id: 6, 
                movieId: 17,
                listId: 9
            }
        }
        genres: {
            12: {
                id: 1, 
                genre: "Horror"
            },
            14: {
                id: 14, 
                genre: "Action"
            }
        },
        moviesByGenre: {
            7: {
                id: 7,
                movieId: 8,
                genreId: 6
            }, 
            22: {
                id: 22,
                movieId: 9,
                genreId: 12
            }
        },
        ui: {
            loading: true/false
        },
        errors: {
            login: ["Incorrect username/password"]
        },
        session: { currentUserId: 4 }
    }
}


```