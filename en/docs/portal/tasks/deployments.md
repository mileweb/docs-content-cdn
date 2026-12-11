<!--?xml version="1.0" encoding="utf-8"?-->

# Checking Deployment and Undeployment Results

When a property and its associated certificates are deployed, CDN Pro sends the configurations to thousands of edge servers around the world, and then checks that the servers loaded the configurations properly. The undeployment procedure goes through a similar process. The time to complete a deployment and undeployment task can take from 2 to 5 minutes. If you close the deployment or undeployment progress dialog box after you start the task, you can return to the task list to check the status.

1. In the left pane, click **Tasks** > **Deployment**.

<p align="center"><img src="/docs/resources/images/tasks/tasks-deployment.png" alt="Deployment Tasks" width="700"></p>
 
The following figure shows the time range picker, described in the table below.

| **Fields** | **Description** |
| :----------: | --------------- |
| 1 | The time range picker at the top left, used to filter tasks by their submission date. |

2. To filter results by submission date, specify a start date and an end date in the time range picker (1).

**Note:** You can also use the **Search** box at the top right to filter the results. Filtering is not case-sensitive.

<p align="center"><img src="/docs/resources/images/tasks/deployment_time_range_filter.png" alt="Filter by date" width="700"></p>

3. To filter by deployment target, click the icon at the top of the **Target** column and choose Staging or Production.

4. To filter by deployment task status, click the icon at the top of the **Status** column and choose Waiting, In Progress, Successful, or Failed.

5. To display details about a deployment, click an ID or task name.


