        
```js
        {
	entities: {
		users: {
                    1:{
                        id: 1,
                        username: "jimmy"
                    },
                    2:{
                        id: 2,
                        username: "jimbo"
                    },
                    3:{
                        id: 3,
                        username: "james"
                    }
                },
		questions: {
                    11: {
                        id: 11,
                        title: " Sample state? ",
                        body: "how do i write a sample state?",
                        authorId: 1
                    },
                    22: {
                        id: 22,
                        title: "is quicksort the best?",
                        body: "does quicksort work for every scenario?",
                        authorId: 1
                    },
                    33: {
                        id: 33,
                        title: "replace letter in javascript",
                        body: "i have a string, how do i replace the letter i with the number 1",
                        authorId: 2
                    }
                },
		answers: {
                    111: {
                        id: 111,
                        body: "no",
                        authorId: "2",
                        questionID: "22"
                    },
                    222: {
                        id: 222,
                        body: "if the array is already sorted in reverse it takes a while to quicksort",
                        authorId: "3",
                        questionID: "22"
                    },
                    333: {
                        id: 333,
                        body: "you can split on 'i', and join on '1'. ie string.split('i').join('1') ",
                        authorId: "1",
                        questionID: "33"
                    },
                },
		votes: {
                    1111: {
                        id: 1111,
                        voterId: 1,
                        answerID: 333,
                        voteValue: 1,
                    },
                    2222: {
                        id: 2222,
                        voterId: 2,
                        answerID: 333,
                        voteValue:,
                    },
                    3333: {
                        id: 3333,
                        voterId: 3,
                        answerID: 333,
                        voteValue: 1,
                    },
                }
	        },
	        session: {
	        	currentUser: 1
	        },
	        ui: {
	        	modalOpen: true
	        },
	        errors: {
		        userErrors: ["username/email already exist", "password is too short"],
		        sessionErrors: ["Incorrect username/password combination"],
		        questionErrors: ["title cannot be empty","body cannot be empty"],
		        answerErrors: ["body cannot be empty"],
	        }
        }
```