# Frontend Routes
### Component Structure 
* Root
     * App
         * NavigationBar
         * StackOverwhelm
              * Users
              * Questions
              * Answers
                   * Votes
         * NavigationBar
         * Footer

### Routes of components to be rendered on the page in between the NavigationBar and the Footer:

* `/` (if logged in)
    + `QuestionIndex`
        + `QuestionIndexItem`  
 
* `/` (if logged out)
    + `SplashScreen`

* `/login`
    + `SessionForm`

* `/signup`
     + `SessionForm`

* `/users/:userId`
    + `ProfileComponent`
    + `QuestionIndex`
        + `QuestionIndexItem`  

* `/questions/new`
    + `QuestionForm`

* `/questions/:questionId`
    + `QuestionShow`

* `/questions/:questionId/edit`
    + `QuestionForm`