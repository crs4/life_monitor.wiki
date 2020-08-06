
# Life Monitor

For scientific workflows, the “collapse” over time of the software and services
on which they depend for correct operation over time is destructive to their
reusability and to the reproducibility of work for which they were used; in this
case, "collapse" can be a change in API that is not backwards compatible, a
regression in a tool whose version was not pinned, a change in URL of an
external resources, etc.

Life Monitor aims to facilitate the periodic execution, monitoring and sharing
of tests for workflows, ensuring that software collapse under the workflows is
detected and communicated to the workflow authors, in the hope it will be
solved thus extending the useful life of the workflow.


## Planned features

* Provide a central aggregation point for your workflow test statuses and outputs
  from various testing bots (e.g., TravisCI, GitHub Actions, your own
  Jenkins instance, etc.).
* Integrated Jenkins-based workflow test execution service (for
  [EOSC-Life](https://www.eosc-life.eu/) participants).
* Facilitate periodic automated execution of tests for Galaxy, Nextflow and CWL
  workflows.
* REST API

## Status

Life Monitor is still in early development.  We expect the first version
including the ability to monitor tests running on Jenkins and TravisCI services
to be available by Oct. 2020.


## Workflow-RO-Crate Test specifications

Life Monitor does not impose specific test definition mechanisms, but instead uses
existing testing frameworks (e.g., [Galaxy
Planemo](https://planemo.readthedocs.io)).

However, the Life Monitor team is collaborating at the extension of the
[Workflow-RO-Crate
specification](https://github.com/workflowhub-eu/about/wiki/Workflow-RO-Crate)
to include workflow tests.

Here is a the current [[draft specification|Test-Metadata-Draft-Spec]].


