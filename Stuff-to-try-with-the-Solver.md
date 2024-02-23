# Solver cases to try in the `datadogpy` repository

Welcome! This page contains several interesting (and not-so-interesting) cases to try with Laredo Labs' **Solver** and this repository, `datadogpy`. It is an unmodified public fork that is up-to-date with its `upstream` as of February 21, 2024.

In each of these cases, copy the included blocks in their entirety. To input them smoothly and easily into the Solver, paste them into the `Task title` input field. The Solver will automatically separate the title from the text on the clipboard and populate the `detail...` section as well.

After pasting the text, press the `Solve` button with your mouse or use the keyboard shortcuts (Mac) <kbd>⌘ command</kbd> + <kbd>return</kbd> or (PC) <kbd>control</kbd> + <kbd>enter</kbd> to start Solving.

## Direct instructions

These examples consist of short, direct instructions that the Solver is expected to follow fairly straightforwardly. We've included the issue text verbatim (every character) as filed.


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
Note that in this case, the submitter opened a PR on their own. However, the Solver does **not** currently have the ability to follow that link and "cheat" by reading the ground truth answer (but you can!).
````
Add support for timing functions using histograms like the timed and distributed decorators
I would like a new histogrammed context manager as a part of dogstatsd, similar to the timed and distributed decorators.

I wanted it so much, in fact I added it myself in this PR:

#769

````
Note that in this case, the submitter opened a PR on their own. However, the Solver does **not** currently have the ability to follow that link and "cheat" by reading the ground truth answer (but you can!).

### #771
````
dogshell and dogwrap dont support ddgov and ap1 sites
**Is your feature request related to a problem? Please describe.**

dogwrap and dogshell cli tools validate api_host and region arguments from a list of regions. today they only accept us, eu, us3, and us5. its not possible to specify us-fed1 or ap1 via the --site or --api_host arguments. It does appear to work though if you set api_host in dogrc though.

**Describe the solution you'd like** It should be possible to specific AP1 or US-FED1 as targets for event/metric submission when using dogshell and dogwrap.

**Describe alternatives you've considered** It does appear to work though if you set api_host in dogrc though.


````

### #778
````
Allow disabling statsd export via constructor arg
**Is your feature request related to a problem? Please describe.**

During development (and sometimes in production) we want to disable the statsd metrics _export_. The docs state:

> In development, you can disable any statsd metric collection using `DD_DOGSTATSD_DISABLE=True` (or any not-empty value).

Two problems:

* It's not possible to disable the `DogStatsd` via constructor
* The docs are not right, code actually checks the value against a set of `{"True", "true", "yes", "1"}` values (so not _any_ not-empty value)

**Describe the solution you'd like**

* Support `disable_export` (or with better name) in constructor
* Fix the docs

**Describe alternatives you've considered**

Could use a dummy statsd client that implements the `DogStatsd` API. But I'd rather just disable the export, so the logic gets covered.

Or, it might would be useful if the client did log/console output, instead of completely disabling the export.

**Additional context**

n/a

````

### #797
````
Type statsd.timed
**Note:** If you have a feature request, you should [contact support](https://docs.datadoghq.com/help/) so the request can be properly tracked.

**Is your feature request related to a problem? Please describe.** `@statsd.timed` decorator is missing type hints, which results in a decorated function losing all of its type information.

https://github.com/DataDog/datadogpy/blob/master/datadog/dogstatsd/base.py#L801

**Describe the solution you'd like** `@statsd.timed` decorator provides proper type hints, which correctly preserver the decorated function argument types.

**Describe alternatives you've considered** N/A

**Additional context** N/A


````


### #800
This doesn't diagnose the underlying issue, but it's a fine workaround.
````
urllib3 2.0+ breaks tests?
with vcrpy 5 i think the tests break.
````

### #806
````
Report traceback error for http_client errors
**Is your feature request related to a problem? Please describe.** There is currently a hardcoded error message "Datadog API client was unable to resolve a HTTP client..." that reports when there is any issues with the request library within resolve_http_client():

datadogpy/datadog/api/http_client.py
Lines 193 to 194 in ff9f020
```
raise ImportError( 
     u"Datadog API client was unable to resolve a HTTP client. " u" Please install `requests` library."
```

**Describe the solution you'd like** It would be helpful to instead provide the specific traceback error that caused the library to fail.

**Describe alternatives you've considered** Traceback errors can be still be obtained, but the generic error is what will be first encountered.


````
Then, try this more direct followup after the Solver doesn't quite fix what was reported.
````
Include traceback information in the error as requested.
````