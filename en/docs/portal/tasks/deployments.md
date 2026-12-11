<!--?xml version="1.0" encoding="utf-8"?-->

# Checking Deployment and Undeployment Results

When a property and its associated certificates are deployed, CDN Pro sends the configurations to thousands of edge servers around the world, and then checks that the servers loaded the configurations properly. The undeployment procedure goes through a similar process. The time to complete a deployment and undeployment task can take from 2 to 5 minutes. If you close the deployment or undeployment progress dialog box after you start the task, you can return to the task list to check the status.

Deployment activities are performed from the following page. To display this page, click **Tasks** > **Deployment** in the left pane.

The following figure shows the key elements on the page, and the table following the figure describes them.

<p align="center"><img src="/docs/resources/images/tasks/tasks-deployment.png" alt="Deployment Tasks" width="700"></p>

| **Fields** | **Description** |
| :----------: | --------------- |
| 1 | The time range picker at the top left, used to filter tasks by their submission date. |
| 2 | The search box at the top right, used to filter the list by task name or hostname. Filtering is not case-sensitive. |
| 3 | Each deployment task appears on its own row. Clicking an ID or task name shows details about the task. |
| 4 | The icon to the right of the **Status** column, used to filter tasks by status: Waiting, In Progress, Successful, or Failed. |
| 5 | The icon to the right of the **Target** column, used to filter tasks by target: Staging or Production. |
