
## API                   
| Route                            | Method                              | Description |
| :------------------------------- | :---------------------------------- | :----------------------------- |
| `webhooks/{webhookId}{action?}`      | `GET,POST`       | Reply URL of the webhook |

* `{webhookId}` : Uniquely identifies the webhook and can be set before-, or be auto set during workflow runtime.
* `{action?}` : Optional action associated with the webhook. This is set in the WebhookSubStepsMapping.

## Relevant Step Properties

- **EnableWebhook** `bool` : Set this to true to make the step wait for a reply HTTP call.
- **WebhookId** `int` : This value uniquely identifies the webhook and is present in the webhook URL. This can be pre-set during the workflow editing phase or it can be omitted and Microflow will generate a webhook guid during runtime.
- **WebhookTimeoutSeconds** `int` : How long the webhook will wait for before timing out and continuing.
- **StopOnWebhookTimeout** `bool` : When this is set to true then the entire workflow will stop if the webhook times out. 
- **SubStepsToRunForWebhookTimeout** `List<int>` : This indicates which steps to run if the webhook receives no reply within the timespan set by WebhookTimeoutSeconds. If this is not set, then the normal workflow defined child steps will run.
- **WebhookSubStepsMapping** `List<SubStepsMappingForActions>` : This can be set to have a list of webhook actions that maps to other steps to run for the specific action.
## Model Classes
```csharp
public class SubStepsMappingForActions
{
    public string WebhookAction { get; set; }
    public List<int> SubStepsToRunForAction { get; set; } = new();
}
```              