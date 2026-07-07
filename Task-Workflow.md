# Task workflow

> 1. [Task reception](https://github.com/Aikon-platform/discover-api/wiki#task-reception)
> 2. [Task launch](https://github.com/Aikon-platform/discover-api/wiki#task-launch)
> 1. [Task completion](https://github.com/Aikon-platform/discover-api/wiki#task-completion)

## Task reception

### 1. The `/start` endpoint of a specific module receives a request

```python
@blueprint.route("start", methods=["POST"])
@shared_routes.error_wrapper
def start_<task_name>():
    experiment_id, notify_url, dataset, param = shared_routes.receive_task(request) # ⬅️ STEP 2

    return shared_routes.start_task(
        <task_fct>,
        experiment_id,
        {
            "dataset_uid": dataset.uid,
            "notify_url": notify_url,
            **param
        },
    )
```

### 2. The [`shared_routes.receive_task(request)`](https://github.com/Aikon-platform/discover-api/blob/main/app/shared/routes.py#L53) parses all the variable needed for the task to run

```python
def receive_task(
    req: Request, save_dataset: bool = True, use_crops: bool = True
) -> Tuple[str, str, Optional[Dataset], dict]:
    param = req.get_json() if req.is_json else req.form.to_dict()

    experiment_id = param.get("experiment_id", str(uuid.uuid4()))
    notify_url = param.get("notify_url", None)

    dataset = None
    documents = param.get("documents", [])
    if type(documents) is str:
        documents = json.loads(documents)

    crops = None
    if use_crops and "crops" in param:
        crops = param.get("crops", [])
        if type(crops) is str:
            crops = json.loads(crops)

    if documents:
        dataset = Dataset(documents=documents, crops=crops)
        if save_dataset:
            dataset.save()

    task_kwargs = {}
    for k in param.keys():
        if k not in ["crops", "documents", "experiment_id", "notify_url"]:
            task_kwargs[k] = param[k]

    return (
        experiment_id,
        notify_url,
        dataset,
        param.get("parameters", task_kwargs),
    )
```

> **If existing, a [Dataset](https://github.com/Aikon-platform/discover-api/blob/main/app/shared/dataset/dataset.py) containing documents and crops is created**
> 
> ```python
> class Dataset:
>     def __init__(
>         self,
>         uid: str = None,
>         path: Union[Path, str] = None,
>         documents: Optional[List[dict]] = None,
>         load: bool = False,
>         crops: Optional[List[dict]] = None,
>     ):
>         ...
> 
>         if path is None:
>             path = DATASETS_PATH / self.base_uid
>         self.path = Path(path)
> 
>         if load:
>             self.load()
>         else:
>             self.documents: Optional[List[Document]] = (
>                 [Document.from_dict(doc) for doc in documents] if documents else None
>             )
> ```
> 
> **If `Dataset` is new (indicated by `load = False`), one [`Document`](https://github.com/Aikon-platform/discover-api/blob/main/app/shared/dataset/document.py) is instantiated per each document in `Dataset.documents`**
> 
> ```python
> class Document:
>     def __init__(
>         self,
>         uid: str = None,
>         dtype: str = "zip",
>         path: Path | str = None,
>         src: Optional[str] = None,
>     ):
>         self.uid = sanitize_str(uid if uid is not None else src)
>         self.path = Path(path if path is not None else DOCUMENTS_PATH / dtype / uid)
>         self.src = src
>         self.dtype = dtype
>         self._images = []
> 
>     @classmethod
>     def from_dict(cls, doc_dict: dict) -> "Document":
>         """
>         Create a new Document from a dictionary
>         doc_dict = {
>             "type": "zip | pdf | img | url_list | iiif",
>             "src": "documents_to_be_downloaded",
>             ?"uid": "optional custom_id"
>         }
>         """
>         return Document(
>             doc_dict.get("uid", None), doc_dict["type"], src=doc_dict["src"]
>         )
> ```

## Task launch

### 1. The [`shared_routes.start_task()`](https://github.com/Aikon-platform/discover-api/blob/main/app/shared/routes.py#L136) triggers the dramatiq task and returns `tracking_id` to frontend

```python
def start_task(task_fct: Actor, experiment_id: str, task_kwargs: dict) -> dict:
    task = task_fct.send(experiment_id=experiment_id, **task_kwargs)

    return {
        "tracking_id": task.message_id,
        "experiment_id": experiment_id,
    }
```

### 2. The [dramatiq task function](https://github.com/Aikon-platform/discover-api/blob/main/app/shared/tasks.py#L90) is launched and creates an instance of the task class (inheriting from [`LoggedTask`](https://github.com/Aikon-platform/discover-api/blob/main/app/shared/tasks.py#L21)) that will really perform the treatment on the Dataset (order of additional parameters in task_kwargs doesn't really matter)

```python
@dramatiq.actor(
    time_limit=TIME_LIMIT, max_retries=0, queue_name="queue_nb", store_results=True
)
@notifying
def <task_fct>(
    experiment_id: str,
    dataset_uid: str,
    notify_url: Optional[str] = None,
    logger: TLogger = LoggerHelper,
    notifier=None,
    **task_kwargs,  # Extra parameters needed for the specific task
):
    dataset = Dataset(dataset_uid, load=True)

    task_instance = <TaskClass>(
        experiment_id=experiment_id,
        logger=logger,
        notify_url=notify_url,
        notifier=notifier,
        dataset=dataset,
        **task_kwargs,
    )
    success = task_instance.run_task()

    if success:
        # json to be dispatch to frontend with @notifying, triggering SUCCESS event
        return {doc.uid: doc.get_results_url(DEMO_NAME) for doc in dataset.documents}
    return {"error": task_instance.error_list}
```

[`@notifying` decorator](https://github.com/Aikon-platform/discover-api/blob/main/app/shared/utils/logging.py) is used by all task function: it is used to dispatch event and results to the frontend

```python
def notifying(task_func: Optional[Callable[..., Any]] = None) -> Callable[..., Any]:
    @functools.wraps(task_func)
    def wrapper(task_func: Callable[..., Any]) -> Callable[..., Any]:
        @functools.wraps(fct)
        def execute(*args, **kwargs):
            logger = JobLogger.getLogger(create=True)
            logger.info(f"Starting task {fct.__name__}")
            current_task_id = getattr(logger, "_id", None)
            notify_url = kwargs.get("notify_url", None)
            experiment_id = kwargs.get("experiment_id", None)

            def notify(event: str, **data):
                if notify_url:
                    requests.post(
                        notify_url,
                        json={
                            "event": event,
                            "tracking_id": current_task_id,
                            "experiment_id": experiment_id,
                            **json.loads(json.dumps(data, default=serializer)),
                        },
                    )

            try:
                notify("STARTED")
                result = fct(*args, **kwargs, logger=logger, notifier=notify)
                # dispatch result to frontend
                notify("SUCCESS", success=True, output=result)

                return result
            except Exception as e:
                logger.error(f"Error in task {fct.__name__}", exception=e)
                try:
                    notify("ERROR", error=traceback.format_exc(), completed=True)
                except Exception as e:
                    logger.error("Error while notifying", exception=e)

        return execute

    return wrapper if func is None else wrapper(func)
```

Parent class `LoggedTask` on the other hand, allows specific task class to access `notifier` (the `notify()` function from decorator) – as well as other attribute – in order to sends request to frontend before task completion

```python
class LoggedTask(LoggingTaskMixin):
    def __init__(
        self,
        logger: TLogger,
        experiment_id: str,
        notify_url: Optional[str] = None,
        notifier: Optional[Callable[[str, Dict[str, Any]], None]] = None,
        *args,
        **kwargs,
    ):
        super().__init__(logger, *args, **kwargs)
        self.experiment_id = experiment_id
        self.notify_url = notify_url
        self.notifier = notifier
        current_task = CurrentMessage.get_current_message()
        self.task_id = current_task.message_id
        self.error_list: List[str] = []
```

### 3. Specific Task Class `run_task()` method is called and downloads document file by calling [`document.download()`](https://github.com/Aikon-platform/discover-api/blob/main/app/shared/dataset/document.py#L251) on each `TaskClass.dataset.documents`

```python
def download(self) -> None:
    self.images_path.mkdir(parents=True, exist_ok=True)

    if self.dtype == "iiif":
        self._download_from_iiif(self.src)
    elif self.dtype == "zip":
        self._download_from_zip(self.src)
    elif self.dtype == "url_list":
        self._download_from_url_list(self.src)
    elif self.dtype == "pdf":
        self._download_from_pdf(self.src)
    elif self.dtype == "img":
        self._download_from_img(self.src)
    else:
        raise ValueError(f"Unknown document type: {self.dtype}")
```

### 4. Task Class does its thing in the `run_task` method: if intermediary results must be send to front, one can use `self.notifier("PROGRESS", output=results)`

This is useful for instance when several documents are processed in the same Dataset and one want to dispatch the result for one Document before waiting for completion

## Task completion

### 10. After Task Class `run_task()` method terminates in the `<task_fct>`, any value returned by the function is then dispatched to the frontend using `@notifying` decorator. 

Return value will be contained in the `output` key of the data: it should contain the results of the task as an URL or a list of URLs exposing result files to be downloaded. It can also contain a `dataset` key for the dataset download url

```python
success = <task_class_instance>.run_task()
if success:
    return {
        "dataset_url": dataset.get_absolute_url(),
        "annotations": <task_class_instance>.results_url,
    }
```