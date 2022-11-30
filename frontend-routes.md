# Frontend Routes

## Components
+ App
    + Header/MainNav
    + sideNav
    + Content
    + Footer

## Routes

+ `/`
    + `splash`
+ `/login`
    + `sessionForm`
+ `/signup`
    + `sessionForm`
+ `/questions`
    + `questionIndex`
        + `questionIndexItem`
+ `/questions/:questionId`
    + `questionShow`
+ `/questions/:questionId/edit`
    + `questionForm`
+ `/questions/new`
    + `questionForm`
+ `/users/:userId`
    + `profileComponent`
    + `questionIndex`
        + `questionIndexItem`
+ `/answer/new`
    + `answerForm`
+ `/answers/:answerId/edit`
    + `answerForm`