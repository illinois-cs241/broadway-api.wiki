Broadway involves a lot of JSON configs. This page aims to consolidate these configs in one place. Other wiki pages should be linking to these when required.

## Course Config
This is an optional JSON object which can be passed on startup to indicate the courses using Broadway and their respective tokens. If this is not provided, Broadway defaults to using what's available in the database. If this is provided, it will overwrite the courses specified in the database.
```
{
    <course-id>: [<token1>, <token2>, ...],
    ...
}
```
We allow each course to specify multiple tokens. They can authenticate their requests with any of them. This is so that if they have multiple services interacting with Broadway, each service could be using a different token. That way if a token is compromised, not all of the infrastructure is affected.