All the API endpoints were tested using [Cucumber](https://cucumber.io/). They can be found here `api-specs/src/test/`. 

## More complex tests
One of the more complex test we've done was for the leaderboard endpoint. Here's what we did. First things first, we've set up an environment by creating 2 users and gave them some rewards by triggering certain events (One of them was a bit more active and got more points). Once the environment setup, we've simply called the leaderboard endpoint and checked that the user with most points was at the top of the leaderboard.