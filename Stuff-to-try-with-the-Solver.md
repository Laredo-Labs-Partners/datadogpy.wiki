# Solver cases to try in the `datadogpy` repository

Welcome! This page contains several interesting (and not-so-interesting) cases to try with Laredo Labs' **Solver** and this repository, `datadogpy`. It is an unmodified public fork that is up-to-date with its `upstream` as of February 21, 2024.

In each of these cases, copy the included blocks in their entirety. To input them smoothly and easily into the Solver, paste them into the `Task title` input field. The Solver will automatically separate the title from the text on the clipboard and populate the `detail...` section as well.

After pasting the text, press the `Solve` button with your mouse or use the keyboard shortcuts (Mac) <kbd>⌘ command</kbd> + <kbd>return</kbd> or (PC) <kbd>control</kbd> + <kbd>enter</kbd> to start Solving.

## Direct instructions

These examples consist of short, direct instructions that the Solver is expected to follow fairly straightforwardly.


## Real issues

These examples are taken from the [current backlog of issues](https://github.com/DataDog/datadogpy/issues) at the upstream project.

### #693

````
Metric.send() docstring should mention POSIX seconds timestamp
**Describe the bug** In [`datadog.api.metrics.Metric.send`](https://github.com/DataDog/datadogpy/blob/v0.42.0/datadog/api/metrics.py#L69-L85), the docstring says the `points` parameter should be

> a (timestamp, value) pair or list of (timestamp, value) pairs"
> ...
> api.Metric.send(metric='my.series', points=[(now, 15), (future_10s, 16)])

Consider adding the sentence I've bolded below from [`datadog-api-client-python`](https://datadoghq.dev/datadog-api-client-python/v1/Series/) in the docstring, to dispel any ambiguity about the supported timestamp formats:

> Points relating to a metric. All points must be tuples with timestamp and a scalar value (cannot be a string). **Timestamps should be in POSIX time in seconds, and cannot be more than ten minutes in the future or more than one hour in the past**.


````

And try as a followup:
````
Remove the excess indentation from the added lines
````

### #752
````
add IPv6 support for statsd hostnames
When DD_AGENT_HOST is set to an IPv6 address, like 3b12:fb33:0:10::f262, statsd doesn't work, and a warning message shows in logs: `WARNING:datadog.dogstatsd:Error submitting packet: [Errno -9] Address family for hostname not supported, dropping the packet and closing the socket`.


````

### #770
````
Add support for timing functions using histograms like the timed and distributed decorators
I would like a new histogrammed context manager as a part of dogstatsd, similar to the timed and distributed decorators.

I wanted it so much, in fact I added it myself in this PR:

#769

````

Note that in this case, the submitter opened a PR on their own. However, the Solver does **not** currently have the ability to follow that link and "cheat" by reading the ground truth answer (but you can!).

