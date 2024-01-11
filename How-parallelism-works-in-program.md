For searching:
```
...

// Set up a thread pool with a maximum number of threads, fallback to two threads if hardware concurrency is not available or not positive
const std::size_t maxThreads = std::thread::hardware_concurrency() > 0 ? std::thread::hardware_concurrency() : 2;

// Increment the count of running tasks
++runningTasks;

// Check if the number of running tasks has reached the maximum allowed
if (runningTasks >= maxThreads) {
    // Wait for the tasks to complete
    for (auto& future : futures) {
        future.wait();
    }
    // Clear completed tasks from the vector
    futures.clear();
    // Reset the count of running tasks
    runningTasks = 0;
}

...

```
For file processing:
```
...

// Set up a thread pool with a maximum number of threads, fallback to two threads if hardware concurrency is not available or not positive
unsigned int maxThreads = std::thread::hardware_concurrency() > 0 ? std::thread::hardware_concurrency() : 2;

// Use minimum threads required as long as they do not exceed maxThreads
// The equivalent of isoFiles.size() is used on the other processes depending what they do
unsigned int numThreads = std::min(static_cast<unsigned int>(isoFiles.size()), maxThreads);

// Vector to store std::future objects for each task
std::vector<std::thread> threads;
threads.reserve(maxThreads);  // Reserve space in RAM for maxThreads threads

// Use std::async to launch asynchronous tasks
std::vector<std::future<void>> futures;
futures.reserve(numThreads);

// Launch tasks for each selected index

...

// Wait for all asynchronous tasks to complete
for (auto& future : futures) {
future.wait();
}


...

```
