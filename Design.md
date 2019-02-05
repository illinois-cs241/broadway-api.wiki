## Terminology
### Grading Stage
A Grading stage consists of a Docker image and zero or more environment variables, some of which might consist of templates. For example, you can have an image named `autograder` and template that with an environment variable `STUDENT_ID` which specifies which student to run the autograder for. A grading stage fails if the container returns a non-zero exit code or if the container times out.

### Grading Pipeline
Consists of one or more grading stages which are run sequentially (as per the order specified in the array).

### Grading Job
An instance of a grading pipeline is a grading job. For example, you can specify one grading pipeline to grade a student. There will be many instances of this pipeline based on the number of students you specify. A grading job fails if any of the intermediate grading stages fail. The grading job is aborted in case of any stage failure (subsequent stages are not executed) and is marked as failed.

### Grading Run
Usually represents the grading of a single assignment. Consists of the following:
* **Pre-processing job**: This is optional. This is executed before any of the other jobs are scheduled for this run. If this fails, the grading run is marked as failed and none of the other jobs are scheduled. If not defined, student jobs are scheduled right away.
* **Student grading jobs**: Consists of many grading jobs which will be executed simultaneously. These jobs are distributed across the grading machines. Ideally, each student job grades one student. The grading run is unaffected by the failure of any of these jobs (since student's code might break things, timeout the containers, etc).
* **Post-processing job**: This is optional. This is executed after all student jobs have finished. The grading run is marked as failed if this job fails.

## Worker Nodes
The Broadway graders communicate with the API by making requests. We keep track of alive worker nodes using the heartbeat protocol. The worker nodes are currently not capable of listening to requests. So the API can not notify them when events occur (like a grading job is ready to run). The worker nodes are responsible for:
- Polling grading jobs from the API (once they are available) and run those grading jobs. They have to check periodically with the API if a grading job is available by making periodic requests.
- Send periodic heartbeats.