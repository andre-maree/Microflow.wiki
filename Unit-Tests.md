# Test1_WorkflowExecution

The arrows represent dependencies between steps. There are no circular references as this will cause an endless loop. Besides circular references, any type of step inter-relation is possible.

### GetStartedWorkflow
Steps 2 and 3 will run parallel and step 4 will run once when 2 and 3 have completed.

![image](https://user-images.githubusercontent.com/59568490/196803102-ff203f3c-5716-4357-8d4b-f7878f54abe8.png)

### ComplexWorkflow
This workflow is complex because it contains steps that are both parents and siblings to other steps. Steps 5 and 6 has the same parent, step 2. So 5 and 6 are siblings, and step 5 is also the parent of its sibling step 6. Also note: Steps 2 and 3 are siblings, and step 5 is the child of step 2 and also the parent of step 3. So a step can be a parent of its uncle/aunt step.

![image](https://user-images.githubusercontent.com/59568490/196809819-297efec7-9697-4e8a-8fd0-a16d921b03af.png)
