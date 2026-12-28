# Decisions

- **November 25, 2013 -- Run only on Amazon SQS.** SQS is fast, cheap to host, and needs no setup beyond an AWS account. Supporting one backend keeps configuration small and lets the code optimize for SQS directly.
- **November 25, 2013 -- Use the largest batches and longest waits by default.** `Queue` requests 10 messages at a time and waits up to 20 seconds for them. Fewer requests to SQS means a smaller bill.
- **November 25, 2013 -- Create queues on first use.** `Queue` looks up the SQS queue by name and creates it if it doesn't exist, so there is no separate setup step. It connects to `us-east-1` unless you pass your own connection.
- **November 26, 2013 -- Split the library into `Queue`, `Job`, and `Worker`.** A `Job` holds one unit of work, so the queue only stores and fetches jobs and the worker only runs them.
- **November 26, 2013 -- Store jobs as pickled Python objects.** One SQS message carries the function reference and its arguments together. The v2 plan replaces this default with JSON.
- **July 6, 2014 -- Rename the project from `sqsq` to `simpleq`.** The commits don't record a reason.
- **July 6, 2014 -- Test on Python 2.7 and PyPy only.** Travis CI dropped Python 2.6, 3.2, and 3.3. The commit doesn't record a reason, but the code uses syntax that Python 3 rejects.
- **July 13, 2014 -- Make `num_jobs` a method, not a property.** It calls the SQS API, and a property would hide that.
- **July 13, 2014 -- Remove gevent and run jobs one at a time.** Workers had used gevent since November 27, 2013 to speed up IO-heavy jobs. The commits don't record why it was removed. `Worker` still accepts `concurrency`, but nothing uses it.
- **May 18, 2015 -- Sleep between polling rounds.** Workers used to loop constantly when the queues were empty. They now wait 5 seconds by default, and `wait_seconds` changes that.
- **March 1, 2026 -- Plan v2 as an async-first library on Python 3.10+.** The plan replaces `boto` with `boto3` and `aioboto3`, and calls for native async instead of the middleware approach other queues use. None of this is on `master` yet.
- **March 1, 2026 -- Keep v2 on SQS and AWS only.** The plan is to use SQS features such as FIFO queues, deduplication, and dead letter queues directly, which a generic broker layer tends to hide. Complex workflows are left to AWS Step Functions.
- **March 1, 2026 -- Make JSON the default job format in v2.** JSON is safer than pickle and works across languages. CloudPickle stays available as an explicit opt-in for complex objects.
- **March 1, 2026 -- Set the v2 development standards in `AGENTS.md`.** Tests come first, coverage stays at 90% or higher, `mypy` runs in strict mode, and `ruff` handles linting and formatting. `uv` manages dependencies because it is faster than pip and resolves them better. GitHub Actions is the planned CI, but no workflows are on `master` yet.
