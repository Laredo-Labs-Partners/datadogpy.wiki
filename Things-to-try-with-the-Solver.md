# Solver cases to try in the `datadogpy` repository

Welcome! This page contains several interesting (and not-so-interesting) cases to try with Laredo Labs' **Solver** and this repository, `datadogpy`. It is an unmodified public fork that is up-to-date with its `upstream` as of February 21, 2024.

In each of these cases, copy the included blocks in their entirety. To input them smoothly and easily into the Solver, paste them into the `Task title` input field. The Solver will automatically separate the title from the text on the clipboard and populate the `detail...` section as well. Note: when copying in a new sample task after having already executed one, you can highlight and paste the text directly in the `Task title` field without clearing the `detail...` field; the Solver will automatically clear and replace its contents.

After pasting the text, press the `Solve` button with your mouse or use the keyboard shortcuts (Mac) <kbd>⌘ command</kbd> + <kbd>return</kbd> or (PC) <kbd>control</kbd> + <kbd>enter</kbd> to start Solving.

## Direct instructions

These examples consist of short, direct instructions that the Solver is expected to follow fairly straightforwardly.

### Linter cfg update
````
Update the max line length for our linter to 160
````

### Host rewriting rule
````
Add another `api_host` rewriting rule for `us2.datadoghq.com`
````

### Remove workaround
````
Remove dogshell's special casing for OSError 3 and raise even in this case
````

### Change the default port
````
Change the default port to 8177 and update the docs
````

### Clean up test
````
Fix the threadstats tests in the places where `event2_title` is given the string "Event 1 title"
````

### Extend a test
````
Add some double-slash test cases to the URL format tests
````

### A bit of fun
````
Release the next version, with the main changes being "Bugs fixed by Laredo Labs' Solver"
````

### A small update
````
Change the permissions API version to 3
````

### Add a cmd line option
````
Add a new "verbose" command line arg to the shell
````

### A maintenance task
````
Add modern type hints to all of the resources mixins
````
Note: some cases may be missed due to us artificially limiting generation length at the service side for responsiveness.

## Real issues

These examples are taken from the [current backlog of issues](https://github.com/DataDog/datadogpy/issues) at the upstream project. We've included the issue text verbatim (every character) as filed.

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

### #731
Doesn't quite figure out how to solve the problem, but does add a credible test for the happy path described by the reporter.
````
Template variables not detected in API /api/v1/graph/embed
**Describe the bug** Template variables not detected in API /api/v1/graph/embed Using a more complete "graph_json", not detect: template_variables

Working code:

```python
graph_json = {
    "requests": [{
        "q": "avg:jvm.non_heap_memory{env:$env,service:$service}"
    },
    {
        "q": "max:jvm.non_heap_memory{env:$env,service:$service}"
    }],
    "viz": "timeseries",
    "events": []
}

graph_json = json.dumps(graph_json)

response = api.Embed.create(
    graph_json=graph_json,
    timeframe="1_hour",
    size="medium",
    legend="no"
)
```

But if a use JSON exported form, Dashboard -> Edit Widget -> JSON

like>

```json
graph_json = {
    "viz": "timeseries",
    "requests": [
        {
            "style": {
                "palette": "grey",
                "type": "dashed",
                "width": "normal"
            },
            "type": "line",
            "response_format": "timeseries",
            "queries": [
                {
                    "data_source": "metrics",
                    "name": "query1",
                    "q": "max:jvm.heap_memory{env:$env,service:$service}"
                },
                {
                    "data_source": "metrics",
                    "name": "query2",
                    "q": "min:jvm.heap_memory{env:$env,service:$service}"
                }
            ]
        },
        {
            "style": {
                "palette": "warm",
                "type": "solid",
                "width": "thin"
            },
            "type": "line",
            "response_format": "timeseries",
            "queries": [
                {
                    "data_source": "metrics",
                    "name": "query1",
                    "q": "max:jvm.heap_memory_max{env:$env,service:$service}"
                }
            ]
        },
        {
            "style": {
                "palette": "grey",
                "type": "solid",
                "width": "normal"
            },
            "type": "line",
            "response_format": "timeseries",
            "queries": [
                {
                    "data_source": "metrics",
                    "name": "query1",
                    "q": "avg:jvm.heap_memory{env:$env,service:$service}"
                }
            ]
        }
    ]
}
```

Not detect template variables ! Returns: `{'embed_id': 'XX', 'template_variables': [ ], 'html': ".........."} `

**Expected behavior** API must need 'template_variables'

**Screenshots** I get JSON from ![image](https://user-images.githubusercontent.com/515675/181020130-bc25e075-550b-49eb-b1d8-fb1efe09117c.png)

**Environment and Versions (please complete the following information):** A clear and precise description of your setup: Python 3.8 certifi==2022.6.15 charset-normalizer==2.1.0 datadog==0.44.0 idna==3.3 requests==2.28.1 urllib3==1.26.11

**Additional context** Add any other context about the problem here.


````


### #805
````
Support the standard DD_DOGSTATSD_URL environment variable
**Note:**

**Is your feature request related to a problem? Please describe.**

Currently the only way to configure a connection to a unix domain socket requires doing this in code for every application.

Some of the other Datadog dogstatsd libraries support the `DD_DOGSTATSD_URL` environment variable for setting either host/port or a unix domain socket. For example https://github.com/DataDog/dogstatsd-ruby gem does this. Also the Datadog Kubernetes operator also automatically adds the `DD_DOGSTATSD_URL` environment variable to a mounted socket into all pods.

**Describe the solution you'd like**

This library should support reading the `DD_DOGSTATSD_URL` environment variable to configure either host/port or unix domain sockets. This will allow configuration outside of code and be consistent with other dogstatsd libraries.

**Describe alternatives you've considered**

Continue setting this in code and therefore being inconsistent with other Datadog libraries.

**Additional context** Add any other context or screenshots about the feature request here.


````
The docs are right and the test is useful, but it doesn't quite actually _implement_ the change. Try this as a followup:
````
Read the `DD_DOGSTATSD_URL` environment variable and use it to override the `socket_path`
````