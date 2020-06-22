# Database 2 - Concurrency Control
> ***Scheduler*** --> regulates the timing of individual steps of different transactions.

> ***Concurrency Control*** --> assuring that transactions preserve consistency when executing simultaneously.

![enter image description here](https://lh3.googleusercontent.com/J1kvCAk_eiR4g_m7jVWHzfgvKpgleFd1trzEB8ygGDiuS02rF85pjnAUK3hRA9UXoObxjLXU8LFD)

- In most situations, the ***scheduler*** will execute the reads and writes directly, first calling calling on the ***buffer manager*** if the desired element is not in a buffer.
- However, it is not safe for the request to be executed immediately.
- The scheduler must delay the request; in some concurrency-control techniques, the scheduler may even **abort the transaction** that issued the request.