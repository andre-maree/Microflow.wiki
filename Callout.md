## Overview

Call out to any HTTP endpoint by setting the Callout property.

## Relevant Step Properties

- **CalloutUrl** `string` : This is the HTTP endpoint URL to call out to. This can be used as a call to a micro-service.
- **IsHttpGet** `bool` : True or false to indicate HTTP POST or GET.
- **CalloutTimeoutSeconds** `int` : How long it will take for the call to wait before it times out.
- **StopOnCalloutFailure** `bool` : If this is set to true then the workflow will stop executing when a callout timeout or other error occurs.
- **SubStepsToRunForCalloutFailure** `List<int>` : This can be set to run a specific list of of steps when a callout failure occurs. This is only applicable if StopOnCalloutFailure is set to false.
- **AsynchronousPollingEnabled** `bool` : If this is set to true, then the step callout will poll for a result if it receives a 202 accepted reply.
- **ForwardResponseData** `bool` : If this is set to true, then the response content from the callout will be passed to its webhook, and then to the child steps.
- **RetryOptions** `RetryOptions` : This can be set per step to override the default retry options of the workflow.

## Model Classes
```csharp
public class RetryOptions
{
    public int DelaySeconds { get; set; } = 5;
    public int MaxDelaySeconds { get; set; } = 120;
    public int MaxRetries { get; set; } = 15;
    public double BackoffCoefficient { get; set; } = 5;
    public int TimeOutSeconds { get; set; } = 300;
}
```