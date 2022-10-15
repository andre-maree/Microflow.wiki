## Relevant Step Properties
Step properties related to Http Callout:

- **CalloutUrl**: This is the HTTP endpoint URL to call out to. This can be used as a call to a micro-service.
- **IsHttpGet**: True or false to indicate HTTP POST or GET.
- **CalloutTimeoutSeconds**: How long it will take for the call to wait before it times out.
- **StopOnCalloutFailure**: If this is set to true then the workflow will stop executing when a callout timeout or other error occurs.
- **SubStepsToRunForCalloutFailure**: This can be set to run a specific list of of steps when a callout failure occurs. This is only applicable if StopOnCalloutFailure is set to false.
- **AsynchronousPollingEnabled**: If this is set to true, then the step callout will poll for a result if it receives a 202 accepted reply.
- **ForwardResponseData**: If this is set to true, then the response content from the callout will be passed to its webhook, and then to the child steps.
- **RetryOptions**: This can be set per step to override the default retry options of the workflow.

