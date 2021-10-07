railsGet react working on your app with a basic html element rendering to the page:
<h1>My super awesome app is on it's way...</h1>
add a background color to the body and color the text.
git add, git commit and git push to main branch on GitHub
Walkthrough the "Deploying to Heroku" resource on a/A open to get your app hosted live
Ask for help if you get stuck
Once the above is complete, link your live site to your GitHub wiki
On your machine cut a new feature branch from main called 'user-auth' and begin working on user auth

`git checkout -b user-auth`

Once user-auth is complete, merge the user-auth branch into main and deploy to Heroku

`git checkout main`
`git merge user-auth`
`git add .`
`git commit -m 'Merge user-auth to main'`
`git push`
`git push heroku main`
Once complete ask for a review.
