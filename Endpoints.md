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

### Grading Config
**Used to add or get the grading config** for an assignment under a particular course.

Endpoint - `/api/v1/grading_config/<course-id>/<assignment-name>`

URI Parameters:
- `course-id`- unique identifier for a course
- `assignment-name` - unique identifier for an assignment within a course

GET - Returns the assignment config if it exists

POST - Body should be the assignment config. Saves the assignment config under the given course and assignment name.

### Grading Run
Used to **start an autograder run** for an assignment. Schedules all the grading jobs in the correct order. The preprocessing job is run first if it exists. Once that is successful, the student grading jobs are scheduled and executed parallelly across multiple graders. Once all the student grading jobs have finished executing (succeeded or failed), the post-processing job will be scheduled.

Endpoint - `/api/v1/grading_run/<course-id>/<assignment-name>`

URI Parameters:
- `course-id`- unique identifier for a course
- `assignment-name` - unique identifier for an assignment within a course

POST - Body should be the run-time environment variables config. This will determine the number of student grading jobs.
