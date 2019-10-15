How To Deploy Heroku:

1. Download the installer and run the install command for Mac or Windows in your terminal
2. Use the 'heroku login' command in your terminal to log in
3. Check your node, npm, and git versions
4. Clone a sample app from Heroku and cd into the new directory
5. Use the command 'heroku create' to deploy the app
6. Use 'git push heroku master' to deploy your code
7. Run 'heroku ps:scale web=1'to check that one instance of the app is running
8. Open the app by running the 'heroku open' command
9. The 'heroku logs --tail' command will show you information about your running app
10. Press control+c to stop streaming the logs
11. Use a Procfile to declare what command will start your app
12. Scale your app by increasing the number of dynos running
13. Create a package.json by running 'npm init --yes'
14. Install the package.json by running 'npm install'
15. Run the app locally with the 'heroku local web' command
16. Use the normal ACP process and push to heroku master to deploy local changes
17. 'heroku addons:create [addon]' will allow you to add third-party
18. Add a database to your app