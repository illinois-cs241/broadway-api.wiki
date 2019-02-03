## Terminology
### Grading Stage
A Grading stage consists of a Docker image and zero or more environment variables, some of which might consist of templates. For example, you can have an image named `autograder` and template that with an environment variable `STUDENT_ID` which specifies which student to run the autograder for.

JSON specification:
```
{
    'image': <image name>,                                      REQUIRED
    'env': { <env var name>: <$env var name/value>, ... },      OPTIONAL
    'entrypoint': [command, args...],                           OPTIONAL
    'networking': true / false                                  OPTIONAL
    'hostname': <hostname for the container>                    OPTIONAL
    'timeout': <timeout for the container in seconds>           OPTIONAL
    'capabilities': [<"SYS_ADMIN" or "NET_ADMIN">, ...]         OPTIONAL                    
}
```

### Grading Pipeline
Consists of one or more grading stages which are run sequentially (as per the order specified in the array).
JSON specification:
```
'<pipeline name>': [pipeline stage 1, ...]
```

### Grading Job
An instance of a grading pipeline is a grading job. For example, you can specify one grading pipeline to grade a student. There will be many instances of this pipeline based on the number of students you specify.

### Grading Run
Usually represents the grading of a single assignment. Consists of the following:
* **Pre-processing grading job**: This is optional. Has access to the grading run roster. This is executed before any student grading job is scheduled. Student jobs are only scheduled if this succeeds. If not defined, student jobs are scheduled right away.
* **Student grading jobs**: Consists of many grading jobs which will be executed simultaneously across many graders. Ideally each job grades one student. The grading run is unaffected by the failure of any of these jobs (since student's code might break things, timeout the containers, etc).
* **Post-processing grading job**: This is optional. Has access to the grading run roster. This is executed after all student jobs have finished.

The entire grading job is aborted if a stage fails (container timeout or non-zero exit code). In case of failure, subsequent stages in the pipeline sequence are not executed and the grading job itself fails.

## Config File (JSON)
We can define a grading run entirely through this one config file in JSON format. [Example](utils/grading_run.json)

### Grading Run Config
```
{
    'students':                 [ { <env var name>: <value>, ...}, ... ],   REQUIRED
    'student_pipeline':         [pipeline stage 1, ...],                    REQUIRED
    'pre_processing_pipeline':  [pipeline stage 1, ...]                     OPTIONAL
    'post_processing_pipeline': [pipeline stage 1, ...],                    OPTIONAL
    'env': {  <env var name>: <value>, ...  },                              OPTIONAL
}
```
**Notes**
* `students` - This field contains a list of dictionaries. Each dictionary contains environment variables which probably describe template arguments for that student job. Those environment variables are private to the respective student grading job. This is a good place to put student job specific templates, like `NET_ID`, etc.  Number of student jobs = the length of this list. This is also acts as the grading run roster (since it contains all NetIDs or any form of student ID).
* `env` - This field contains a dictionary of environment variables. These will be *global*, i.e. they will be available to all grading jobs (including pre and post processing jobs). This is a good place to add templates like `DUE_DATE`, `ASSIGNMENT_ID`, etc.
* `pipeline` - Pipeline above is just a list of one or more pipeline stages (their JSON representation is described below).

**Notes**
The following settings are configurable for the containers
* `image` - This image should be public on Docker Hub. It would be impractical to build them manually on every grading machine as these will keep changing as we scale up or as machines break.
* `env` - This field contains a dictionary of environment variables. These are private to that specific pipeline stage. This is a good place to specify stage specific environment variables.
* `entry_point` - Sets the command and parameters that will be executed first when a container is run. No commands are run if not specified.
* `enable_networking` - Completely disables the networking stack on a container if set to false. Defaults to false if not specified. Good security feature when running student's code.
* `host_name` - Gives the flexibility to specify hostname of the container running the stage. Helpful in case any grading step (like compilation) is dependent on the hostname. Possible security feature.
* `timeout` - The default timeout is **30 seconds**. The grading job fails if any stage times out.
