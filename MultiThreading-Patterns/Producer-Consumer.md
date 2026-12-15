# Producer Consumer Pattern

This is used when trying to manage threads from a producer and a consumer. Imagine there is a chef and worktop and wiater, the chef prepares food puts it on the counter and then the waiter takes the food from the counter. Both the chef and waiter work independantly. Chef is the producers, counter top is the queue and waiter is the consumer. 
Question arises on how to control the management of data in the datastructure 


```cpp

#include <iostream>
#include <thread>
#include <queue>
#include <mutex>
#include <condition_variable>

std::queue<int> buffer;

std::mutex mtx;
std::condition_variable cv;

const int BUFFER_SIZE = 5;
bool finished = false;

// Producer
void producer()
{
    for (int i = 1; i <= 10; i++)
    {
        std::unique_lock<std::mutex> lock(mtx);

        // Wait until buffer has space
        cv.wait(lock, [] {
            return buffer.size() < BUFFER_SIZE;
        });

        buffer.push(i);

        std::cout << "Produced: " << i << std::endl;

        lock.unlock();

        // Notify consumer
        cv.notify_all();
    }

    {
        std::lock_guard<std::mutex> lock(mtx);
        finished = true;
    }

    cv.notify_all();
}

// Consumer
void consumer()
{
    while (true)
    {
        std::unique_lock<std::mutex> lock(mtx);

        // Wait until data is available or producer finishes
        cv.wait(lock, [] {
            return !buffer.empty() || finished;
        });

        if (buffer.empty() && finished)
            break;

        int value = buffer.front();
        buffer.pop();

        std::cout << "Consumed: " << value << std::endl;

        lock.unlock();

        // Notify producer that space is available
        cv.notify_all();
    }
}

int main()
{
    std::thread p(producer);
    std::thread c(consumer);

    p.join();
    c.join();

    return 0;
}

```

Here the global mutex mtx is shared between the threads and .join() is a syncrhonious technique to allow thread to exectute before carrying on in the main function.