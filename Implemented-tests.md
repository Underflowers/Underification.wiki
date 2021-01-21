We are using Cucumber for all our API tests.

We tested all the API endpoints, you can found all scenarios here : `api-specs/src/test/resources/scenarios/`.

We also tested some more "complexe" features like the leaderboard display. It can be found inside the "events" tests (event.feature and EventSteps.java). To do that, we created 2 users and both of them will have some rewards by calling events. After that we get the leaderboard and will assert that the user who gained the most points will be at the first step of the leaderboard.