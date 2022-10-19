# Test1_WorkflowExecution

### GetStartedWorkflow
![image](https://user-images.githubusercontent.com/59568490/196803102-ff203f3c-5716-4357-8d4b-f7878f54abe8.png)

### ComplexWorkflow()
This workflow is complex because it contains steps that are both parents and siblings to other steps. Steps 5 and 6 has the same parent, step 2. So 5 and 6 are siblings. But step 5 is also the parent of its sibling step 6. Also note: step 3 is the child of step 1 and the sibling of step 2. And step 5 is the child of step 2 and also the parent of step 3. So a grandchild step can be a parent of its uncle step.

![image](https://user-images.githubusercontent.com/59568490/196807411-e1209576-f19f-4edb-8c2c-4887936c9e33.png)
