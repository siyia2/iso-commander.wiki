// Set up a thread pool with a maximum number of threads, fallback to two threads if hardware concurrency is not available or not positive
const std::size_t maxThreads = std::thread::hardware_concurrency() > 0 ? std::thread::hardware_concurrency() : 2;

// ...

++runningTasks;

// Check if the number of running tasks has reached the maximum allowed
if (runningTasks >= maxThreads) {
    // Wait for the tasks to complete
    for (auto& future : futures) {
        future.wait();
    }
    
    // Clear completed tasks from the vector
    futures.clear();
    runningTasks = 0;  // Reset the count of running tasks
}

// ...
