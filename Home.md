Goal is to play with this and create a job processing framework.

**job**: single item of work

**saga**: set of jobs, processed sequentially

**handler**: registered set of code for processing a single job

Allow for producer to schedule / request a job.
Allow for handler to register to fulfill jobs.
Allow for handler to return result (good, failed, try again later) + downstream jobs (part of *saga*)

Controller spin up multiple child processors with 1 or more handlers per process.
Provide API to allow for external to specify processor configuration.

Support beanstalkd as a queue, but play with other implementations.

Choose between each child connecting to queue, vs master connecting to queue and delegating to the child.

Allow for realtime API request to process job, rather than queue.

Add a health check concept