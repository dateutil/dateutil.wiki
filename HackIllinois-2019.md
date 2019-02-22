## Overview:

Thank you for participating in this `dateutil` sprint event. In addition to the issues on the issue tracker (which have been organized by labels), other general improvements - particularly to the documentation, build and test - would be very useful.

Two talks that might be useful, particularly for those who want to improve the documentation:

- PyGotham 2016 - Overview of dateutil library (~30m): [Video](https://www.youtube.com/watch?v=X_bCto95Imc), [Slides](https://pganssle.github.io/pygotham-2016-dateutil-talk/)
- PyBay 2017 - Deeper dive into time zones and how they work (~40m): [Video](https://www.youtube.com/watch?v=l4UCKCo9FWY), [Slides](https://pganssle.github.io/pybay-2017-timezones-talk)
- PyLondinium 2018 - Shorter version of the PyBay talk (~20m): [Video](https://youtu.be/TPrmyAZZPi0), [Slides](https://pganssle.github.io/pylondinium-2018-timezones-talk)

## Useful information
- Project board: https://github.com/dateutil/dateutil/projects/7
- [Creating a commit with multiple authors](https://help.github.com/articles/creating-a-commit-with-multiple-authors/)

## Useful labels:

- [help wanted](https://github.com/dateutil/dateutil/issues?q=is%3Aopen+is%3Aissue+label%3A%22help+wanted%22) - Issues that have been vetted and where a PR (or other solution) would be welcome.
- [good first issue](https://github.com/dateutil/dateutil/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22) - These are issues that would probably be good for a first-time open source contributor.
- [low difficulty](https://github.com/dateutil/dateutil/issues?utf8=%E2%9C%93&q=is%3Aopen+label%3Alow-difficulty+label%3A%22help+wanted%22) - These are issues where the implementation should be fairly straightforward.
- [medium difficulty](https://github.com/dateutil/dateutil/issues?utf8=%E2%9C%93&q=is%3Aopen+label%3Amedium-difficulty+label%3A%22help+wanted%22) - These are issues where the implementation is *somewhat* complex (though almost all of them can likely be accomplished in less than a day for intermediate to advanced Python users)

### Help wanted by subject:

- [tests](https://github.com/dateutil/dateutil/issues?q=is%3Aopen+label%3A%22help+wanted%22+label%3Atests) - Pertaining to the testing
- [build](https://github.com/dateutil/dateutil/issues?q=is%3Aopen+label%3A%22help+wanted%22+label%3Abuild) - Related to CI build and release
- [documentation](https://github.com/dateutil/dateutil/issues?q=is%3Aopen+label%3A%22help+wanted%22+label%3Adocumentation) - Documentation improvements
- [time zones](https://github.com/dateutil/dateutil/issues?q=is%3Aopen+label%3A%22time+zones%22+label%3A%22help+wanted%22) - tzinfo classes ([tz documentation](https://dateutil.readthedocs.io/en/latest/tz.html))
- [recurrence rules](https://github.com/dateutil/dateutil/issues?q=is%3Aopen+label%3Arrule+label%3A%22help+wanted%22) - [rrule documentation](https://dateutil.readthedocs.io/en/latest/rrule.html) - based on [RFC 5545](https://tools.ietf.org/html/rfc5545) (obsoletes [RFC 2445](https://tools.ietf.org/html/rfc2445))
- [parser](https://github.com/dateutil/dateutil/issues?q=is%3Aopen+label%3Aparser+label%3A%22help+wanted%22) - Parses datetime strings ([parser documentation](https://dateutil.readthedocs.io/en/latest/parser.html))
- [relativedelta](https://github.com/dateutil/dateutil/issues?q=is%3Aopen+label%3Arelativedelta+label%3A%22help+wanted%22) - Calendar and other "relative" offsets ([relativedelta documentation](https://dateutil.readthedocs.io/en/latest/relativedelta.html))
## Highlighted issues
These are some important issues that I would very much like in the next release. They are all medium or medium-high difficulty.

### Uncompleted PRs
1. [Adding no-zoneinfo build options](https://github.com/dateutil/dateutil/pull/613). This is basically already done and needs some additional testing. This is a medium-high difficulty item.
2. [Implementation of the `skip` option in rrule](https://github.com/dateutil/dateutil/pull/522). This is very important and very nearly done.

### Build and documentation improvements
1. [Start testing against pypy on Windows](https://github.com/dateutil/dateutil/issues/451) - again, medium high difficulty.

## General (no issue) improvements
We also welcome other general improvements for which there is no specific issue. The biggest "unstructured" improvements to be made are around test coverage and documentation.

### Test coverage
The easiest thing to do to improve the testing is [getting coverage to 100% (#521)](https://github.com/dateutil/dateutil/issues/521). This can be done by navigating through the [codecov coverage report](https://codecov.io/gh/dateutil/dateutil/tree/master/dateutil) and finding lines untouched by the current test suite.

We could also use:

1. More [hypothesis](https://github.com/HypothesisWorks/hypothesis) tests, see for example [the existing property tests](https://github.com/dateutil/dateutil/tree/master/dateutil/test/property). One thing that would be amenable to hypothesis testing would be testing that `rrulestr(str(rrule))` works for any given `rrule`, see, for example, [this helper in the rrule test suite](https://github.com/dateutil/dateutil/blob/8cb0e19202be77be9e8ebeaafdd347485e2971cf/dateutil/test/test_rrule.py#L24); note that that helper only works well for finite rrules.
2. Converting `unittest`-style tests over to using `pytest`. See for example [this PR](https://github.com/dateutil/dateutil/pull/735), or [this more ambitious one that also parametrizes some tests](https://github.com/dateutil/dateutil/pull/727).

### Documentation
In general, the documentation's organization needs to seriously improved. Some possible workflows for general documentation improvements:

1. Navigate to [the documentation](https://dateutil.readthedocs.io/en/latest/) and try to get a sense for what the module does, what it is capable of and how it works. If you are confused or find it hard to navigate, take note of this and see if it can be improved.

2. View either my [PyGotham](https://www.youtube.com/watch?v=X_bCto95Imc) ([slides](https://pganssle.github.io/pygotham-2016-dateutil-talk/)) or [PyBay](https://www.youtube.com/watch?v=l4UCKCo9FWY) ([slides](https://pganssle.github.io/pybay-2017-timezones-talk)) talks and try to read the relevant sections of the documentation. If the documentation does not give you the same understanding as the talks, note how it might be improved.

3. Work through one or more of the [documentation exercises](https://dateutil.readthedocs.io/en/latest/exercises/index.html), using only the dateutil documentation to guide you, and see where it falls short.

4. Go through the `__all__` attribute in each of the modules and check it against the documentation. There are some completely undocumented classes and functions.

## Useful links:

- [Github](https://github.com/dateutil/dateutil)
- [Documentation](https://dateutil.readthedocs.io/en/latest/)
- [Project board](https://github.com/dateutil/dateutil/projects/5)
- [Gitter](https://gitter.im/dateutil/dateutil)