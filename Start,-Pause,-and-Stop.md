## Workflow Control

A workflow can be started and then paused or stopped. The following commands can be set as {cmd} - pause, ready or stop. A paused workflow can continue by calling the workflowControl endpoint with {cmd} set to "ready". These are the applicable API calls:

## API                   
| Route                                                                     | Method | Description |
| :------------------------------------------------------------------------ | -- | ----- |
| `start/{workflowName}/{instanceId?}?globalKey={globalKey}&loop={loop}`      | `GET,POST` | Start the running of a workflow instance |
| `globalControl/{cmd}/{globalKey}`         | `GET`      | Pause, stop or continue all workflow steps with the same global key set |
| `workflowControl/{cmd}/{workflowName}/{workflowVersion}` | `GET` | Pause, stop or continue one specific workflow |

* `{workflowName}` : The name of the workflow.
* `{instanceId?}` : The string id of the workflow orchestration. This can be set, or else left blank, and Microflow will create and create and return an instance guid.
* `{globalKey}` : Workflows can be chained together by calling other workflows. A global guid can be set to tie all these workflows together, and then also be used to start, stop and pause by the global guid.
* `{cmd}` : Pause, ready or stop.
* `{workflowVersion}` : The version of the workflow.

## Relevant Step Properties
- **WorkflowName** `string` : The name that uniquely identifies workflow with the version.
- **WorkflowVersion** `string` : The version of the workflow.