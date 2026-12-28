# Vision

I've tried the popular Python queueing systems, and I keep wanting something in
between. Celery supports many backends and is extremely configurable, but it
takes real time to set up and tune. RQ drops into a project in minutes, but it
only works with Redis. Meanwhile, Amazon SQS is fast, cheap to run, and needs no
setup beyond an AWS account.

SimpleQ is the queue I've always wanted: as simple as RQ, running only on SQS,
and built to be stable, fast, and cost effective. Cost shapes the design. Every
SQS request costs money, so SimpleQ asks for the largest batch SQS allows and
waits as long as it can for messages instead of polling constantly.

The code on `master` is small on purpose. A `Queue` wraps an SQS queue, a `Job`
wraps a function and its arguments, and a `Worker` pulls jobs and runs them. It
targets Python 2.7 and PyPy, and it is still in development.

The next step is v2, which is planned in `PLAN.md` and `ROADMAP.md` but not on
`master` yet. It moves to Python 3.10+ with native async, typed tasks, and
direct support for SQS features such as FIFO queues and dead letter queues. The
idea stays the same: use what SQS offers instead of hiding it behind a generic
broker layer.

SimpleQ is for teams already on AWS, and it stays focused by leaving things out:

- **Other brokers.** SQS only.
- **Other clouds and on-premise deployments.** AWS only.
- **Complex workflow orchestration.** Use AWS Step Functions.
- **Real-time streaming.** SQS isn't built for it.
- **Matching every Celery feature.** SimpleQ competes on focus, not breadth.
