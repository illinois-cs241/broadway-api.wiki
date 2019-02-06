### Headers
The headers of all the requests need to have the token authentication format as specified by [HTTP Authentication scheme](https://developer.mozilla.org/en-US/docs/Web/HTTP/Authentication). The format is:
```
{
    'Authorization': 'Bearer <token>'
}
```
Courses need to use the tokens they specified for themselves to the admin. Graders need to use the cluster token.

## Client Endpoints
These are the endpoints used by registered courses. 

### Grading Config - `/api/v1/grading_config`
Used to add a grading config for an assignment under a particular course.