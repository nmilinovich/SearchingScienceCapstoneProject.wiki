API Documentation
#API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a user to be logged in.

* Request: Endpoints that require authentication

* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required"
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the user does not have the
correct role(s) or permission(s).

* Request: Endpoints that require proper authorization

* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden"
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the user's information.

* Require Authentication: false

* Request
  * Method: POST
  * URL: '/api/auth/signup'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "password"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```

* Error response: User already exists with the specified username or email
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "username": "Username is already in use",
        "email": "Email address is already in use"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "password": "Password is required"
      }
    }
    ```

### Log In a User

Logs in a user with valid credentials and returns the user's information.

* Require Authentication: false

* Request
  * Method: POST
  * URL: '/api/auth/login'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "credential": "Username or email is required",
        "password": "Password is required"
      }
    }
    ```

### Get the Current User

Returns the information about the user that is logged in.

* Require Authentication: false

* Request
  * Method: GET
  * URL: '/api/auth/current'
  * Body: none

* Successful Response when there is a logged-in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```

* Successful Response when there is no logged-in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": null
    }
    ```

### Log Out the Current User

Logs out the user.

* Require Authentication: true

* Request
  * Method: DELETE
  * URL: '/api/auth/logout'
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Success"
    }
    ```

## QUESTIONS

### Get all Questions

Returns the user's Questions.

* Require Authentication: true

* Request
  * Method: GET
  * URL: '/api/questions'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Questions": [
        {
         "id": 1,
         "userId": 1,
         "title": "why",
         "description": "does it work like this",
         "type": "physics",
         "bookmarkId": 1,
         "Images": [],
         "numLikes": 0
        },
                {
         "id": 2,
         "userId": 3,
         "title": "how",
         "description": "will it work like this",
         "type": "physics",
         "bookmarkId": 1
         "Images": [],
         "numLikes": 0
        }
      ]
    }
    ```

### Get all Questions owned by the current user

Returns the user's Questions.

* Require Authentication: true

* Request
  * Method: GET
  * URL: '/api/questions/current'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
{
    "Questions": [
        {
            "id": 1,
            "userId": 1,
            "title": "How do I find out health things",
            "description": "These are my legitimate concerns",
            "type": "biology",
            "createdAt": "2024-04-15T08:56:06.119Z",
            "updatedAt": "2024-04-15T08:56:06.119Z",
            "Images": [
                {
                    "url": "url 1"
                }
            ],
            "numLikes": 3
        }
    ]
}
    ```

### Get Question by questionId

Returns the user's Questions.

* Require Authentication: true

* Request
  * Method: GET
  * URL: `/api/questions/:questionId`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
         "id": 1,
         "userId": 1,
         "title": "why",
         "description": "does it work like this",
         "type": "chemistry",
         "image": "url",
         "comments": [
           {
           "id": 1,
           "userId": 1,
           "commentableType": "question",
           "commentableId": 1,
           "title": "need this info",
           "description": "need to know",
           },
          ],
          "Likes": [
             {
               "id": 2,
               "userId": 1,
               "likeType": "answers",
               "likeId": 1,
               "dislike": false,
             },
          ],
         "answers: [
            {
              "id": 1,
              "userId": 2,
              "questionId": 1,
              "title": "My answer",
              "description": "My description",
              "image": "url",
              "Comments": [
                  {
                  "id": 1,
                  "userId": 1,
                  "commentableType": "answer",
                  "commentableId": 1,
                  "title": "need this info",
                  "description": "need to know",
                  },
                  {
                  "id": 2,
                  "userId": 1,
                  "commentableType": "answer",
                  "commentableId": 1,
                  "title": "need more info",
                  "description": "help me help you",
                  },
               ]
                  "Likes": [
                      {
                        "id": 2,
                        "userId": 1,
                        "likeType": "answers",
                        "likeId": 1,
                        "dislike": false,
                      }
                  ],
            },
          ]
       }
    ```


or currently

   ```json
{
    "Question": {
        "id": 1,
        "userId": 1,
        "title": "How do I find out health things",
        "description": "These are my legitimate concerns",
        "type": "biology",
        "createdAt": "2024-04-15T08:56:06.119Z",
        "updatedAt": "2024-04-15T08:56:06.119Z",
        "Answers": [
            {
                "id": 1,
                "userId": 1,
                "questionId": 1,
                "description": "Answer 1",
                "createdAt": "2024-04-15T08:56:06.123Z",
                "updatedAt": "2024-04-15T08:56:06.123Z",
                "Images": [
                    {
                        "id": 3,
                        "userId": 1,
                        "imageableType": "answer",
                        "imageableId": 1,
                        "url": "url 3",
                        "createdAt": "2024-04-15T08:56:06.135Z",
                        "updatedAt": "2024-04-15T08:56:06.135Z"
                    }
                ],
                "Comments": [
                    {
                        "id": 6,
                        "userId": 1,
                        "commentableType": "answer",
                        "commentableId": 1,
                        "description": "Comment 6",
                        "createdAt": "2024-04-15T08:56:06.128Z",
                        "updatedAt": "2024-04-15T08:56:06.128Z",
                        "numLikes": 0
                    }
                ],
                "numLikes": 2
            },
            {
                "id": 4,
                "userId": 1,
                "questionId": 2,
                "description": "Answer 4",
                "createdAt": "2024-04-15T08:56:06.123Z",
                "updatedAt": "2024-04-15T08:56:06.123Z",
                "Images": [],
                "Comments": [
                    {
                        "id": 9,
                        "userId": 3,
                        "commentableType": "answer",
                        "commentableId": 4,
                        "description": "Comment 9",
                        "createdAt": "2024-04-15T08:56:06.128Z",
                        "updatedAt": "2024-04-15T08:56:06.128Z",
                        "numLikes": 0
                    }
                ],
                "numLikes": 0
            },
            {
                "id": 7,
                "userId": 1,
                "questionId": 3,
                "description": "Answer 7",
                "createdAt": "2024-04-15T08:56:06.123Z",
                "updatedAt": "2024-04-15T08:56:06.123Z",
                "Images": [],
                "Comments": [],
                "numLikes": 0
            }
        ],
        "Comments": [
            {
                "id": 1,
                "userId": 1,
                "commentableType": "question",
                "commentableId": 1,
                "description": "Comment 1",
                "createdAt": "2024-04-15T08:56:06.128Z",
                "updatedAt": "2024-04-15T08:56:06.128Z",
                "numLikes": 0
            },
            {
                "id": 2,
                "userId": 2,
                "commentableType": "question",
                "commentableId": 1,
                "description": "Comment 2",
                "createdAt": "2024-04-15T08:56:06.128Z",
                "updatedAt": "2024-04-15T08:56:06.128Z",
                "numLikes": 0
            }
        ],
        "Images": [
            {
                "url": "url 1"
            }
        ],
        "numLikes": -1
    }
}
   ```


* Error response: Question with given id does not exist
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    { "message": "Question could not be found" } 
    ```

### Create Question by the Current User

Creates and returns the user's Question.

* Require Authentication: true

* Request
  * Method: POST
  * URL: '/api/questions/current'
  * Body:

    ```json
    {
      "title": "Tell Me",
      "description": "About Me",
      "type": "chemistry"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "user_id": 1,
      "title": "Tell Me",
      "description": "About Me",
      "type": "chemistry",
      "created_at": "2021-11-19 20:39:36",
      "updated_at": "2021-11-19 20:39:36"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "title": "Title is required",
        "description": "Description is required"
        "type": "Subject type is required"
      }
    }
    ```


### Edit Question by question id

Edits the Question with the provided id;  

* Require Authentication: true
* Require proper authorization: Question must belong to the current user


* Request
  * Method: PUT
  * URL: '/api/questions/:questionId'
  * Body:

    ```json
    {
      "title": "Tell Me",
      "description": "About Me",
      "type": "biology"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "user_id": 1,
      "title": "Tell Me",
      "description": "About Me",
      "type": "biology",
      "created_at": "2021-11-19 20:39:36",
      "updated_at": "2021-11-19 21:39:36"
    }
    ```

* Error response: Question does not exist
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Question couldn't be found"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "title": "Title is required",
        "description": "Description is required"
        "type": "Subject type is required"
      }
    }
    ```

### Delete Question by question id
Deletes question by id.

* Require Authentication: true
* Require proper authorization: Question must belong to the current user

* Request
  * Method: DELETE
  * URL: '/api/questions/:questionId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

* Error response: Question could not be found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Question couldn't be found"
    }
    ```

## Answers

### Get all of the Current User's Answers

Returns all Answers created by the user.

* Require Authentication: true

* Request
  * Method: GET
  * URL: '/api/answers/current'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
{
    "Answers": [
        {
            "id": 1,
            "userId": 1,
            "questionId": 1,
            "description": "Answer 1",
            "createdAt": "2024-04-16T05:42:33.230Z",
            "updatedAt": "2024-04-16T05:42:33.230Z",
            "Images": [
                {
                    "url": "my newest url"
                }
            ],
            "numLikes": 2
        },
        {
            "id": 4,
            "userId": 1,
            "questionId": 2,
            "description": "newer answer description",
            "createdAt": "2024-04-16T05:42:33.230Z",
            "updatedAt": "2024-04-16T05:52:17.933Z",
            "Images": [],
            "numLikes": 0
        },
        {
            "id": 7,
            "userId": 1,
            "questionId": 3,
            "description": "Answer 7",
            "createdAt": "2024-04-16T05:42:33.230Z",
            "updatedAt": "2024-04-16T05:42:33.230Z",
            "Images": [],
            "numLikes": 0
        }
    ]
}
    ```

### Create an answer for a specific question

Creates and returns a new answer for the question.

* Require Authentication: true

* Request
  * Method: POST
  * URL: '/api/answers'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
            {
              "questionId": 1
              "description": "My description",
            },
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
           "id": 1,
           "userId": 2,
           "questionId": 1,
           "description": "My description",
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "questionId": "QuesionId is required",
        "description": "Description is required"
      }
    }
    ```


* Error response: Question could not be found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Question couldn't be found"
    }
    ```

### Edit an Answer belonging to the Current User

Updates and returns a user's existing Answer.

* Require Authentication: true
* Require proper authorization: Answer must belong to the current user

* Request
  * Method: PUT
  * URL: '/api/answers/:answerId'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
         "description": "My description",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
           "id": 1,
           "userId": 2,
           "questionId": 1,
           "title": "My answer",
           "description": "My description",
    }
    ```

* Error response: Couldn't find an answer with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Answer couldn't be found"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "description": "Description is required"
      }
    }
    ```

### Delete an Answer belonging to the Current User

Deletes a user's existing Answer.

* Require Authentication: true
* Require proper authorization: Answer must belong to the current user

* Request
  * Method: DELETE
  * URL: '/api/answers/:answerId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Answer successfully deleted"
    }
    ```

* Error response: Couldn't find an Answer with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Answer couldn't be found"
    }
    ```

## Comments

### Get all of the Current User's Comments

Returns all Comments created by the user.

* Require Authentication: true

* Request
  * Method: GET
  * URL: '/api/comments/current'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
{
    "Comments": [
        {
            "id": 1,
            "userId": 1,
            "commentableType": "question",
            "commentableId": 1,
            "description": "Comment 1",
            "createdAt": "2024-04-16T05:42:33.235Z",
            "updatedAt": "2024-04-16T05:42:33.235Z",
            "numLikes": 1
        },
        {
            "id": 6,
            "userId": 1,
            "commentableType": "answer",
            "commentableId": 1,
            "description": "Comment 6",
            "createdAt": "2024-04-16T05:42:33.235Z",
            "updatedAt": "2024-04-16T05:42:33.235Z",
            "numLikes": 0
        }
    ]
}
    ```

### Create a new comment on a question or answer.
* Require Authentication: true

* Request
  * Method: POST
  * URL: '/api/comments'
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "commentableType": "question"
      "commentableId": 1,
      "description": "new comment"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 2,
      "userId": 3,
      "commentableType": "question",
      "commentableId": 1,
      "description": "new comment",
    }
    ```


### Edit a comment of a Question or Answer.

Changes a question or answers comment.

* Require Authentication: true
* Require proper authorization: Comment must belong to the current user

* Request
  * Method: PATCH
  * URL: '/api/comments/:commentId'
  * Body:

    ```json
    {
      "description": "my newest comment"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
{
    "id": 11,
    "userId": 1,
    "commentableType": "question",
    "commentableId": 3,
    "description": "my newest comment",
    "createdAt": "2024-04-16T09:32:40.400Z",
    "updatedAt": "2024-04-16T09:38:35.074Z"
}
    ```

* Error response: Couldn't find a comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment couldn't be found"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "description": "Description is required"
      }
    }
    ```

### Delete a comment from an associated question or answer.

Removes a comment created by the user.

* Require Authentication: true
* Require proper authorization: Comment must belong to the current user

* Request
  * Method: DELETE
  * URL: '/api/comments/:commentId'
  * Body: None

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }


* Error response: Couldn't find a Comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment couldn't be found"
    }
    ```

## Likes

### Add a like or dislike to a Question or Answer

Creates a positive or negative vote on question or answer.

* Require Authentication: true
* Require Authorization: User cannot already be associated to a like related to specific question or answer.
* Request
  * Method: POST
  * URL: '/api/likes'
  * Body:

    ```json
    {
      "likeableType": "question"
      "likeableId": 1
      "dislike": false
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 2,
      "userId": 3,
      "likeableType": "question",
      "likeableId": 1,
      "dislike": false,
    }
    ```

### Change a like or dislike of a Question or Answer to the opposite.

Changes status of the like.

* Require Authentication: true
* Request
  * Method: PATCH
  * URL: '/api/likes'
  * Body:

    ```json
    {
      "likeableType": "question",
      "likeableId": 4
      "dislike": true
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 2,
      "userId": 3,
      "likeableType": "question",
      "likeableId": 4,
      "dislike": true,
    }
    ```

* Error response: Couldn't find a like with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Like couldn't be found"
    }
    ```

### Delete a like

Removes a like or dislike created by the user.

* Require Authentication: true
* Request
  * Method: DELETE
  * URL: '/api/likes/:likeId'
  * Body: None

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```


* Error response: Couldn't find a like with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Like couldn't be found"
    }
    ```

## Images

### Add an image to a Question or Answer

Creates an image for a question or answer.

* Require Authentication: true
* Require Authorization: User must own the specified question or answer.
* Request
  * Method: POST
  * URL: '/api/images'
  * Body:

    ```json
    {
      "imageableType": "question",
      "imageableId": 1
      "url": "url"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 2,
      "userId": 3,
      "imageableType": "question",
      "imageableId": 1,
      "url": "url",
    }
    ```

### Change an image of a Question or Answer.

Changes an image of a question or answer.

* Require Authentication: true
* Request
  * Method: PATCH
  * URL: '/api/images/:imageId'
  * Body:

    ```json
    {
      "url": "new url"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 2,
      "userId": 3,
      "likeableType": "question",
      "likeableId": 1,
      "url": "new url",
    }
    ```

* Error response: Couldn't find an image with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Image couldn't be found"
    }
    ```

### Delete an image from an associated question or answer.

Removes an image created by the user.

* Require Authentication: true
* Request
  * Method: DELETE
  * URL: '/api/images/:imageId'
  * Body: None

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }


* Error response: Couldn't find an Image with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Image couldn't be found"
    }
    ```