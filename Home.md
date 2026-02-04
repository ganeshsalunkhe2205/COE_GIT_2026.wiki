GitHUB
[Power BI](https://www.microsoft.com/en-us/power-platform/products/power-bi) is a business analytics & data visualization tool. This tool provides business intelligence capability by showing high-quality & enriched information with the help of different plots. It gives end-users the flexibility to create reports and dashboards themselves without needing help from an admin.
Prerequisites
For this, you need to have a [GitHub account](https://docs.microsoft.com/en-us/contribute/get-started-setup-github). 
How to Connect GitHub to Power BI?
A lot of important tools, such as Bitrix24, [SalesForce](https://hevodata.com/learn/ultimate-guide-on-how-to-use-salesforce/), Google Analytics & [JIRA](https://hevodata.com/learn/jira-agile/) are very easy to integrate with Power BI. Generally, Power BI needs the credentials so that it can connect to the service. It creates a Power BI workspace with a dashboard and a set of [Power BI reports](https://hevodata.com/learn/10-best-power-bi-reports-examples/) that automatically show your data and provide visual insights about your business.
•	The first step is to sign in to the [Power BI Service](https://app.powerbi.com/).
•	Select Apps, then Get Apps in the nav panel.
 

•	Select Apps, type GitHub in the search box > Get it Now.
 
•	Select Install In Install this Power BI App.
•	In ‘Get started with your new app’, select Connect.
 
•	Enter the repository name i.e. powerbi-docs & repository owner of the repo i.e. MicrosoftDocs. These are used as defaults. 
 
•	Enter the GitHub credentials you created. Power BI might skip this step if you’re already signed in to GitHub in your browser.
  
Load Data from Github Webhook to Snowflake
  
Load Data From MongoDB to BigQuery
  
Load Data from Github Webhook to Redshift
•	Power BI uses OAuth2 for authentication methods so keep oAuth2 selected > Sign In.
 
•	Follow the GitHub authentication screens. Grant Power BI permission to the GitHub data.
•	Now Power BI can connect with GitHub and connect to the data. The frequency of refreshing data is once a day.
•	After Power BI imports the data, you see the contents of your new GitHub workspace. 
•	Nav Pane in the workspace contains a dashboard and a report. Select the arrow next to the workspace name.
 
•	Select More options next to the dashboard name > Rename > type GitHub dashboard.
•	Select your GitHub dashboard.
•	The GitHub dashboard contains live data, so the values you see may be different.
 

Features of GitHub to Power BI Data Integration
•	Report review
•	Analytics
•	Data Connectivity 
•	Query Editor
In this article, I will show you how you can connect GitHub to Power BI.

Setting up a GitHub Repo and Power BI Project
[January 30, 2025](https://sqlserverbi.blog/2025/01/30/setting-up-a-github-repo-and-power-bi-project/)
Both Azure DevOps and GitHub are supported Git hosts for Power BI and Fabric workspace integration. I will demonstrate using GitHub rather than Azure DevOps because, it is free for personal use. Getting started with GitHub is quite easy, and anyone can have a free GitHub account. Simply navigate to http://github.com/ and sign-up for an account. You may create a personal or organizational account, and your personal account can be associated with multiple organizations.
After you have an account, sign-in and create a new repository (repo). A repo may be public or private and can, optionally, be part of an organization. This is the Create a new repository page in GitHub.
 
Each repo generates a URL with the owner or organization name and the name of the repo. Since I created this as a public repo, you can access it by navigating to http://github.com/paulturley/AirlinePerformance. It’s as easy as that!
GitHub provides excellent documentation and support resources on the website and I recommend that you familiarize yourself with these resources to learn about basic functionality and site navigation. We only need basic functionality so don’t get lost in the details.
Install the GitHub distribution
To run Git commands on your local computer, you will need to install some components that you can download from the GitHub web site. GitHub documentation will take you to the site at: https://git-scm.com/. Download and install the Git for Windows and follow the prompts. You might need to reboot your computer after the installation is complete.
 
Create a local repo folder
It is a good idea to designate a folder on your local machine to store your local repos. This can be anywhere you like, and opinions vary. If you want to store them on a cloud-backed folder for safe-keeping, that’s fine. I am of the opinion that since local repo folders will be backed up with GitHub online, there is no need to store them in my OneDrive synched folders, so I just designate a folder on my C: drive. It certainly won’t hurt to have the file back-up twice, so if you prefer to create a folder on another drive, or under your Documents folder, that’s fine. You do you.
The GitHub Repos folder on my C: drive contains each of the local repo folders I have created for different projects. The AirlinePerformance folder contains the files for our project and local Git repo.
 
After creating the repo on the GitHub website, GitHub provides some setup instructions. Read ahead before following these instructions as you have a couple of options.
 
Creating the local repository
The setup documentation on this page provides instructions for using console commands to initiate and use a repo. At this point, you have some options. Even Windows version management tools like GitHub Desktop run these console commands behind the scenes and some IT professionals prefer to work with command-line tools rather than GUI tools. This choice is up to you. I’ve always used GitHib Desktop to initiate a new repo, and you can skip the command line steps if you prefer to do the same. We’re not going to get into the Git command details because that’s not the purpose of this book and the Git commands are well documented on GitHub. You can manually execute the same console commands that would be executed by GitHub Desktop.
 
GitHub Desktop simplifies the process. After signing into your GitHub account, choose Clone repository from the File menu and choose the online repo. You can also copy the URL for any GitHub repo and paste the address using the URL tab. Enter or navigate to the local folder and click Clone.
 
The results are here in Windows File Explorer. A hidden .git folder is created in the repos root folder and in each project repo folder to manage the Git metadata. A README.md file is required to initialize a repo but no specific text or content is required. The file simply needs to exist in this folder. The purpose of a README.md file is to document the project using text with simple markdown tags. This file typically contains a project description, brief instructions and contact information. The .gitignore file may be used to list files to be excluded from the online repo. Power BI Desktop updates this fie to exclude the local settings and semantic model data cache.
You can update the .gitignore file to exclude other local files that don’t need to be saved online. For example, if you want to keep a copy of the original .pbix file that was used to save your work to a Power BI Project (.pbip), that file could be excluded, especially if it is a large file.
 
Managing the Project with Visual Studio Code
To edit and manage version changes, we can open the project folder using Visual Studio Code (VS Code). Project files are displayed using the Explorer pane, organized in a hierarchy. Code is inspected and updated in the file editor with several advanced editing capabilities.
 
On its own, VS Code is really a glorified text editor. Specialized features are added to VS Code using a vast library of opensource extensions to enable specific commands and language enhancements for different types of projects. You can find and install these from the Extensions option on the View menu. To enable version management commands for GitHub, I am installing the GitHub Actions and GitHub Pull Requests extensions.
 
I can now commit any changes to the GitHub online repository for this project. Code branches enable a developer to contain and manage all their code changes until they are committed and merged back into the main branch. The current branch is displayed in the lower-left side of the status bar. I have created a new branch to contain my changes, named PTurley_ModelUpdates01. Any file changes on my local computer, made using Power BI Desktop, Tabular Editor, VS Code or any other application, will be tracked in this branch.
After saving any changes, the option to commit those changes to the repo is displayed in the Source Code pane. A commit message should always accompany the commit action. I enter a brief explanation for the commit message and click the Commit button.
 
Merging and Resolving Conflicts
The concepts of version control on the surface may seem simple but it can be a complicated process when multiple developers are making changes to the same files and project assets. GitHub and every Git hosting framework have an extensive set of commands and features use to isolate and orchestrate file changes. When a conflict arises, files can be compared, and then appropriate action may be taken to resolve the conflict and update the repo with the right code. This book is not about the nuances of versioning and conflict resolution, so we are not going to get into those details. There are plenty of good resources to learn this process.
In this scenario, I had previously made a change to some measure logic in the semantic model and saved it directly to the service. Because the workspace is under Git version control, this change is tracked in the repository and Git is aware of the change. I also made a change to the same code here in my local repo so when I committed my code, VS Code alerted me to a conflict. The code editor shows both changes to the same measure.
 
At his point I can correct the code, reject the changes, or select one of the changes and then merge the change back into the branch. I decided the accept the most recent change.
Synching Changes
When the local and online repositories don’t contain exactly the same file versions, the developer is prompted to sync changes with their local repository. This action pushes and pulls changes to make sure they have the latest files in the branch. The Synch changes button displayed on the Source Control pane. Note the diagram showing the conflict resolution and my previous commit history. This indicates that the branch is in a consistent state and has been synchronized with my local code
 
Branches may be compared and merged using GitHub in the web browser. Code from two committed branches compared side by side. When a branch is ready to be merged, the developer or any member of the team creates a pull request. In large, formal projects, a pull request can kick-off an approval workflow which requires a tester and approvers to sign-off before the branched code can be merged into the main branch. In small, less-formal projects, a developer can simply review the changes and merge the code. After the changes are merged, the source branch can be deleted or used later for additional changes.
 
After merging changes to the main branch, the new version can be deployed to your development workspace. If the workspace has Git integration enabled, you will see these changes in the workspace version control and you can synch them from the browser.
You have seen how Power BI can be used with version control and continuous integration and delivery tools. If your team uses Azure DevOps rather than GitHub, the experience will be similar. The CI/CD story for Power BI took several years to evolve but now that it is a reality, Power BI can participate in the full development lifecycle of an enterprise-scale solution.
Applying version control, CI/CD and DevOps with Power BI projects can range from simple to complex, with a few options and decision points. The right fit for your team will depend on factors such as the scale of your data solution, size of your team, and IT development culture in your organization. Microsoft provides addition guidance in this article: https://learn.microsoft.com/en-us/fabric/cicd/best-practices-cicd.




Continuous Delivery & Version Control for Power BI
[November 6, 2024](https://sqlserverbi.blog/2024/11/06/continuous-delivery-version-control-in-power-bi/)
This topic is likely one of the most faceted and potentially confusing subjects in the data and Business Intelligent space. The concept of “Source Control” and “Version Control” has been around for a long time but how is it applied to BI and data platform projects, and more specifically, to Power BI? The following terms are related to this topic. Some are synonyms, siblings and parents of the others, but they are all related concepts:
•	Version Control & Source Control
•	ALM – Application Lifecycle Management
•	CI/CD – Continuous Integration & Delivery
•	DevOps – Development Operations
Version Control for Power BI
Versioning and managing Power BI projects in an enterprise setting can be as simple or sophisticated as necessary. Your projects may fit into one of the following three categories:
Solo desktop Power BI developer using simple version control
The developer saves their model and report to Power BI project files on their desktop computer. They set up a free GitHub account, create a code repository and clone the repo to their project folder. Power BI Desktop is used to perform ongoing development. VS Code or GitHub Desktop are used to commit project files to the online repo, to designate versions and comment code as files are checked into the repo. Code is managed using branches, pull requests and merging, prior to deployment.
Small team Power BI development implementing simple CI/CD & version control
A small team are co-developing a model and reports. Each developer works in Power BI Desktop using a local copy of the same Power BI project synchronized to their computers from a common GitHub repository. Each developer creates a branch and then checks in changes when each feature is completed. Branches are merged and then the integrated project code is pushed back to the local repos for every developer to continue their work.
Deployment can be managed directly from Power BI Desktop or the updates can be pushed directly to a workspace using Fabric Git integration. Projects may expand to include data engineering and storage using Fabric and OneLake with data residing in a lakehouse or data warehouse.
Formal IT team development using a DevOps framework and project methodology
Members of this project team consist of data engineers, semantic model developers and report designers. The modern data warehouse solution is built in Microsoft Fabric and Power BI. Data resides in OneLake storage using a lakehouse or data warehouse. The development workspace (DEV) is integrated with a Git repository hosted in Azure DevOps. Project assets are promoted from the DEV workspace to the TEST workspace using a deployment pipeline so designated users can validate and test reports and new project features before they are promoted to the production workspace.
Version Control and Fabric Git Integration
To manage a Power BI project under source code control, you can use any version control management tool or Git repository hosting platform like GitHub, GitLab, Bitbucket, Team Foundation Version Control (TFVC), Azure Repos, or SourceForge. You can even synchronize a local folder with a SharePoint library and enable file version control.
If you plan to graduate to fully supported DevOps and CI/CD features, I recommend that you use either GitHub or Azure DevOps because these two options are supported by Fabric workspace Git integration. If you have access to Azure DevOps, setting up a project and implementing version control is a fairly simple task, and this provides all the features of DevOps project management, ticketing, task assignments and release control. If you don’t work with Azure DevOps or want to share your code publicly, GitHub is free for public use and easy to get started.
 
With integrated version control, I can manage code changes directly in the workspace using my web browser. The semantic model deployed to the workspace is in sync with the Git code repository and recent changes to the report have not yet been committed. Whether the report was updated in Power BI Desktop, another code editor, or by editing the report in the workspace, changes can be committed to the Git report and then synchronized for any developer who has access to the Git repository.
 
The default PBIX file format contains the metadata for all queries, model object definitions, measures, report visuals and pages, all zipped-up into a single binary file; but it was not intended to be read or modified by tools aside from Power BI Desktop. A few third-part applications attempted to unlock the PBIX file format but were tricky to use and not supported by Microsoft. Because a PBIX file contains data in addition to the object definitions metadata, PBIX files can be too large to store in a source code repository and only serve as backup archives that are not suitable to managing code revisions.
In 2023, the version control barrier was broken when the Power BI Project option was introduced. Saving your work to a project (.PBIP file) creates a folder structure and series of files for object definitions and configuration information stored in clear text. This shows the Save As Power BI project files option in Power BI Desktop. All I need to do is choose a folder and provide the project file name. The .Report and .SemanticModel folders that you see here will be created automatically.
 
From now on, your model and report changes will be managed in the new file format, and you no longer need the PBIX file if you had saved your work in the default format previously. This shows an example of the folder structure of my project with definition files for every page in my report. You need not be concerned with the contents of all the files and folders in a project, but you now have the flexibility now to edit and manage changes using any text editor or code management tool of your liking.
 
As a developer, I prefer to use application development tools to manage my projects. I can open the project folder using Visual Studio Code (VS Code), a free opensource code editing and management application from Microsoft. VS Code is a robust development environment with extensions for managing Power BI projects. Features include integrated code IntelliSense, debugging, code compare & merging, Git integration, versioning and team developer collaboration.
Here is my project opened in VS Code with he model definitions in TMDL format. TMDL is the new Tabular Model Definition Language which is an enhanced and simplified replacement for TMSL, the JSON-based Tabular Modeling Scripting Language.
 

Now that the report and model are stored within a Power BI project, the code can easily be backed up and shared. You can add the folder to source code control and manage changes like any other software development project.
Developers can edit and manage the code using different tools and code can easily be modified in bulk. For example, let’s say that I had misspelled a column name that made its way all the way through the project from the queries, through the model, measures and report visuals. Tracking down all the dependencies might normally be a cumbersome task. After making a backup or branching a copy of the working project, I can perform a Find and Replace against every object in the project and make the correction. If I make a mistake, I can also easily revert the changes to the last known working state and try it a different way.
Power BI Desktop will continue to include a PBIX file in the main project folder that contains a copy of the Import mode model data. This is so you don’t have to connect to the service and reprocess the model with every change. The file is not critical to maintain project integrity and can be omitted or deleted if necessary.
The PBIX file is automatically excluded if you add the project to a local Git repo, and you can exclude that file from backups and OneDrive sync operations.
Thoughts and Advice about DevOps for BI
For the business intelligence professional, DevOps can be a confusing topic because it intersects with many disciplines and philosophies. I’m hopeful that a bit of reflection on my own experience over the years provides some valuable insight. I have seen DevOps and version control implemented on dozens and perhaps hundreds of projects, with different degrees of sophistication and control.
If you work in a software development environment where DevOps is practiced as part of your team’s development culture, you know that DevOps truly is a holistic methodology, including practices can be very extensive and regimented. Software development tends to be a linear process, whereas data and BI projects are more iterative in nature. Frankly, DevOps purists can be down-right militant about enforcing all the rules, which many BI specialists tend to skirt, in an effort to move quickly.
If you are a business intelligence analyst or developer and suddenly find yourself working on a team where DevOps is practiced, you will likely find the process to be more strict and less flexible than typical ad hoc BI development. The key is to strike the right balance for your organization’s needs.
There is certainly a flavor of DevOps that seem to be over-engineered and counterproductive. DevOps practices exist because they address critical needs in a software development environment, but you should find the right balance for your organization’s project needs. Be mindful that the very purpose for business intelligence is to deliver insights and reporting insights directly to business users, which entails quick iterations through the entire process – from requirement refinement to report delivery, with several steps in-between.
Release Management Using Deployment Pipelines
This feature of Power BI and Fabric represents the simple elegance that make this product so outstanding. Deployment pipelines make release management as straightforward as it could possibly be. The concept is simple: a deployment pipeline consists of multiple workspaces that represent stages in the deployment cycle. There are typically three stages but there can be two or more, depending on your needs and the sophistication of the solution lifecycle. This shows the common pattern of three stages consisting of a development, test and production workspace. Any combination of items may be selected from the list of items for deployment. In this example, items in the TEST stage are compared to DEV. The Airline Performance report has been updated and is shown to be “Different from the source”, so it should be promoted to the TEST workspace.
 
Each workspace must be assigned a Fabric capacity (or previously, a Power BI Premium capacity.) Traditionally, the development environment is referred to as “DEV” and the production environment is called “PROD”, although the PROD workspace is often not labeled as such since it is the only workspace visible to users. Intermediate stage workspaces might be designated as “TEST” or “QA” and used for testing and validation purposes. In a small-scale and less formal project, you might only have DEV and PROD stages in the deployment pipeline, and coordinate doing the testing in the DEV workspace. Larger-scale solutions might have a TEST stage for integration testing and a QA stage for user-acceptance testing.
In our example, development occurs in the DEV workspace. After assets and features are added to a new version of the solution, the release manager compares the DEV and TEST stages for changes. After validating the expected changes between the two versions, they deploy the new version from DEV to TEST. In the TEST workspace, testers run pipelines and transformation queries and validate the results. They process semantic models and check the data for consistency. They test reports for accurate results and functionality. Errors are logged and bugs are corrected in the DEV workspace. The process is repeated until testing succeeds. After the new version is accepted and signed off by the testers, the release manager compares and then deploys the TEST stage version to the PROD workspace from the deployment pipeline.
Deployment rules enable you to configure data sources and parameters for each stage of the deployment pipeline. Her are the deployment rules for the TEST stage. Since the Airline Performance semantic model includes a query parameter for the file source path, this parameter may be altered to read files from a network file share or cloud storage container, specifically for testing purposes. Deployment rules apply to every stage in the pipeline except DEV.
 


Setting up a GitHub Repo and Power BI Project
[January 30, 2025](https://sqlserverbi.blog/2025/01/30/setting-up-a-github-repo-and-power-bi-project/)
Both Azure DevOps and GitHub are supported Git hosts for Power BI and Fabric workspace integration. I will demonstrate using GitHub rather than Azure DevOps because, it is free for personal use. Getting started with GitHub is quite easy, and anyone can have a free GitHub account. Simply navigate to http://github.com/ and sign-up for an account. You may create a personal or organizational account, and your personal account can be associated with multiple organizations.
After you have an account, sign-in and create a new repository (repo). A repo may be public or private and can, optionally, be part of an organization. This is the Create a new repository page in GitHub.
 
Each repo generates a URL with the owner or organization name and the name of the repo. Since I created this as a public repo, you can access it by navigating to http://github.com/paulturley/AirlinePerformance. It’s as easy as that!
GitHub provides excellent documentation and support resources on the website and I recommend that you familiarize yourself with these resources to learn about basic functionality and site navigation. We only need basic functionality so don’t get lost in the details.
Install the GitHub distribution
To run Git commands on your local computer, you will need to install some components that you can download from the GitHub web site. GitHub documentation will take you to the site at: https://git-scm.com/. Download and install the Git for Windows and follow the prompts. You might need to reboot your computer after the installation is complete.
 
Create a local repo folder
It is a good idea to designate a folder on your local machine to store your local repos. This can be anywhere you like, and opinions vary. If you want to store them on a cloud-backed folder for safe-keeping, that’s fine. I am of the opinion that since local repo folders will be backed up with GitHub online, there is no need to store them in my OneDrive synched folders, so I just designate a folder on my C: drive. It certainly won’t hurt to have the file back-up twice, so if you prefer to create a folder on another drive, or under your Documents folder, that’s fine. You do you.
The GitHub Repos folder on my C: drive contains each of the local repo folders I have created for different projects. The AirlinePerformance folder contains the files for our project and local Git repo.
 
After creating the repo on the GitHub website, GitHub provides some setup instructions. Read ahead before following these instructions as you have a couple of options.
 
Creating the local repository
The setup documentation on this page provides instructions for using console commands to initiate and use a repo. At this point, you have some options. Even Windows version management tools like GitHub Desktop run these console commands behind the scenes and some IT professionals prefer to work with command-line tools rather than GUI tools. This choice is up to you. I’ve always used GitHib Desktop to initiate a new repo, and you can skip the command line steps if you prefer to do the same. We’re not going to get into the Git command details because that’s not the purpose of this book and the Git commands are well documented on GitHub. You can manually execute the same console commands that would be executed by GitHub Desktop.
 
GitHub Desktop simplifies the process. After signing into your GitHub account, choose Clone repository from the File menu and choose the online repo. You can also copy the URL for any GitHub repo and paste the address using the URL tab. Enter or navigate to the local folder and click Clone.
 
The results are here in Windows File Explorer. A hidden .git folder is created in the repos root folder and in each project repo folder to manage the Git metadata. A README.md file is required to initialize a repo but no specific text or content is required. The file simply needs to exist in this folder. The purpose of a README.md file is to document the project using text with simple markdown tags. This file typically contains a project description, brief instructions and contact information. The .gitignore file may be used to list files to be excluded from the online repo. Power BI Desktop updates this fie to exclude the local settings and semantic model data cache.
You can update the .gitignore file to exclude other local files that don’t need to be saved online. For example, if you want to keep a copy of the original .pbix file that was used to save your work to a Power BI Project (.pbip), that file could be excluded, especially if it is a large file.
 
Managing the Project with Visual Studio Code
To edit and manage version changes, we can open the project folder using Visual Studio Code (VS Code). Project files are displayed using the Explorer pane, organized in a hierarchy. Code is inspected and updated in the file editor with several advanced editing capabilities.
 
On its own, VS Code is really a glorified text editor. Specialized features are added to VS Code using a vast library of opensource extensions to enable specific commands and language enhancements for different types of projects. You can find and install these from the Extensions option on the View menu. To enable version management commands for GitHub, I am installing the GitHub Actions and GitHub Pull Requests extensions.
 
I can now commit any changes to the GitHub online repository for this project. Code branches enable a developer to contain and manage all their code changes until they are committed and merged back into the main branch. The current branch is displayed in the lower-left side of the status bar. I have created a new branch to contain my changes, named PTurley_ModelUpdates01. Any file changes on my local computer, made using Power BI Desktop, Tabular Editor, VS Code or any other application, will be tracked in this branch.
After saving any changes, the option to commit those changes to the repo is displayed in the Source Code pane. A commit message should always accompany the commit action. I enter a brief explanation for the commit message and click the Commit button.
 
Merging and Resolving Conflicts
The concepts of version control on the surface may seem simple but it can be a complicated process when multiple developers are making changes to the same files and project assets. GitHub and every Git hosting framework have an extensive set of commands and features use to isolate and orchestrate file changes. When a conflict arises, files can be compared, and then appropriate action may be taken to resolve the conflict and update the repo with the right code. This book is not about the nuances of versioning and conflict resolution, so we are not going to get into those details. There are plenty of good resources to learn this process.
In this scenario, I had previously made a change to some measure logic in the semantic model and saved it directly to the service. Because the workspace is under Git version control, this change is tracked in the repository and Git is aware of the change. I also made a change to the same code here in my local repo so when I committed my code, VS Code alerted me to a conflict. The code editor shows both changes to the same measure.
 
At his point I can correct the code, reject the changes, or select one of the changes and then merge the change back into the branch. I decided the accept the most recent change.
Synching Changes
When the local and online repositories don’t contain exactly the same file versions, the developer is prompted to sync changes with their local repository. This action pushes and pulls changes to make sure they have the latest files in the branch. The Synch changes button displayed on the Source Control pane. Note the diagram showing the conflict resolution and my previous commit history. This indicates that the branch is in a consistent state and has been synchronized with my local code
 
Branches may be compared and merged using GitHub in the web browser. Code from two committed branches compared side by side. When a branch is ready to be merged, the developer or any member of the team creates a pull request. In large, formal projects, a pull request can kick-off an approval workflow which requires a tester and approvers to sign-off before the branched code can be merged into the main branch. In small, less-formal projects, a developer can simply review the changes and merge the code. After the changes are merged, the source branch can be deleted or used later for additional changes.
 
After merging changes to the main branch, the new version can be deployed to your development workspace. If the workspace has Git integration enabled, you will see these changes in the workspace version control and you can synch them from the browser.
You have seen how Power BI can be used with version control and continuous integration and delivery tools. If your team uses Azure DevOps rather than GitHub, the experience will be similar. The CI/CD story for Power BI took several years to evolve but now that it is a reality, Power BI can participate in the full development lifecycle of an enterprise-scale solution.
Applying version control, CI/CD and DevOps with Power BI projects can range from simple to complex, with a few options and decision points. The right fit for your team will depend on factors such as the scale of your data solution, size of your team, and IT development culture in your organization. Microsoft provides addition guidance in this article: https://learn.microsoft.com/en-us/fabric/cicd/best-practices-cicd.






References:
[How to Connect GitHub To Power BI for Dynamic Analysis?](https://hevodata.com/learn/github-to-power-bi/#Prerequisites)
[Setting up a GitHub Repo and Power BI Project – Paul Turley's SQL Server BI Blog](https://sqlserverbi.blog/2025/01/30/setting-up-a-github-repo-and-power-bi-project/)
[Continuous Delivery & Version Control for Power BI – Paul Turley's SQL Server BI Blog](https://sqlserverbi.blog/2024/11/06/continuous-delivery-version-control-in-power-bi/)
[Setting up a GitHub Repo and Power BI Project – Paul Turley's SQL Server BI Blog](https://sqlserverbi.blog/2025/01/30/setting-up-a-github-repo-and-power-bi-project/)

[Power BI Source Control (End-to-End Guide) - Microsoft Fabric Community](https://community.fabric.microsoft.com/t5/Power-BI-Community-Blog/Power-BI-Source-Control-End-to-End-Guide/ba-p/4661267)