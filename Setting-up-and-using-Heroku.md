# Setup
0. If you haven't already, [create a Heroku account](https://id.heroku.com/login).
1. Shoot a message to Albert and ask him to add you as a Collaborator on Heroku to `pique-developer`.
2. Once you've been added, download the Heroku CLI tool. This will allow you to execute Heroku commands from your command line. You can find installation steps [here](https://devcenter.heroku.com/articles/heroku-cli).
3. Change your current working directory to the project root.
4. Run the command `heroku login`. Enter in your Heroku account credentials.
5. Run the command `heroku git:remote -a pique-developer`. 

# Locally simulating a server
1. Run the command `heroku local` and visit `localhost:5000`, or use whatever port your environment has on by default.

# Deploying changes to the server
1. Add and commit as usual.
2. Run the command `git push heroku master`. This will push to the new heroku/master branch, which links to our remote heroku repository.
3. Check your changes at `http://pique-developer.herokuapp.com/`.