# Dataset

1. Reception of a new task
The /start endpoint of a specific module receives a request

6. API payload is parsed with `receive_task()` that returns `experiment_id`, `notify_url`, `dataset`, and additional task kwargs
7. API Dramatiq task is triggered using `shared_routes.start_task(<dramatiq_task_fct>, <experiment_id>, <task_kwargs>)task_kwargs` needs to contains the `notify_url` (needed for the LoggedTask class), and other keyword parameters to be passed to the TaskClass called within the `<dramatiq_task_fct>`, like `dataset_uid`. Order of parameters in task_kwargs doesnt really matter.
8. API `<dramatiq_task_fct>` decorator `@notifying` pass to the parent `LoggedTask` of `TaskClass` the required parameters that are `logger` (a logger instance), `experiment_id` ([[treatment.id](http://treatment.id/)](http://treatment.id/) in the front), `notifier` (a function that can be called to send event or results to frontend)
9. API `TaskClass` does its thing in the `run_task` method, if intermediary results must be send to front, one can use `self.notifier("PROGRESS", output=results)`
10. API `TaskClass.run_task()` terminates in the `<dramatiq_task_fct>`: any value returned by the `<dramatiq_task_fct>` is then dispatched to the frontend by @notifying decorator, results are stored in the `output` key of the data as an URL or a list of URLs exposing the result file
