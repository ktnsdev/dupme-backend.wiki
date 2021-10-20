# Setup

## Accessing from `master`
Accessing the API via `master` branch yields the most reliability. Because of that, features that are in development will be disabled or not available at all. To connect to `master` branch, simply call the request to **`dupme-backend.heroku.app`**.


## Accessing from `dev`
Accessing the API via `dev` branch gives access to the development features disabled in other branches. The reliability, however, is less than calling from `master` branch. The API might crash from time to time. To connect to `dev` brach, call the request to **`dupme-backend-staging.heroku.app`**.


> NOTE : Calling the API through Heroku might result in the server not respond immediately after the first request. This is because Heroku limits this functionality in their free plan.


## Accessing from `localhost`
To access the API via `localhost`, clone the branch you'd like to try, setup the environment variables, install required dependencies, then run it in command promt or terminal using `npm run` or `yarn start`.

### List of Environment Variables

| Name | | Value
|---------|---|-----------------|
| `NODE_ENV`|required| `production` for master branch <br/>`development` for dev branch
| `PORT`   |optional| (default) `3000` |
| `FIREBASE_DATABASE_DOMAIN` | required | |
| `FIREBASE_SERVICE_ACCOUNT_KEY_JSON` | required | |
| `JWT_SECRET` | required | Secret key for JWT generation


### `GET` Check Alive
After setting up the server in your `localhost`, try calling the API with path `/check-alive`. The server will respond if everything is set up correctly.