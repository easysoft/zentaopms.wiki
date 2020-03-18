ZenTao users usually work on SVN and Git to

**<a id="jump">Index</a>**

* <a href="#1">Integrate SVN</a>
* <a href="#2">Integrate Git</a>

***

### <a name="1">Integrate SVN</a>

SVN has been integrated into ZenTao 2.2+, which makes it easy for users to view codes. The following will show you how to integrate SVN in ZenTao.

1. The basic mechanism of Subversion integration in ZenTao is to

Analyze code comments submitted => Get linked story, task, and bug IDs => Write IDs to ZenTao database.

Users have two ways to do it. One is to use the hook built-in SVN. When the code is committed, a hook script is triggered. It will analyze the comments and get the IDs of the linked stories, tasks, and bugs, and then call ZenTao API and record it in the database. The other way is to use LOG command at SVN client to get all the committed code and analyzes it to get the IDs, and then save it in the database.

Either way has its pros and cons. The second way is used in ZenTao because it is easier to debug and more convenient to deploy. Besides, it can also analyze all the previous records with more flexibility.

2. Deploy SVN command-line client on machines installed ZenTao

SVN command lines are to commands built-in SVN. It is svn.exe in Windows and svn in Linux. The machine that ZenTao is installed can be independent of that one SVN is installed. They don’t have to be installed on the same machine.

* Install svn for Linux machines. Subversion can be installed for rhel and centos via yum, and apt-get in Debian.
* The latest Windows one-click installation package has built-in svn.ex e in the directory of  \xampp\silksvn. 
* If you install SVN in Windows, download slilksvn and then install it.

3. Configure SVN in ZenTao

3.1 Code locations

The Configuration file of SVN is saved in zentao/module/svn/config.php. You can modify it and save it to svn/ext/config/svn.php. So later it will not be overridden if updated.


3.2 Configuration

Parameters below are involved in configuring SVN.

* the SVN client
* repo: multiple repos can be set.
* Username and parameters of the repo

**Example**

Find the labeled with a red box in the image below.

![SVN client configure](https://www.zentao.pm/data/upload/201509/f_21a89f149779b55761188c9fde2a47d3.png)

Modify codes as shown below.

![Change SVN config](https://www.zentao.pm/data/upload/201509/f_95d63bb53d3becd425bd8fe7230583ff.png)

* $config->svn->client: save svn.exe, the client executable files
* $config->svn->repos[$i]['path']: the path to save SVN code
* $config->svn->repos[$i]['username']: save SVN login user name; Leave it blank if you don’t need to log in.
* $config->svn->repos[$i]['password']: save SVN login password

Set multiple repos

![set multiple repos](https://www.zentao.pm/data/upload/201509/f_d66010212c2c50f5ab377c39f3ca1783.png)

Modify the codes
* Delete “/*”and”*/“ from the code and modify it as mentioned above. Notes: $i ++ cannot be changed.
* For any svn repos, copy the code and configure it in the same way.

4. The format of code comment

When committing codes to SVN, developers need to specify relevant stories, tasks or bug IDs of changes in the comments. Please follow the format below.
* bug#123,234, 1234 or bug: 123,234 1234; comma or space can be used as space holders among IDs; 
* story#123; task#123.
* Bugs, stories, and tasks must be labeled.

5. Synchronize SVN
* Refer to [Initialize Scripts](https://www.zentao.pm/book/zentaomanual/free-open-source-project-management-software-initialize-95.html) to initialize all the scripts of command lines.
* Enter zentao/bin/ and execute syncsvn.bat or syncsvn.sh.
* The execution is shown below.

![commit code to svn](https://www.zentao.pm/data/upload/201509/f_63d01cb7d25d1ee97c184edd4444bdc2.jpg)

* Check the linked bugs in ZenTao

![link bugs in ZenTao](https://www.zentao.pm/data/upload/201509/f_f0877302634da6adc28a38569ea05544.png)

[Back to **Index**](#jump)

***

### <a name="2">Integrate Git</a>

1. Git integration mechanism

The basic mechanism of Git integration is to

Analyze code comments committed => Get IDs of linked stories, tasks and bug => Write IDs to ZenTao database.

Users have two ways to do what has been mentioned above. One is to use the hook built in SVN. When the code is committed, a hook is triggered. Then its comments will be analyzed, and the IDs of a bug/story/task will be obtained. Then ZenTao API is revoked, and enter the data to the database. The other way is to use the log command via Git. The command will get the committed data, then analyze it to get the IDs, and then write it in the database.

Each way has its pros and cons. The second one is used in ZenTao, because it is easier to debug and more convenient to deploy. It is also more flexible and can be used to analyze all the previous records.

2. Deploy GIT client on the machine installed ZenTao

GIT client refers to command lines built in Git. It is git.exe in Windows and git in Linux. Currently, ZenTao can only integrate Git repos store on the same machine which installs ZenTao. If it is a remote repo that you want to use, you have to clone that repo and update it regularly.

You have to install Git for machines of Linux system. Install Git via yum for rhel  and Centos and apt-get install for Debian.

3. Configure Git in ZenTao

3.1 Codes
The configuration file of Git is saved in zentao/module/git/config.php. You can modify it and save it in git/ext/config/git.php as recommended, so the configuration file will not be overridden once updated.

3.2 Configuration

Before setting GIT parameters, there are concepts involved as follows.
* Git client path
* Repo: multiple repos can be set.

Now let’s see an example.

**Example**

Find the code in a red box as shown below.

![git client code](https://www.zentao.pm/data/upload/201509/f_8c6164c68f9e7533ec04703ec165e283.png)

Modify codes as shown below.

![change git config](http://www.zentao.net/data/upload/201605/f_3ebd22b3a6c58dba7191527d3ceba37a.png)

* $config->git->client   //  the address of Git client
* $config->git->repos[$i]['path']   // the path to Git repo

Set multiple repos.

![config multiple repos](http://www.zentao.net/data/upload/201605/f_113a943ecf565e138da1845038602466.png)

* Delete “/*” and ”*/“ from the code and other modifications are the same as shown above. Notes: $i ++ should not be modified.
* For other Git repos, copy the code and configure in the same way.

4. Comment

When committing codes to Git, a comment on changes in relevant stories, tasks or bug IDs is required. Please follow the format below to write the comment.

* bug#123,234, 1234, or bug: 123,234 1234. Either a comma or space is used as space holders. 
* story#123 task#123.
* Bugs, stories, and tasks must be labeled.

5. Git sync

5.1 Refer to [Initialize Scripts](https://www.zentao.pm/book/zentaomanual/free-open-source-project-management-software-initialize-95.html) to initialize all the scripts of the command line.

5.2 Enter zentao/bin/ and execute syncgit.bat or syncgit.sh. 

5.3 The screenshot of executing the scripts.

![Git Sync scripts](https://www.zentao.pm/data/upload/201509/f_001f0c200b8976d1770d07a2d0d7cbcf.png)

5.4 Check linked bugs.

![Comment in ZenTao history](https://www.zentao.pm/data/upload/201509/f_e5c18f820f0ef94bed27ca7d90aaaf62.png)

6. Activate Cron

6.1 When all the command lines are deployed, add the commands to the cron. Go to Admin->System and activate cron for Git Sync.

![ZenTao Cron](https://www.zentao.pm/file.php?f=202003/f_679f5c0ff99589c4fcc66b4b50a40056&t=png&o=&s=&v=1584540321)

* Solution 1: Login ZenTao, and go to Admin->Cron. Switch it on and then activate Sync Git scripts. 
* Solution 2: Use the cron in Control Panel of Windows and crontab in Linux.

6.2 The repository configured has to be synchronized via the cron. Use Git PULL to update every 5 minutes. 

[Back to **Index**](#jump)

***

If you want to know more about integrations with applications, click [HERE](https://www.zentao.pm/book/zentaomanual/scrum-tool-open-source-integrate-third-party-application-221.html).
