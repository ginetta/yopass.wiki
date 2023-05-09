# yopass

- URL: https://secrets.ginetta.net/
- HOSTED: https://vercel.com/ginetta/secrets

There's an env var of `REACT_APP_BACKEND_URL` with the value `https://4kguwj7unj.execute-api.eu-west-1.amazonaws.com/dev/` in the Vercel config.

**NOTE** This **Lamda** function is in Europe (Ireland) `eu-west-1`, not the normal location of Frankfurt (I don't know why?). It's in the Ginetta Management `245719891747` account, named `yopass-dev` (even for production 🤷🏼 which is the only environment).

There's also an [empty at the time of checking] [DynamoDB](https://eu-west-1.console.aws.amazon.com/dynamodbv2/home?region=eu-west-1#service) with the table name of `yopass-dev`