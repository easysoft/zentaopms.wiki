**<a id="jump">Index</a>**

* <a href="#1">Manage Projects and Tasks</a>
* <a href="#2">Bug Tracking</a>
* <a href="#3">Manage Products</a>
* <a href="#4">Manage Todos</a>

***

You might be surprised at the various features in ZenTao, so you would think ZenTao is very complicated. Actually, ZenTao is professional collaborative management software, so it is integrated task management in ZenTao instead of simple task management. Project management is complicated by itself, so the features in ZenTao are must-have ones, which doesn’t mean that you have to go exactly the same as the workflow in ZenTao. You can customize the workflow according to your actual situations. 

### <a name="1">Manage Projects and Tasks</a>

1. Click Project -> Create Project.

![Create a project](https://www.zentao.pm/file.php?f=202003/f_578a7af48157355869a3d586583530fb&t=png&o=&s=&v=1584330014)

2. The page will show to add a project. You can define the fields such as project name, alias, start and end date, workdays available, team name, etc. As for Linked Product, it can be null or multi-selected.

![](https://www.zentao.pm/file.php?f=201809/f_3be6e3fcfc90db3367c7e4d7b3978d56&t=png&o=&s=&v=1537926359)

3. Click the Save and a prompt will notify you that the project is created. Then you can set up teams.

![](https://www.zentao.pm/file.php?f=201809/f_99676ee425dce8c60fdf64032a78199d&t=png&o=&s=&v=1537926546)

4. Or you can manage the project teams from the menu by clicking Project->Team.

![](https://www.zentao.pm/file.php?f=201809/f_040e075b8ac8d8fff3df64dd680edcb0&t=png&o=&s=&v=1537926704)

Choose users involved in the project and set up the user roles when managing your team. Weekdays and available hours must be set up carefully. Generally speaking, a user cannot work 8 hours/day continuously or 7 days a week in a roll.

After it is set up, ZenTao will automatically calculate the total man-hour in the project.

![](https://www.zentao.pm/file.php?f=201809/f_c4acca20f9e1b8437b3dc1b949a9c377&t=png&o=&s=&v=1537928101)

5. Once the team is set, the next step is to create tasks. Click Project-> Task-> Create.

![](https://www.zentao.pm/file.php?f=202003/f_92591ac0b235b5eece17a5b5f9b91e0f&t=png&o=&s=&v=1584340981)

6. The page for creating a task will show. 

![](https://www.zentao.pm/file.php?f=201809/f_fd7bbb4811351c92d5ec9632656df429&t=png&o=&s=&v=1537928743)
* When creating a task, you should assign Read privilege to members of the project teams.
* The initials of the name lists can be used to screen users quickly.
* The priority of the tasks and estimated man-hour has to be set up.
* If a task must be finished before a certain date, you can also set up the deadline.
* Files can be uploaded.

7. Update Task Status

If all the tasks are created in ZenTao, every one of your team will be on the same page and knows what they are going to do. Once the project is started, the team members should update the status of their tasks.

![](https://www.zentao.pm/file.php?f=202003/f_054c557c775d5544215bd32b3295698e&t=png&o=&s=&v=1584341509)

8. Click a task name and you will go to the page to find all the details about the task, including history. There are also Actions to edit the task

![](https://www.zentao.pm/file.php?f=202003/f_0f1ec230a9ba21535dad4c0c0eb56a65&t=png&o=&s=&v=1584342790)

9. When the task is completed, it will be automatically assigned to the one who created it. Then the assignee can verify whether the task is completed or not. If completed, the assignee will close the task. The task is finally done.

[Back to **Index**](#jump)

### <a name="2">Bug Tracking</a>

Test in ZenTao can also be used separately. This feature is for QA teams. The basic process of bug tracking in ZenTao goes as follows,

  testers identify bugs →  developers solve bugs →  testers verify and close bugs.

1. Create a product

The design philosophy in ZenTao is that bugs are linked to products. Before managing bugs, you have to create a product first. Click Product-> Create Product.

![](https://www.zentao.pm/file.php?f=202003/f_b6ebc7f0e9b074e0f19f571c4818f959&t=png&o=&s=&v=1584343141)

2. Report a bug

Once a product is added, you can report bugs. Go to Test->Bug and click Report Bug.

![](https://www.zentao.pm/file.php?f=202003/f_677a4d2c7d4414cd895f762deee3814c&t=png&o=&s=&v=1584344149)

When reporting bugs, the required fields are basic information, such as title, open build and STR (Software Testing Efforts). Fileds like linked projects, linked products and Story can be ignored. A bug can be assigned or leave the Assignee as null if it is not sure who will fix it.

![](https://www.zentao.pm/file.php?f=202003/f_24eb8b38b93887e508a6048dadeec8be&t=png&o=&s=&v=1584344244)

3. Resolve a bug

Find the bug that is assigned to you by various labels and search conditions. ZenTao provides a variety of search conditions. For example, it can list all the bugs that are assigned to you.

![](https://www.zentao.pm/file.php?f=202003/f_9c7d41e302976c66ad7078ab62c9b5c4&t=png&o=&s=&v=1584345182)

Developers can click the Resolve button in Actions to change the status of the bug.

![](https://www.zentao.pm/file.php?f=202003/f_d3f7c7445617d3bf5d5d7cad7a8944d4&t=png&o=&s=&v=1584349490)

4. Close a bug

After the bug is resolved, it will be assigned to the one who reported it. Then testers will test whether the bug is actually fixed. If accepted, close the bug. You can click the Close button in Actions, or click the bug and close it.

![](https://www.zentao.pm/file.php?f=202003/f_ab4ebb021786259b144d5a078f23b5a7&t=png&o=&s=&v=1584349793)

[Back to **Index**](#jump)

### <a name="3">Manage Products</a>

In ZenTao, story management is provided, including creating stories, changing stories and evaluating stories. Now let’s see how to manage stories.

1. Create a product

To create stories in ZenTao, products must be created first. This is the same process as in bug tracking mentioned in the previous chapter.

![](https://www.zentao.pm/file.php?f=202003/f_7aaf253c1402fd75f008044fab2adedf&t=png&o=&s=&v=1584349986)

2. Create a story

Once a product is created, you can add stories. Go to Product-> Story and click Create Story.

![](https://www.zentao.pm/file.php?f=202003/f_d46a8b78e16a00f24d9e4bc32ead2e46&t=png&o=&s=&v=1584350950)

Then add details of the story.

![](https://www.zentao.pm/file.php?f=201809/f_ca8e59b2a507a80e586d93f0367ac5c0&t=png&o=&s=&v=1537946979)

* When creating stories, you can choose the source of stories, such as from product owners.
* Three key elements of stories are required, title, description, and acceptance.
* You can specify fields like the priority of stories and estimates.
* You can also choose who will review the story. If a reviewer is set, the status of the story will be draft. If check the box “No Review”, it will be Active.

3. Change a story

ZenTao provides a professional process for changing stories. Changes to Title, Description, Acceptance, and Files of Stories must be added according to the workflow of story change. Then the status of the story will be changing/in change.

![](https://www.zentao.pm/file.php?f=201809/f_fa04e74f68b908584273da4fc2392436&t=png&o=&s=&v=1537947133)

Click the "+" in History to view the details before and after the change.

https://www.zentao.pm/file.php?f=201809/f_67757de1c69652348ae54b362e8f2439&t=png&o=&s=&v=1537947262

4. Review a story

Click the Review on the page of the Story, or click the Review button on the story list.

![](https://www.zentao.pm/file.php?f=201809/f_1a766ed43391c00b3a17354b64019ffd&t=png&o=&s=&v=1537947817)

On the review page, you can choose review results which can be Pass, Revert, Clarify, and Reject.

![](https://www.zentao.pm/file.php?f=201809/f_f2b9718cd0260e26b5452f43a3e7d254&t=png&o=&s=&v=1537947885)

[Back to **Index**](#jump)

### <a name="4">Manage Todos</a>

ZenTao is designed to be a collaborative software for Agile teams, but it is also useful to manage individual tasks. Back in 2009, ZenTao was used to manage projects for developing ZenTao itself. At that time, the DEV team has only one developer who was also the product owner. When talked about that situation with his friends later, he said that ZenTao was a project management tool for just one person.

1. Create a todo

Go to Dashboard-> Schedule and click Add Todo.

![](https://www.zentao.pm/file.php?f=202003/f_df8fa3ab271e5afce3252e2d6909a882&t=png&o=&s=&v=1584351120)

The page of creating a Todo will display. You can set the time frame or leave it empty for later. If you don't want others to see this Todo, check Private box.

![](https://www.zentao.pm/file.php?f=202003/f_3a674f219aee96220de65119d8a31aa0&t=png&o=&s=&v=1584364368)

* Choose "Custom" as the Type of the Todo, then you can enter any title for it.
* Choose other types, then you can choose the related item from the drop-down menu if you have been assigned to the bug/task/story.

2. View Todos

ZenTao has a variety of labels as filters to search the Todo you want.

![](https://www.zentao.pm/file.php?f=201902/f_3c82777feb0f64cadea263d4a4529c38&t=png&o=&s=&v=1550541454)

Actually, you can learn from the concept of project management using ZenTao to manage your personal work. You can manage your private projects, such as buying a house, preparing for postgraduate exams, in ZenTao and track it.

[Back to **Index**](#jump)

***

This is a brief introduction of four features in ZenTao, namely Product Management, Project Management, Bug Tracking, and Todo Management. If you want to know more about it, check [ZenTao Simple Application](https://www.zentao.pm/book/zentaomanual/free-open-source-project-management-software-workflow-30.html) and [Advanced Application](https://www.zentao.pm/book/zentaomanual/free-open-source-project-management-software-workflow-46.html).


