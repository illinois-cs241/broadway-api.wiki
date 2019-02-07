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

### Grading Config - `/api/v1/grading_config/<course-id>/<assignment-name>`
Used to add a grading config for an assignment under a particular course.

Parameters:
- `course-id`- unique identifier for a course
- `assignment-name` - unique identifier for an assignment within a course

GET - Returns the assignment config
POST - Body should contain the assignment config. Saves the assignment config under the given course and assignment name.