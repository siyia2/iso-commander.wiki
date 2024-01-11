```For searches it works like this:```

```Set up a thread pool with a maximum number of threads, fallback to two threads if hardware concurrency is not available or not positive```
```const std::size_t maxThreads = std::thread::hardware_concurrency() > 0 ? std::thread::hardware_concurrency() : 2; ````

```...```

````++runningTasks;````

        ````Check if the number of running tasks has reached the maximum allowed````
        ````if (runningTasks >= maxThreads) {````
            ````// Wait for the tasks to complete````
            ````for (auto& future : futures) {````
                ````future.wait();````
            ````}````
            ````// Clear completed tasks from the vector````
            ````futures.clear();````
            ````runningTasks = 0;  // Reset the count of running tasks````
        ````}````
````...````
```````

For file processing it works like this:


...

`Detect and use the minimum of available threads and ISOs to ensure efficient parallelism; fallback is 2 threads
    unsigned int maxThreads = std::thread::hardware_concurrency() > 0 ? std::thread::hardware_concurrency() : 2;
    unsigned int numThreads = std::min(static_cast<unsigned int>(isoFiles.size()), maxThreads);

std::vector<std::thread> threads; // Vector to store std::future objects for each task
    threads.reserve(maxThreads);  // Reserve space for maxThreads threads

Use std::async to launch asynchronous tasks
            std::vector<std::future<void>> futures;
            futures.reserve(numThreads);

....
`