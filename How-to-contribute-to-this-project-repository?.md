Welcome Teammates!

1. Please Clone the project to your local machine : `git clone [repository url]`

2. Checkout the develop branch (that's the base branch before production) : `git checkout develop`

3. Update with upstream develop: `git pull upstream develop`

4. Create a new branch with this naming convention: `git checkout -b myname-name-of-the-task`

   for example, if Jas is working on the navigation bar UI, this will be the branch name: `jas-navigation-bar-ui`
   
5. Make as many commits as you can and often. This way you will have a fully backed-up work in progress 

6. When you are finished with the task, please test your work. Check if your changes breaking any other features in the application. 

7. Make sure to push all of your changes into your branch: 

```git status 
   git add . 
   git commit -m "comment" 
   git push```

8. AND THE MERGE REQUEST!!!! i know, it's scary, but we are in this together :) 
   Don't commit your merge. please let at least one of your other teammates review your code 