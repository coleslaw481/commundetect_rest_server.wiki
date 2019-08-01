The worker can be started as follows:


```bash
celery -A commundetect_rest.tasks worker -c 4  --loglevel=INFO -Q communitydetection
```

**-A** Python module containing the task code

**-c** Sets number of concurrent workers to process requests

**-Q** Sets the queue to monitor