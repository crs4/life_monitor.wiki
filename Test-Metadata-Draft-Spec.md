# Test Metadata Draft Specification

The Life Monitor (LM) service is being developed to serve as a testing platform for workflows registered in the [WorkflowHub](https://about.workflowhub.eu) (WFHub). The [Workflow RO-Crate spec](https://github.com/workflowhub-eu/about/blob/master/Workflow-RO-Crate.md) allows for an optional `test` subdirectory to hold tests. This document (currently an early draft) describes how to structure the metadata within the `test` directory so that it can be consumed by the LM.

## File and directory layout

If present in the RO-Crate, the `test` directory must contain a file named as follows:

`test-metadata.jsonld`

## Test specification example

The supported use cases are:

1. Workflow registered on WFHub as a link to an external repository (e.g., GitHub), tested externally. In this case, the workflow is already being tested on an external service (e.g., an external Jenkins instance), and LM acts as an intermediary to collect and report test results.
1. Workflow uploaded to WFHub, tested internally (e.g, a test project is run on a Jenkins instance managed by LM).

### Example use case 1: external repository, external test service

```json
{
    "tmpformat": "ro/workflow/test-metadata/0.1",
    "@id": "test-metadata.jsonld",
    "test": [
	{
  	    "name": "dtests",
  	    "instance": [
    		{
      		    "name": "dtests",
      		    "service": {
        		"type": "jenkins",
        		"url": "http://172.30.10.90:8080/",
			"resource": "job/dtests/"
      		    }
    		}
  	    ],
  	    "specification": {}
	}
    ]
}
```

### Example use case 2a: workflow on WFHub, internal test service

Example for a case where the test is defined.

With embedded specification (`payload`):

```json
{
    "tmpformat": "ro/workflow/test-metadata/0.1",
    "@id": "test-metadata.jsonld",
    "test": [
	{
  	    "name": "dtests",
  	    "instance": [
  	    ],
  	    "specification": {
		"test_engine": {
		    "type": "planemo",
		    "version": ">1",
		},
		"payload": {
		    "content": "- doc: my test\n  job: my_job.yml\n  outputs:\n	out1:\n  	path: test-data/exp1.txt\n	out2:\n  	path: test-data/exp2.txt\n",
		    "encoding": "none"
		}
            }
	}
    ]
}
```

With reference to specification on another file (`path`):

```json
{
    "tmpformat": "ro/workflow/test-metadata/0.1",
    "@id": "test-metadata.jsonld",
    "test": [
	{
  	    "name": "dtests",
  	    "instance": [
  	    ],
  	    "specification": {
		"test_engine": {
		    "type": "planemo",
		    "version": ">1",
		},
		"path": "path relative to the directory containing this file"
            }
	}
    ]
}
```

### Example use case 2b: workflow on WFHub, internal test service

Example specification for a case where the test is defined and also a test service (e.g., Jenkins) where that test runs and can be monitored.

With embedded specification (`payload`):

```json
{
    "tmpformat": "ro/workflow/test-metadata/0.1",
    "@id": "test-metadata.jsonld",
    "test": [
	{
  	    "name": "dtests",
  	    "instance": [
    		{
      		    "name": "dtests",
      		    "service": {
        		"type": "jenkins",
        		"url": "http://172.30.10.90:8080/",
			"resource": "job/dtests/"
      		    }
    		}
  	    ],
  	    "specification": {
		"test_engine": {
		    "type": "planemo",
		    "version": ">1",
		},
		"payload": {
		    "content": "- doc: my test\n  job: my_job.yml\n  outputs:\n	out1:\n  	path: test-data/exp1.txt\n	out2:\n  	path: test-data/exp2.txt\n",
		    "encoding": "none"
		}
            }
	}
    ]
}
```

With reference to specification on another file (`path`):

```json
{
    "tmpformat": "ro/workflow/test-metadata/0.1",
    "@id": "test-metadata.jsonld",
    "test": [
	{
  	    "name": "dtests",
  	    "instance": [
    		{
      		    "name": "dtests",
      		    "service": {
        		"type": "jenkins",
        		"url": "http://172.30.10.90:8080/",
			"resource": "job/dtests/"
      		    }
    		}
  	    ],
  	    "specification": {
		"test_engine": {
		    "type": "planemo",
		    "version": ">1",
		},
		"path": "path relative to the directory containing this file"
            }
	}
    ]
}

```