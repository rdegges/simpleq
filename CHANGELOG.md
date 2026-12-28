# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

SimpleQ has no tagged releases yet. `setup.py` has said `0.0.1` since 2013, but
that version was never tagged, so everything on `master` is listed as unreleased.

## [Unreleased]

### Added

- `Queue`, which wraps an Amazon SQS queue and creates it on first use. It can
  add, remove, count, and iterate over jobs, and delete the queue.
- Batched long polling: up to 10 messages per request, waiting up to 20 seconds.
- `Job`, which wraps a function and its arguments, runs it, and records the
  result, run time, or exception.
- `Worker`, which runs jobs from one or more queues. Burst mode
  (`work(burst=True)`) exits once the queues are empty.
- Support for Python 2.7 and PyPy.
- Planning documents for v2 (`PLAN.md`, `ROADMAP.md`, and
  `COMPETITIVE_ANALYSIS.md`) and a development guide (`AGENTS.md`). The v2 code
  is not on `master` yet.

### Changed

- Renamed the project and package from `sqsq` to `simpleq`.
- `Queue.jobs` is now a generator that runs until the queue is empty.
- `Job.from_message` builds a new SQS message instead of keeping the one it
  received.

### Removed

- gevent. Workers now run jobs one at a time, and `Worker`'s `concurrency`
  argument has no effect.

### Fixed

- Workers sleep between polling rounds (5 seconds by default, set with
  `wait_seconds`) instead of looping constantly.

### Security

- Raised the pinned `boto` to 2.39.0 and `py` to 1.10.0 in `requirements.txt` to
  fix two vulnerabilities reported by Snyk.

[Unreleased]: https://github.com/rdegges/simpleq/commits/master
