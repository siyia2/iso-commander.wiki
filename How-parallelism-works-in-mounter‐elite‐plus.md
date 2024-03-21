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

// A simple thread pool for ISO mount-unmount-deletion
class ThreadPool {
public:
    ThreadPool(size_t numThreads) : stop(false) {
        for (size_t i = 0; i < numThreads; ++i)
            workers.emplace_back([this] {
                while (true) {
                    std::function<void()> task;
                    {
                        std::unique_lock<std::mutex> lock(queueMutex);
                        condition.wait(lock, [this] { return stop || !tasks.empty(); });
                        if (stop && tasks.empty())
                            return;
                        task = std::move(tasks.front());
                        tasks.pop();
                    }
                    task();
                }
            });
    }

    template <class F, class... Args>
    auto enqueue(F&& f, Args&&... args) -> std::future<decltype(f(args...))> {
        using return_type = decltype(f(args...));
        auto task = std::make_shared<std::packaged_task<return_type()>>(
            std::bind(std::forward<F>(f), std::forward<Args>(args)...)
        );
        std::future<return_type> res = task->get_future();
        {
            std::unique_lock<std::mutex> lock(queueMutex);
            // don't allow enqueueing after stopping the pool
            if (stop)
                throw std::runtime_error("enqueue on stopped ThreadPool");
            tasks.emplace([task]() { (*task)(); });
        }
        condition.notify_one();
        return res;
    }

    ~ThreadPool() {
        {
            std::unique_lock<std::mutex> lock(queueMutex);
            stop = true;
        }
        condition.notify_all();
        for (std::thread& worker : workers)
            worker.join();
    }

private:
    // need to keep track of threads so we can join them
    std::vector<std::thread> workers;
    // the task queue
    std::queue<std::function<void()>> tasks;
    // synchronization
    std::mutex queueMutex;
    std::condition_variable condition;
    bool stop;
};

// Get maximum number of threads, fallback to two threads if hardware concurrency is not available or not positive
unsigned int maxThreads = std::thread::hardware_concurrency() > 0 ? std::thread::hardware_concurrency() : 2;

// Limit max concurrent spawned threads to maxThreads and reuse them until all tasks are completed
ThreadPool pool(maxThreads);

// The equivalent of isoFiles.size() is used on the other processes depending what they do
unsigned int numThreads = std::min(static_cast<unsigned int>(isoFiles.size()), maxThreads);

// Vector to store std::future objects for each task
std::vector<std::thread> threads;
threads.reserve(maxThreads);  // Reserve space in RAM for maxThreads threads

// Use std::async to launch asynchronous tasks
std::vector<std::future<void>> futures;
futures.reserve(numThreads);

// Launch tasks asynchronously and enqueue them into the thread-pool

... 

// Wait for all asynchronous tasks to complete
for (auto& future : futures) {
future.wait();
}


...

```
