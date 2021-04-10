# Users
## Resource
```
id: uuid;
name: string;
email: string;
timeZone: string; // Standard ISO TimeZone string (ie. America/New_York)
languages: CodingLanguage[];
problemDifficulties: ProblemDifficulty[];
problemTypes: ProblemType[];

// TODO: Figure out Spring Security + oAuth data requirements
```

## Create User - `POST /users`

## Update User - 'PUT /users/:userId`

## Delete User - `DELETE /users/:userId`


## Request User Password Reset - `POST /users/:userId/password_reset`
## User Password Reset - `PUT /users/:userId/password_reset`