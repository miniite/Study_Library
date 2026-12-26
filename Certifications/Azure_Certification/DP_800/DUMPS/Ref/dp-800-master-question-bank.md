# DP-800 master question bank (grouped by topic)

## How to read this document

- Each topic is a section. Within it, the questions are listed in study-guide order.
- **Udemy questions (Q87 to Q186) are complete**: full question text, the correct answer, the explanation for the correct option, and the overall explanation. Incorrect options are left out, as requested.
- **Starttest Q1 to Q48 are complete**, except Q35, which is partial. Dropdown selections for Q25, Q27, Q28, Q35, Q37 and Q43 are inferred from the rationale or an earlier summary and flagged for verification. Q48 has an answer-key conflict: the screen marks A correct, but the rationale describes C. Q40's rationale was not captured (transcribed from the re-shared screenshots: full question, all options, correct answer and rationale where visible). **The other starttest, examtopics and certlibrary items are summary only.** Their full question text, options and explanations were not captured in the source documents, which hold only summaries. They are listed below each topic with the answer and source. To make them complete, the original screenshots need to be transcribed.
- Sources are third-party sites (Udemy, starttest.com, examtopics.com, certlibrary.com). None is verified as official Microsoft material.


## 1. Database projects, CI/CD and deployment

*9 complete Udemy questions, 1 complete starttest question, 2 summary-only items from other sources.*

#### 87. Udemy Set 1, Q1

**Question**

A data engineering team maintains a SQL Database Project in Azure DevOps for their SQL database in Microsoft Fabric. A developer has added a new column CustomerSegment NVARCHAR(50) NOT NULL to the dbo.Customers table in the project's .sql schema file. The team uses a CI/CD pipeline with the sqlpackage command-line tool to deploy changes. During the deployment to the production database, the pipeline fails with an error indicating a data loss risk because the existing table contains rows and the new column has no default value. Which change should the developer make to resolve this deployment failure while following recommended practices for SQL Database Projects?

**Correct answer:** Change the column definition in the .sql schema file to CustomerSegment NVARCHAR(50) NOT NULL DEFAULT ('Unassigned') and add a post-deployment script to update existing rows if needed.

**Explanation (correct option):** Adding a DEFAULT constraint to the column definition allows the sqlpackage command-line tool to add the new NOT NULL column to an existing table that already contains rows, because SQL Server will use the default value to populate the new column for all existing records. This approach follows recommended SQL Database Project practices by keeping the schema definition accurate in the .sql file while using a post-deployment script to handle any custom data migration logic.

**Overall explanation:** A declarative deployment fails when it cannot make a change without risking existing rows, and adding a non-nullable column to a populated table is the classic case. The engine has no value to place in the new column for rows that already exist, so the deployment is blocked rather than silently inserting nulls. Declaring a default alongside the not null constraint in the project's object definition resolves this, because the default supplies a value for every existing row as the column is added. Keeping that declaration in the schema file rather than in an ad hoc script preserves the declarative model, so the same result occurs in every environment. A post-deployment script can then apply more nuanced values where a single default is not sufficient.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects


#### 92. Udemy Set 1, Q6

**Question**

You are a data engineer at a financial services company. Your team is migrating database development workflows to use SQL Database Projects in Microsoft Fabric. A junior developer has created a new SDK-style SQL Database Project and added several table definitions. Before publishing to the Fabric workspace, the developer needs to validate that the project compiles without errors and produces the correct deployment artifact. Which command should the developer run from the project directory to build the SDK-style SQL Database Project and generate the deployment artifact?

**Correct answer:** dotnet build

**Explanation (correct option):** SDK-style SQL Database Projects leverage the .NET SDK build system, so dotnet build is the correct command to compile the project, validate the SQL object definitions, and generate the .dacpac deployment artifact in the bin/Debug or bin/Release output folder. This is the standard build command for SDK-style projects and aligns with modern .NET tooling used in CI/CD pipelines.

**Overall explanation:** SDK-style database projects build with the standard .NET tooling, which is what makes them portable across build agents and operating systems. Running the build command compiles every object script, resolves references between objects, and fails the build when a reference cannot be satisfied, which catches a large class of errors before deployment. The output is a data-tier application package that represents the desired state of the database at that commit. Deployment is a separate action performed later by the packaging command-line tool against a target connection, using the package the build produced. Keeping build and publish as distinct steps is what allows a single validated artifact to flow through multiple environments.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects


#### 99. Udemy Set 1, Q13

**Question**

You are a data engineer at a retail company managing a SQL Database Project in Azure DevOps. Your team needs to maintain a reference table called dbo.ProductCategories that contains a fixed set of category values (e.g., Electronics, Clothing, Furniture). This data must be consistently deployed across Development, Staging, and Production environments as part of your CI/CD pipeline, and any changes to the category values must be tracked in source control. Which approach should you use to manage this reference data within the SQL Database Project?

**Correct answer:** Create a post-deployment script (PostDeploymentScript.sql) that uses MERGE statements to insert or update the reference data, and include this script in the SQL Database Project so it is committed to source control alongside the schema objects.

**Explanation (correct option):** Post-deployment scripts in a SQL Database Project are specifically designed to handle data operations such as seeding reference or static data. By using a MERGE statement inside a PostDeploymentScript.sql file that is part of the project, the data is version-controlled in source control alongside schema objects and is automatically executed at the end of every deployment, ensuring consistency across all environments.

**Overall explanation:** Reference data that must exist identically in every environment belongs in the project alongside the schema, not in a manual script run by hand. Database projects support a post-deployment script that runs after the schema has been applied, which is where seed and lookup data is placed. Writing the seeding logic as a merge makes the script idempotent, so a repeated deployment converges on the intended set of rows instead of inserting duplicates or failing. Because the script is a file in the project, changes to the reference values move through pull requests and carry the same review history as any schema change. This keeps development, staging, and production consistent with no manual intervention.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects


#### 102. Udemy Set 1, Q16

**Question**

A data engineering team is building a CI/CD pipeline for a SQL Database Project in Azure DevOps. The project contains stored procedures, views, and table definitions. The team wants to implement a testing strategy that validates individual stored procedures in isolation, using mock data and without deploying to a shared environment. They also want to ensure that after a full deployment to a staging environment, the integrated components work together correctly before promoting to production. Which combination of testing approaches should the team implement to meet both requirements?

**Correct answer:** Use tSQLt unit tests executed during the build stage against a LocalDB or containerized SQL instance to test stored procedures in isolation, and use post-deployment integration tests executed against the staging environment to validate end-to-end data flows.

**Explanation (correct option):** A dedicated unit testing framework supports fake tables and mock objects, which isolates a single procedure from shared state during the build stage. Running integration tests afterwards against a deployed staging environment then validates that the objects work together, which satisfies both stated requirements.

**Overall explanation:** A layered testing strategy separates fast, isolated verification from slower, environment-wide verification. Unit tests for database objects run during the build stage against a lightweight local or containerized instance, using a framework that can substitute fake tables and mock dependencies so a single procedure is exercised without any shared state. Integration tests run after the package has been deployed to a staging environment that mirrors production, confirming that procedures, views, and tables behave correctly together and against realistic data volumes. Running unit tests against production or replacing structured tests with manual queries breaks the isolation and repeatability that a pipeline depends on. Placing each test type at the stage where it gives the fastest useful signal is the pattern being assessed.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects


#### 112. Udemy Set 2, Q1

**Question**

A data engineering team maintains a SQL Database Project in Azure DevOps to manage schema changes for a Microsoft Fabric SQL database. A developer has added a new table called SalesMetrics to the project and modified an existing stored procedure. The team uses a CI/CD pipeline to deploy changes. After committing the changes to the main branch, the pipeline runs successfully, but the developer notices that the SalesMetrics table does not exist in the target database after deployment. Which action should the developer take to resolve this issue?

**Correct answer:** Verify that the .sql file defining the SalesMetrics table is included in the SQL Database Project (.sqlproj) file and that the build output includes the table definition before redeploying.

**Explanation (correct option):** If a new .sql file is created in the project folder but not properly included in the .sqlproj file, the build will not compile that object, and the DACPAC will not contain the table definition. Verifying that the file is referenced in the project and that the DACPAC build output includes SalesMetrics directly addresses the root cause of the missing table after a successful pipeline run.

**Overall explanation:** A declarative project deploys exactly what its compiled package contains, so an object missing after a successful run almost always means it was never compiled. Every database object is represented by a file, and that file must be included in the project so the build picks it up; a file added to the folder but not to the project is silently ignored. Confirming inclusion and then inspecting the build output verifies that the object is present before another deployment is attempted. This also explains why the pipeline reported success: nothing failed, because from the package's point of view the object did not exist. Treating the package rather than the source folder as the source of truth for what will deploy avoids this class of surprise.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects


#### 121. Udemy Set 2, Q10

**Question**

You are a data engineer at a financial services company. Your team is migrating database development workflows to use SQL Database Projects in Visual Studio Code with the SQL Database Projects extension. You need to create a new SQL Database Project that supports modern .NET SDK-style project files, allows cross-platform builds without requiring a full SQL Server installation, and integrates with your Azure DevOps CI/CD pipeline. When you initialize the project, which project file format should you select to meet these requirements?

**Correct answer:** An SDK-style .sqlproj file that references the Microsoft.Build.Sql SDK in the project header, enabling NuGet-based dependency management and cross-platform MSBuild support.

**Explanation (correct option):** The SDK-style .sqlproj file references the Microsoft.Build.Sql SDK in the project header (e.g., &lt;Project Sdk="Microsoft.Build.Sql/x.x.x"&gt;), which enables NuGet-based package management, cross-platform MSBuild builds, and seamless integration with Azure DevOps pipelines without requiring a local SQL Server or Visual Studio installation. This is the recommended modern format for SQL Database Projects and is explicitly supported in both Visual Studio Code with the SQL Database Projects extension and VS Code.

**Overall explanation:** SDK-style database projects declare a build SDK in the project header, which shifts dependency resolution to package references instead of locally installed developer tooling. That change is what makes the project buildable on Linux, macOS, or Windows agents using the standard command-line tooling, with no database engine installed on the agent. The format also supports package references to other projects or shared schemas, which helps when several databases share common object definitions. Continuous integration pipelines benefit directly, because a build agent needs only the runtime and the referenced packages to compile the project and produce a deployment package. This is the current recommended format for new database projects and the one to select when cross-platform builds are a requirement.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects


#### 123. Udemy Set 2, Q12

**Question**

A data engineering team uses a SQL Database Project in Azure DevOps to manage schema changes for their Azure SQL Database. A junior engineer recently connected directly to the production database and added a new index and modified a stored procedure without updating the SQL Database Project source files. The team lead wants to identify these out-of-band changes before the next CI/CD pipeline deployment overwrites them. Which sqlpackage action should the team lead run against the production database to specifically identify changes made directly to the database that are not reflected in the SQL Database Project?

**Correct answer:** Run sqlpackage /Action:DriftReport targeting the production database to generate an XML report that lists schema objects modified directly in the database since the last deployment, without making any changes to the database.

**Explanation (correct option):** sqlpackage /Action:DriftReport is specifically designed to detect schema drift — it compares the registered schema baseline (from the last deployment) against the current state of the target database and produces an XML report of changes made directly to the database outside of the deployment pipeline. It does not alter the database and is the purpose-built tool for this exact scenario.

**Overall explanation:** Schema drift is the divergence between what a project declares and what a target database actually contains, and it arises whenever someone changes the database directly. Deploying over drift silently discards those changes, so a team needs to detect and review them before the next release runs. The packaging tool provides a dedicated drift report action that compares the current database state against the snapshot recorded at the last registered deployment and outputs the differences. Reviewing that report lets the team decide which changes to bring back into the project and which to discard deliberately. Running it as a routine step before deployment turns an invisible risk into a reviewable artifact.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects


#### 149. Udemy Set 3, Q13

**Question**

A SQL Database Project for a Microsoft Fabric SQL database is already committed to Azure Repos and reviewed through pull requests. The team now wants a continuous integration pipeline that verifies every pull request compiles and that publishes a versioned artifact which the release stage can later deploy without rebuilding. Which pipeline configuration meets these goals?

**Correct answer:** Build the project so that it produces a data-tier application package, then publish that package as a pipeline artifact for the release stage to consume.

**Explanation (correct option):** Building the project compiles every object script and fails the run if references or syntax are invalid, which is the verification the team wants. Publishing the resulting package as an artifact lets the deployment stage apply exactly the version that was validated.

**Overall explanation:** Continuous integration for a declarative database project has two jobs: prove the schema compiles and produce something immutable for later stages to deploy. The build step resolves every reference across tables, views, and procedures and fails fast when an object depends on something that no longer exists, which catches a large class of errors before review completes. The output is a data-tier application package that represents the desired state of the database at that commit. Publishing it as a pipeline artifact separates build from release, so the same validated package flows through staging and production without being recompiled from possibly changed source. This build-once, deploy-many pattern is the recommended shape for database delivery.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects


#### 177. Udemy Set 4, Q16

**Question**

The same team now needs a control on the deployment side: after the continuous integration build produces a validated artifact, the stage that deploys to the production database must not execute until a named release manager approves it, and the identity used for that deployment must be scoped to production only. Which Azure DevOps configuration should be used?

**Correct answer:** Define a pipeline environment representing production, add an approval check naming the release manager, and target the deployment job at that environment using a service connection scoped to production.

**Explanation (correct option):** Approval checks are evaluated when a job targets the environment, so the run pauses until the named approver responds. Scoping the service connection to production keeps the deployment credentials separate from those used by lower environments.

**Overall explanation:** Source control policies and deployment gates protect different boundaries and are configured in different places. Once a change has merged and a build has produced an artifact, the remaining risk is where that artifact is applied, which is what pipeline environments are designed to represent. Attaching an approval check to the environment causes any job targeting it to pause and notify the nominated approvers, and the run resumes only after a response is recorded, giving an auditable trail of who authorized the release. Additional checks such as business hours windows or required templates can be layered onto the same environment. Pairing the environment with a service connection whose permissions cover only production also keeps a compromised lower-environment credential from reaching the production database.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects


#### Starttest Q18 (starttest.com, ITD version)

**Question**

You have a SQL database project in Visual Studio and an SSDT SQL Server unit test project. A generated C# test method named Test1 executes a stored procedure named dbo.Procedure1. The stored procedure raises an exception with severity 16 and state 1 for the tested input. The current unit test fails when the exception is raised. You need to configure the unit test to pass only when the expected database exception occurs. What should you do?

**Options**

- A. Add a Scalar Value test condition to Test1.
- B. Add an ExpectedSqlException attribute to Test1.
- C. Add a post-test script to Test1.
- D. Add a Row Count test condition to Test1.

**Correct answer:** B

**Rationale (shown on screen):** The correct action is to add an ExpectedSqlException attribute because the test should pass only when the stored procedure raises the expected SQL exception. Scalar Value and Row Count test conditions validate returned results, not expected exceptions, and a post-test script runs after the test action rather than defining the expected failure condition.

Screen result: A, C and D marked incorrect; B marked correct. Objective: 2.3 Implement CI/CD by using SQL Database Projects.

### Summary-only items (starttest, examtopics, certlibrary)

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 57 | starttest Q57 | GitHub Actions deployment steps | sqlpackage Publish to deploy; dotnet test for integration tests | Rationale used |
| 60 | starttest Q60 | Schema drift reconciliation | Compare Database1 to Project1; apply only Column1 to the project; build; publish after approval |  |

## 2. Source control, branches and pull requests

*3 complete Udemy questions, 2 complete starttest questions, 1 summary-only item from other sources.*

#### 128. Udemy Set 2, Q17

**Question**

A data engineering team is using SQL Database Projects in Visual Studio Code with the SQL Database Projects extension to manage schema changes for a Microsoft SQL database in Microsoft Fabric. Two developers, Alice and Bob, are working on separate feature branches. Alice modifies the dbo.SalesOrders table to add a DiscountAmount column, and Bob modifies the same table to add a TaxAmount column. Both developers submit pull requests to merge their changes into the main branch. Alice's pull request is merged first. When Bob attempts to complete his pull request, a merge conflict is detected in the dbo.SalesOrders.sql file. What is the recommended approach for Bob to resolve this conflict before his pull request can be merged?

**Correct answer:** Bob should rebase or merge the latest main branch into his feature branch, manually edit the conflicting dbo.SalesOrders.sql file to include both the DiscountAmount and TaxAmount column definitions, verify the project builds successfully, and then push the resolved changes to update his pull request.

**Explanation (correct option):** The recommended approach is to integrate the latest main branch into the feature branch (via rebase or merge), manually resolve the conflict by editing the SQL file to include both column definitions, confirm the project compiles without errors, and push the updates. This follows standard Git-based CI/CD practices for SQL Database Projects and ensures that all schema changes from both developers are preserved before the pull request is completed.

**Overall explanation:** Merge conflicts in a database project behave exactly like conflicts in any other source file, because the schema is stored as text. The developer whose branch is behind updates it with the latest state of the target branch through a merge or a rebase, which surfaces the conflict locally where it can be resolved. Resolving means editing the object definition so that both intended changes are present, since the goal is a table carrying both new columns rather than one replacing the other. Building the project afterwards is essential, because a syntactically resolvable conflict can still leave an object that no longer compiles. Pushing the resolved branch updates the pull request so validation and review can complete.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects


#### 146. Udemy Set 3, Q10

**Question**

A data engineering team has created a SQL Database Project in Visual Studio Code for a Microsoft SQL database in Microsoft Fabric. The project folder now contains a project file and the object definition scripts extracted from the database. The team wants schema changes to be reviewed through pull requests and eventually deployed by an automated pipeline. Which action should the team perform first?

**Correct answer:** Initialize a Git repository in the project folder, commit the project file and object scripts, and publish the repository to a remote such as Azure Repos.

**Explanation (correct option):** Version control has to exist before branching, pull requests, or automated builds are possible. Committing the project file together with the object scripts makes the schema itself the reviewable artifact.

**Overall explanation:** A SQL Database Project turns database schema into a set of declarative files, which only becomes useful once those files live in version control. Initializing a repository in the project folder and committing the project file along with every object script establishes the baseline that later work depends on. Publishing that repository to a remote such as Azure Repos then makes the history shared, which is what enables branches, pull requests, and reviewer assignment. Automated builds and deployment gates are configured afterwards, because a pipeline checks out a repository as its first step. Sequencing these steps correctly is the point of this objective.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects


#### 168. Udemy Set 4, Q7

**Question**

A team stores a SQL Database Project in Azure Repos. Changes to files under the folder that holds financial schema objects must be reviewed by the Finance Data Governance group before they can merge into main, and the continuous integration build must run automatically on every pull request that targets main. Which combination of Azure DevOps configurations meets these requirements with the least administrative effort?

**Correct answer:** Apply a branch policy to main that requires a minimum number of reviewers, add an automatic reviewer rule scoped to the financial schema path naming the Finance Data Governance group, and configure the build validation policy so the pipeline runs on pull requests targeting main.

**Explanation (correct option):** Branch policies attach the rules to the protected branch itself, so every pull request into main inherits them. Scoping the automatic reviewer rule to a path applies the governance requirement only to the folder that needs it, and build validation ties the pipeline run to the pull request.

**Overall explanation:** Branch policies are the enforcement point for anything that must happen before code enters a protected branch. A minimum reviewer policy establishes that pull requests cannot complete without approval, and an automatic reviewer rule adds specified people or groups as required reviewers when a pull request touches a matching path, which is how a folder-level governance rule is expressed without restricting the whole repository. Build validation attaches a pipeline to the same policy set so the project is compiled and verified against the merged result before completion is permitted. Because all three settings live on the branch, they apply uniformly regardless of who creates the pull request and require no per-change administration. Choosing branch-level enforcement over notification or repository fragmentation is the design point here.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects


#### Starttest Q2 (starttest.com, ITD version)

**Question**

You have a SQL Database Project named Project1 in a GitHub repository. Each database object is stored in a separate .sql file, and pull requests to main run dotnet build. A pull request merged Column1 into Tables/Table1.sql. Another developer's feature branch adds Column2 to the same file. Git reports a merge conflict when the feature branch is updated from main. You need to prepare the feature branch for pull-request review. The solution must meet the following requirements: preserve both column changes; keep the change isolated in the feature branch; validate the resolved project model. Which sequence should you use?

**Options**

- A. Merge the feature branch directly into main, publish the .dacpac, push main, and rerun the pull request.
- B. Commit Tables/Table1.sql with the conflict markers, publish the .dacpac, push the branch, and rerun the pull request.
- C. Pull main into the feature branch, keep only the feature branch version of Tables/Table1.sql, commit the file, and rerun the pull request.
- D. Pull main into the feature branch, edit Tables/Table1.sql to keep both changes, commit the resolved file, and run dotnet build.

**Correct answer:** D

**Rationale (shown on screen):** The correct sequence pulls main into the feature branch, resolves the conflicting .sql file so both schema changes remain, commits the resolved file, and runs dotnet build to validate the model. Keeping only one version discards a schema change, merging directly into main bypasses the feature-branch pull-request flow, and committing conflict markers leaves the project in an invalid state.

Screen result: A, B and C marked incorrect; D marked correct. Objective: 2.3 Implement CI/CD by using SQL Database Projects.

#### Starttest Q3 (starttest.com, ITD version)

**Question**

You have an SDK-style SQL Database Project named Project1 in a GitHub repository. The local repository is on the main branch, and the remote repository is named origin. The definition for dbo.Table1 is stored in Tables/Table1.sql. You plan to add Column1 to dbo.Table1. You need to create the source-control workflow for the schema change. The solution must meet the following requirements: isolate the change from main; make the change available for pull-request review. Which commands should you run? Drag each command to the correct target. Each command may be used once, more than once, or not at all. Commands: dotnet build; git checkout -b feature/add-column1; git pull origin main; git push origin feature/add-column1; git status; sqlpackage Extract.

**Answer area (targets)**

- Before editing Tables/Table1.sql: git checkout -b feature/add-column1
- After committing the change: git push origin feature/add-column1

**Rationale (shown on screen):** The correct workflow creates a feature branch before editing the schema file and then pushes the committed branch to origin so the change can be reviewed in a pull request. git pull origin main updates a branch but does not isolate the change, git status only reports the working tree state, dotnet build validates the project but does not publish a branch, and sqlpackage Extract creates project artifacts from a database rather than preparing a pull request.

Verify this: the first drop zone was not visible in the screenshots, and the answer is taken from the rationale. Objective: 2.3 Implement CI/CD by using SQL Database Projects.

### Summary-only items (starttest, examtopics, certlibrary)

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 83 | certlibrary Q6 | Update the feature branch from main, then open a pull request | git fetch origin; git merge origin/main; gh pr create | Possible repeat of starttest Q3 |

## 3. Copilot and AI-assisted development tools

*5 complete Udemy questions, 6 complete starttest questions, 1 summary-only item from other sources.*

#### 89. Udemy Set 1, Q3

**Question**

A data engineer at Contoso is working in Microsoft Fabric and wants to use Copilot to assist with writing T-SQL queries inside a SQL database item. The engineer opens the SQL query editor but finds that the Copilot pane is not available. The workspace is assigned to a paid F4 capacity in a supported region. Which action must be completed first to make Copilot available in the Microsoft Fabric SQL query editor?

**Correct answer:** Ensure that a Fabric administrator has enabled the "Users can use Copilot and other features powered by Azure OpenAI" tenant setting in the Fabric Admin portal.

**Explanation (correct option):** Microsoft Learn documents that enabling Copilot in Fabric is done in the Fabric admin portal by turning on the tenant setting "Users can use Copilot and other features powered by Azure OpenAI" (optionally scoped to security groups, and optionally delegated to capacity administrators). Until that setting permits the user, Copilot does not surface in the SQL query editor.

**Overall explanation:** Copilot features in Microsoft Fabric are gated at the tenant level before any user-facing surface exposes them. An administrator enables "Users can use Copilot and other features powered by Azure OpenAI" in the Fabric admin portal, and until that happens the assistant does not appear in the SQL query editor regardless of a user's own permissions or workspace role. The workspace must also sit on a paid capacity of F2 or higher (P1 or higher), because Copilot consumption is billed against capacity units and trial SKUs are not supported. If the capacity's region sits outside the US or the EU data boundary, the separate cross-geo processing tenant setting must also be enabled. Note that the assistant embedded in the Fabric SQL query editor is Microsoft Copilot in Fabric, not GitHub Copilot; GitHub Copilot is a separate product used in IDEs such as Visual Studio Code. Troubleshooting a missing Copilot entry point therefore starts with tenant settings and capacity, not with licences for a different product.

*Domain (Udemy):* Design SQL solutions with AI-assisted tools


#### 114. Udemy Set 2, Q3

**Question**

A data engineer at a financial services company is using Microsoft Fabric's Copilot feature to generate T-SQL queries against a SQL database in Microsoft Fabric. The database contains tables with sensitive customer financial data, including personally identifiable information (PII). A security review is required before the team can proceed. Which security concern should the engineer prioritize reporting to the security team regarding the use of Copilot in this context?

**Correct answer:** The natural language prompts and schema metadata submitted to Copilot may be sent to Microsoft's AI backend services, meaning sensitive table names, column names, and query context could leave the organizational boundary.

**Explanation (correct option):** When a user submits natural language prompts to Copilot in Microsoft Fabric, schema metadata such as table names, column names, and contextual information about the data model may be transmitted to Microsoft's AI backend to generate SQL. In environments with sensitive or regulated data such as PII in financial services, this data egress represents a genuine and documented security concern that must be reviewed against data residency, compliance, and privacy policies.

**Overall explanation:** The security consideration specific to assistant features is what leaves the trust boundary, not what the assistant is permitted to read. Natural language prompts and the schema metadata supplied as context are transmitted to the service that generates the response, so table names, column names, and query fragments describing sensitive data travel outside the workspace. The assistant continues to honour existing permissions, so it cannot return rows a user could not query directly, but metadata exposure is a separate concern from row access. Organizations working with regulated data should therefore review the service's data handling commitments and the tenant-level settings that govern where and whether these features are enabled. Framing the review around the metadata boundary is what makes the security discussion accurate.

*Domain (Udemy):* Design SQL solutions with AI-assisted tools


#### 131. Udemy Set 2, Q20

**Question**

You are a data engineer at a retail company using Microsoft Fabric. Your team is developing T-SQL queries against a SQL database in Microsoft Fabric using GitHub Copilot in Visual Studio Code. You want GitHub Copilot to consistently generate SQL code that follows your organization's standards, such as always using explicit column names instead of SELECT *, adding error handling with TRY...CATCH blocks, and following a specific naming convention for aliases. You want these standards applied automatically across all developers working in the repository without requiring each person to re-enter instructions in every Copilot chat session. Which approach should you use to implement these persistent, repository-level coding standards for GitHub Copilot?

**Correct answer:** Create a .github/copilot-instructions.md file in the repository root that documents your SQL coding standards, which GitHub Copilot will automatically use as context when generating code suggestions for all developers working in that repository.

**Explanation (correct option):** The .github/copilot-instructions.md file is the designated GitHub Copilot instruction file that provides persistent, repository-level context to GitHub Copilot. When this file exists in the repository, Copilot automatically incorporates its contents as background instructions for all developers working in that repository, ensuring consistent code generation without manual re-entry of standards.

**Overall explanation:** Coding standards applied to an assistant are most reliable when they live with the code rather than in each developer's habits. A repository instruction file is read automatically when the assistant is used within that repository, so the standards apply to everyone who clones it without any individual configuration. Because the file is version controlled, changes to the standards are proposed, reviewed, and merged in exactly the same way as changes to the schema itself. Instructions written as concrete and checkable rules produce far more consistent results than general aspirations, so requirements such as explicit column lists and a specific error handling pattern should be stated directly. Generated code still needs review, since the instructions guide the assistant rather than constrain it absolutely.

*Domain (Udemy):* Design SQL solutions with AI-assisted tools


#### 172. Udemy Set 4, Q11

**Question**

A developer wants GitHub Copilot to generate Transact-SQL that references the real tables, columns, and relationships of a SQL Server database, without pasting schema details into each chat prompt. Which action gives the assistant that awareness?

**Correct answer:** Connect the Copilot chat session to the SQL Server Model Context Protocol server endpoint so the assistant can retrieve schema metadata on demand.

**Explanation (correct option):** The protocol gives the assistant a defined channel through which it can request metadata about the connected database. Because the schema is fetched when it is needed, suggestions reflect the current objects rather than a copy that drifts out of date.

**Overall explanation:** The quality of generated Transact-SQL depends almost entirely on whether the assistant knows what the database actually contains. The Model Context Protocol standardizes how an assistant discovers and calls external context sources, and connecting a chat session to a database server endpoint lets it enumerate tables, columns, data types, and relationships while forming a response. Because that retrieval happens per request, the context stays current as the schema evolves and needs no manual maintenance. The result is code that references real objects rather than plausible-sounding invented ones, which is the difference between output that runs and output that fails on execution. Reviewing generated statements before running them remains necessary regardless of how good the supplied context is.

*Domain (Udemy):* Design SQL solutions with AI-assisted tools


#### 178. Udemy Set 4, Q17

**Question**

A team develops a SQL Database Project in Visual Studio Code and wants GitHub Copilot to help write migration scripts that follow the team's conventions, such as explicit column lists instead of wildcard projections, error handling around modifications, and a fixed alias naming style. The conventions must apply automatically for every developer who clones the repository, without anyone restating them in each chat session. Which approach should the team use?

**Correct answer:** Commit a custom instructions file to the repository so the conventions are supplied to Copilot automatically for everyone working in that repository.

**Explanation (correct option):** Instructions committed to the repository travel with the code, so every clone picks them up without individual configuration. Because they are version controlled, changes to the conventions are reviewed like any other change.

**Overall explanation:** Schema awareness and behavioural convention are separate concerns, and this one is about consistency of style across a team rather than knowledge of objects. A custom instructions file placed in the repository is read automatically when the assistant is used within that workspace, so its guidance applies to every contributor without individual setup. Keeping it in source control means the conventions are reviewed, versioned, and evolved through the same pull request process as the schema itself. Instructions should be written as concrete, checkable rules such as requiring explicit column lists or a specific error handling pattern, since vague guidance produces inconsistent results. Generated code still requires review, because the instruction file guides the assistant rather than constraining it.

*Domain (Udemy):* Design SQL solutions with AI-assisted tools


#### Starttest Q15 (starttest.com, ITD version)

**Question**

You have an MCP server named Server1 that runs in Azure Container Apps and connects to an Azure SQL database for an AI assistant. The container app has a system-assigned managed identity. The database contains the following tables: dbo.Cases and dbo.Comments (support case data); dbo.Connections (integration endpoint metadata); dbo.Secrets (agent tool credentials). You need to complete the MCP server configuration. The solution must meet the following requirements: avoid storing database credentials in the configuration; prevent tool calls from changing database state; block access to tables that store secrets or sensitive configuration. How should you configure Server1? Select the appropriate options in the answer area. Each correct selection is worth one point.

**Answer area (options and answers)**

- Authentication type: azure-identity (options shown: anonymous; api-key; azure-identity; sql-password)
- deniedTables: ["dbo.Connections", "dbo.Secrets"] (options shown: ["dbo.Cases", "dbo.Comments"]; ["dbo.Comments", "dbo.Connections"]; ["dbo.Connections", "dbo.Secrets"]; ["sys.objects", "INFORMATION_SCHEMA.TABLES"])
- Already set in the answer area: "allowedOperations": ["read"]; "maxRowsReturned": 1000; transport "stdio"; scope "https://database.windows.net/.def..."

**Rationale (shown on screen):** The completion uses azure-identity because the MCP server has a system-assigned managed identity and should authenticate to Azure SQL without stored credentials. It denies access to dbo.Connections and dbo.Secrets because those tables contain sensitive configuration and credentials, while the read-only operation setting prevents tool calls from changing database state. Password, API key and anonymous authentication do not meet the managed identity requirement, and denying case data, a mixed set of tables, or metadata views does not correctly block the sensitive application tables.

Verify this: the screens show the dropdown options, but the selected values for the authentication type and deniedTables were not visible after selection, so both answers are taken from the rationale. Objective: 2.1 Implement data security and compliance.

#### Starttest Q20 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 that contains customer PII. A developer uses GitHub Copilot in Visual Studio Code with the MSSQL extension. The developer has: an active connection to Database1; a T-SQL script open in the active editor tab; an exported query-output CSV open in another editor tab; migration scripts in the workspace that are not open; credentials referenced through environment variables. You need to identify which database-related content is technically in scope to be sent to GitHub Copilot for processing. The solution must account for content that may contain PII or regulated database metadata before policy review. Which three content types should you identify? Each correct answer presents part of the solution. Each correct selection is worth one point.

**Options**

- A. The active T-SQL script
- B. Table and column metadata from Database1
- C. Credentials stored in environment variables
- D. Migration scripts that are not open
- E. The open query-output CSV
- F. Current row data from tables referenced by the script

**Correct answers:** A, B, E

**Rationale (shown on screen):** The database-related content technically in scope includes the active T-SQL script, the open CSV file, and table and column metadata from the active database connection, because Copilot can use active editor content, open-file context, and connected database schema context. Current row data from referenced tables is not automatically identified as transmitted merely because a script references those tables. Environment-variable credentials should remain outside prompts and visible files, and migration scripts that are not open are not part of the open editor context described in the scenario.

Screen result: A, B and E marked correct; C, D and F marked incorrect. Objective: 1.4 Design and implement SQL solutions by using AI-assisted tools.

#### Starttest Q29 (starttest.com, ITD version)

**Question**

You have a GitHub repository that contains T-SQL scripts for an Azure SQL database. Developers have GitHub Copilot access. Their managed devices allow browser-based development tools but block local IDE installations. You need to enable a repository-based T-SQL development workflow. The solution must meet the following requirements: use GitHub Codespaces; provide Copilot Chat while developers edit the T-SQL scripts; avoid installing a local IDE. Which two actions should you perform? Each correct answer presents part of the solution.

**Options**

- A. Verify that GitHub Copilot and GitHub Copilot Chat are available in the codespace.
- B. Add the GitHub Copilot for Azure extension to the codespace.
- C. Create a codespace from the GitHub repository.
- D. Configure SSMS 22 with the AI Assistance workload on each device.
- E. Enable Copilot and Azure OpenAI features for Microsoft Fabric.

**Correct answers:** A and C

**Rationale (shown on screen):** The correct actions are to create a codespace from the GitHub repository and ensure GitHub Copilot and GitHub Copilot Chat are available in that codespace, because Codespaces provides a browser-based development environment for repository content. Configuring SSMS 22 requires a local IDE installation, which the managed devices do not allow. Fabric Copilot settings apply to Microsoft Fabric experiences, not GitHub Codespaces, and GitHub Copilot for Azure is not required for editing repository-based T-SQL scripts with Copilot Chat. Objective: 1.4 Design and implement SQL solutions by using AI-assisted tools.

#### Starttest Q33 (starttest.com, ITD version)

**Question**

You have a GitHub repository used for feature-branch T-SQL development. Developers use GitHub Copilot Chat in Visual Studio Code Agent mode. The workspace contains a .vscode/mcp.json file that is committed to the repository. Two SQL MCP endpoints are available: Endpoint1, a development Azure SQL database that contains masked sample data; and Endpoint2, a production Azure SQL database that contains customer data in a compliance boundary. Developers use Copilot only to understand object names, columns, and relationships. You need to configure the MCP connection for routine development. The solution must meet the following requirements: use the nonproduction database context; keep the connection attributable to the signed-in developer; avoid storing reusable secrets in the repository; grant only object-discovery capability. How should you configure the MCP connection? Select the appropriate options in the answer area. Each correct selection is worth one point.

**Answer area (options shown)**

- Endpoint: An API Management endpoint for production SQL; Both endpoints; Endpoint1; Endpoint2
- Permission scope: Create, read, update, and delete permissions; Database owner permissions; Metadata-only permissions; Read permissions on mapped tables

**Correct answer:** Endpoint1 and Metadata-only permissions. The selected dropdown values are not visible in the screenshots, but the rationale below confirms both answers.

**Rationale (shown on screen):** The correct configuration uses the development MCP endpoint and metadata-only permissions because routine AI-assisted development should use the masked, nonproduction database and the developers need only object names, columns, and relationships. Browser sign-in with Microsoft Entra ID keeps activity attributable to the developer and avoids storing reusable secrets in the committed configuration. The production endpoint, both endpoints, or a production API endpoint would expose compliance-scoped data during routine development, and read, write, or owner permissions exceed the object-discovery requirement. Objective: 1.4 Design and implement SQL solutions by using AI-assisted tools.

#### Starttest Q36 (starttest.com, ITD version)

**Question**

You have a Microsoft Fabric workspace named Workspace1 that contains Warehouse1, a Fabric warehouse exposed by a Fabric data agent named Agent1, and Lakehouse1, a Fabric lakehouse exposed by a Fabric data agent named Agent2. Visual Studio Code has GitHub Copilot Chat enabled in Agent mode. An Azure MCP Server connection also exposes an Azure SQL database named Database1. You need to configure the chat session to generate T-SQL by using live metadata only from Warehouse1. The solution must meet the following requirements: use MCP-based database context; prevent Copilot from using Lakehouse1 or Database1. How should you configure the chat session? To answer, select the appropriate options in the answer area.

**Answer area (options and answers)**

- MCP server option: Microsoft Fabric MCP Server (options shown: Azure MCP Server; Microsoft Fabric MCP Server; SQL MCP Server)
- Active tools: Enable only Agent1 (options shown: Disable all MCP tools; Enable only Agent1; Enable only Agent2; Enable only Database1)

**Correct answers:** Microsoft Fabric MCP Server and Enable only Agent1.

**Rationale (shown on screen):** The correct configuration uses the Microsoft Fabric MCP Server and enables only Agent1 because the chat session must use live metadata from the Fabric warehouse while excluding the lakehouse and Azure SQL database tools. SQL MCP Server and Azure MCP Server would provide the wrong database context for the Fabric warehouse scenario, enabling Agent2 would expose the lakehouse, enabling Database1 would expose the Azure SQL database, and disabling all MCP tools would prevent Copilot from using the required metadata context.

Screen result: the correct answers are shown in the solution panel; the selected dropdown values were not captured separately. Objective: 1.4 Design and implement SQL solutions by using AI-assisted tools.

#### Starttest Q37 (starttest.com, ITD version)

**Question**

You have a GitHub repository for an Azure SQL-backed application. The repository contains T-SQL stored procedures, a C# data-access layer that builds SQL queries from request data, and GitHub Actions workflows that run during pull requests. You plan to update the repository-wide GitHub Copilot instruction file. You need to add instruction statements that constrain Copilot output. The solution must meet the following requirements: generated data-access code must prevent SQL injection; database-change pull requests must complete automated security validation before merge. Which instruction statements should you add? To answer, drag the appropriate instruction statements to the correct expectations. Each instruction statement may be used once, more than once, or not at all.

**Instruction statements**

- Bind external values as SQL parameters.
- Validate inputs before composing SQL text.
- Prefer stored procedures for database access.
- Run validation after deployment workflows complete.
- Require pull-request workflows to complete security scans.

**Answer area (targets)**

- Data-access instruction: Bind external values as SQL parameters.
- Pull-request instruction: Require pull-request workflows to complete security scans.

**Rationale (shown on screen):** The correct data-access instruction is to bind external values as SQL parameters because parameterization directly addresses SQL injection risk in generated query-building code. The correct pull-request instruction is to require security scans before merge because the validation must complete during the pull-request workflow, not after deployment. Input validation alone is not sufficient to prevent SQL injection, preferring stored procedures does not directly constrain generated query values, and post-deployment validation occurs too late to satisfy the merge requirement.

Verify this: the drop zones were not visible in the screenshots, so the answers are taken from the rationale. Objective: 1.4 Design and implement SQL solutions by using AI-assisted tools.

### Summary-only items (starttest, examtopics, certlibrary)

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 82 | certlibrary Q4 | Copilot and PII policy in Codespaces | Ask Copilot Chat to generate the stored procedure from schema details only |  |

## 4. Vector data types, vector indexes and vector search

*9 complete Udemy questions, 2 summary-only items from other sources.*

#### 90. Udemy Set 1, Q4

**Question**

A developer has inherited a table in Azure SQL Database with a column that stores embeddings, but the documentation for the column is missing. Before writing retrieval code the developer must confirm the number of dimensions each stored vector holds and the base numeric type used to store its elements, using T-SQL rather than inspecting the application that populated the column. Which approach should the developer use?

**Correct answer:** Call VECTORPROPERTY on the column, requesting the dimension and base type properties.

**Explanation (correct option):** VECTORPROPERTY is the function provided specifically to report metadata about a vector value, including how many dimensions it carries and the numeric type of its elements. This answers both parts of the question directly in T-SQL.

**Overall explanation:** Working with vector columns requires knowing their shape, because a query vector whose dimensionality does not match the stored column cannot be compared. The vector property function exposes that metadata directly, reporting the declared dimension count and the base numeric type used for each element. Confirming dimensionality before generating query embeddings prevents a class of runtime errors that otherwise surface only when the first search runs. It is also useful when auditing storage cost, since dimension count multiplied by element width determines how much space each row consumes. Distinguishing the introspection function from the comparison and transformation functions in the same family is the point of this item.

*Domain (Udemy):* Design and implement intelligent search


#### 91. Udemy Set 1, Q5

**Question**

A data engineer at a retail company is building a semantic product search feature using Microsoft Fabric. Product descriptions have been converted into vector embeddings and stored in a SQL database in Microsoft Fabric table called ProductCatalog, which includes a DescriptionVector column of type VECTOR. A user submits a search query that has also been converted into a vector embedding. The engineer needs to retrieve the top 10 products whose descriptions are most semantically similar to the search query, using approximate nearest neighbor search for performance at scale. Which T-SQL approach should the engineer use?

**Correct answer:** Use the VECTOR_SEARCH table-valued function, supplying TABLE, COLUMN, SIMILAR_TO and METRIC, and issue the query as SELECT TOP (10) WITH APPROXIMATE ... ORDER BY distance to leverage the DiskANN vector index.

**Explanation (correct option):** Microsoft Learn documents VECTOR_SEARCH as the table-valued function that performs approximate nearest neighbour search using a DiskANN vector index, with the arguments TABLE, COLUMN, SIMILAR_TO and METRIC. For vector indexes created with the latest version, the number of neighbours is requested with SELECT TOP (N) WITH APPROXIMATE and the query must include ORDER BY on the returned distance column in ascending order. The deprecated TOP_N parameter is retained only for earlier index versions and raises error Msg 42274 against a latest-version index.

**Overall explanation:** Retrieving the closest vectors at scale calls for a function that can use the underlying vector index rather than one that computes a distance for every candidate row. Microsoft Learn documents VECTOR_SEARCH as the table-valued function for approximate nearest neighbour search over a DiskANN vector index; it takes TABLE, COLUMN, SIMILAR_TO and METRIC, and returns the table's columns plus a generated distance column. With latest-version vector indexes the number of neighbours is expressed as SELECT TOP (N) WITH APPROXIMATE, an ORDER BY on the distance column in ascending order is mandatory, and the older TOP_N argument is deprecated and raises an error. A scalar distance function such as VECTOR_DISTANCE remains valuable for comparing two specific vectors or for reranking a small shortlist, but placing it in an ORDER BY forces an exact kNN scan and defeats the index. Normalisation and property inspection address different problems entirely.

*Domain (Udemy):* Design and implement intelligent search


#### 97. Udemy Set 1, Q11

**Question**

A data engineer at a retail company is designing a semantic search solution using Microsoft Fabric. The solution will store product embeddings generated by Azure OpenAI Service, where each embedding vector has 1,536 dimensions. The engineer needs to create a table in a SQL database in Microsoft Fabric to store these vectors and enable efficient similarity searches. Which approach correctly defines the vector column and an appropriate index to support this requirement?

**Correct answer:** Define the column using the VECTOR(1536) data type and create a vector index using CREATE VECTOR INDEX with the DISKANN index type on the column.

**Explanation (correct option):** Microsoft Fabric's SQL database in Microsoft Fabric and SQL database support the native VECTOR(n) data type, where n specifies the number of dimensions (up to 1,998), making VECTOR(1536) the appropriate declaration for text-embedding-3-large or similar 1,536-dimension embeddings from Azure OpenAI Service. The DISKANN (Disk-based Approximate Nearest Neighbor) algorithm is the supported vector index type in Microsoft Fabric for performing efficient approximate nearest neighbor (ANN) similarity searches at scale.

**Overall explanation:** Storing embeddings efficiently requires a purpose-built type rather than a generic string or binary column. The vector data type holds a fixed-length array of floating point values, and its declared length must match the dimensionality the embedding model emits so that inserts are validated at write time. Similarity search over a large collection then needs an index, because scanning and scoring every stored vector becomes prohibitively slow as row counts grow. Creating a disk-based approximate nearest neighbour index over the vector column gives sub-linear lookup at the cost of a small, tunable loss in recall. Getting the type declaration and the index type right together is what makes the solution both valid and scalable.

*Domain (Udemy):* Design and implement intelligent search


#### 137. Udemy Set 3, Q1

**Question**

A catalogue table in Azure SQL Database has a DiskANN vector index over its embedding column that was created with an earlier vector index version. A new search screen must return the nearest neighbours only among products in a single category, and that category accounts for well under one percent of the rows. Testing shows the approximate search returns very few results, or sometimes none, for these queries even though qualifying products exist. What explains this, and what is the recommended fix?

**Correct answer:** With earlier vector index versions the WHERE predicate is applied only after the vector search has returned its neighbours, so a highly selective filter removes almost all of them; recreating the index at the latest version enables iterative filtering, which applies the predicate during the search.

**Explanation (correct option):** Microsoft Learn states that with earlier vector index versions, relational predicates were applied after vector search returned a fixed number of nearest neighbours (post-filtering only), so queries could return fewer rows, or no rows, if the initial neighbours did not satisfy the filter, even when qualifying rows existed. The documented remedy is to migrate to the latest version, where predicates are applied during the vector search process and the engine keeps searching until enough qualifying rows are found.

**Overall explanation:** Approximate vector search and selective filtering interact badly under earlier vector index versions, and understanding why determines the fix. Microsoft Learn describes those earlier versions as post-filtering only: the index explores a neighbourhood of the query vector across the whole collection, returns a fixed number of nearest neighbours, and only then applies the WHERE predicate. When the predicate removes almost every candidate, few or no rows survive and the result set is far smaller than requested even though qualifying rows exist. The documented remedy is to recreate the index at the latest version, which introduces iterative filtering: predicates are evaluated during the vector search process and the engine keeps searching until it finds enough qualifying rows or exhausts the search space, so TOP (N) values no longer have to be oversampled by guesswork. Latest-version indexes are also optimizer-driven, so the engine can switch between a DiskANN seek and an exact kNN scan on its own when that is cheaper. Falling back to an exact search over the filtered subset remains a valid workaround while an index is still on an earlier version.

*Domain (Udemy):* Design and implement intelligent search


#### 139. Udemy Set 3, Q3

**Question**

A team is choosing an embedding model for a semantic search feature in Azure SQL Database. One candidate produces 3,072-dimension vectors and another produces 1,536-dimension vectors with only marginally lower measured relevance on the team's labelled query set. The table will hold roughly forty million rows. Which consideration should drive the decision, and what follows from it?

**Correct answer:** Choose the smaller model, because vector storage and index size scale with dimension count multiplied by row count, and the measured quality difference does not justify doubling that cost.

**Explanation (correct option):** Each additional dimension is stored for every row, so doubling dimensionality roughly doubles the space the column and its index consume across forty million rows. When the labelled evaluation shows only a marginal quality difference, the smaller vector is the better engineering trade.

**Overall explanation:** Vector size is a first-order design decision because its cost is multiplied by every row in the table. The storage a vector column consumes is determined by the dimension count and the width of each element, so a model that emits twice as many dimensions roughly doubles both the column and the index that supports similarity search. At tens of millions of rows that difference translates into real memory and input-output pressure during search, which shows up as latency. The counterweight is retrieval quality, and the only sound way to weigh it is a measured comparison on a labelled query set rather than an assumption that larger is better. Declaring the column dimension to match the chosen model is then mandatory, since a mismatch is rejected at insert time.

*Domain (Udemy):* Design and implement intelligent search


#### 141. Udemy Set 3, Q5

**Question**

A catalogue table in Azure SQL Database holds twenty million embeddings and must return the ten nearest neighbours for a query vector within a strict latency budget. The team accepts that a small proportion of true nearest neighbours may occasionally be missed. Which retrieval approach should be configured?

**Correct answer:** Approximate nearest neighbour search using a vector index built over the embedding column.

**Explanation (correct option):** An approximate index navigates a structure that visits only a small fraction of the stored vectors, so query time grows far more slowly than the row count. The accepted trade is a small, tunable loss of recall relative to an exhaustive scan.

**Overall explanation:** Vector retrieval offers a deliberate choice between exhaustive and approximate search, and the right answer depends on corpus size and latency tolerance. Exhaustive search evaluates the distance to every stored vector and therefore returns the true nearest neighbours, but its cost is proportional to the number of rows. Approximate search uses a purpose-built vector index that organizes vectors so a query can converge on close neighbours after examining a small fraction of them, which keeps latency roughly stable as the table grows. The price is that a small number of true neighbours may be missed, an effect that is measurable as recall and adjustable through index and query parameters. Reserving exhaustive search for small tables and for measuring the recall of the approximate configuration is the usual practice.

*Domain (Udemy):* Design and implement intelligent search


#### 157. Udemy Set 3, Q21

**Question**

Before rolling out a new embedding model, a data engineering team wants to measure how much ranking quality their production approximate vector search in Azure AI Search is losing. They plan to build a small evaluation index containing roughly 20,000 document chunks and to compute the exact set of true nearest neighbours for a fixed list of test queries, so that production results can be compared against it. Which vector search configuration should they use for the evaluation index?

**Correct answer:** Exhaustive k-nearest neighbour search, which compares the query vector against every vector in the index.

**Explanation (correct option):** Exhaustive search returns the true nearest neighbours by definition, which is exactly what a recall baseline requires. At twenty thousand vectors the linear scan cost is acceptable because the index is used for measurement rather than production traffic.

**Overall explanation:** Recall for an approximate index can only be expressed relative to the exact answer, so evaluation work needs a configuration that produces that exact answer. Exhaustive k-nearest neighbour search performs a full linear scan and therefore returns the definitive closest vectors for every query, at a cost proportional to the number of vectors stored. That cost is prohibitive for production traffic on millions of documents but entirely reasonable for a deliberately small evaluation set queried a fixed number of times. Comparing the production result list against this baseline yields a recall figure that can then be traded off against latency and memory settings. Knowing that exhaustive search has a legitimate role as a measurement tool, not just as a naive default, is what separates this item from the production sizing decision.

*Domain (Udemy):* Design and implement intelligent search


#### 165. Udemy Set 4, Q4

**Question**

A team retrieving document chunks from a SQL database in Microsoft Fabric observes that results are poor for some queries. Investigation shows the retrieval code computes Euclidean distance, while the embedding model in use was trained so that semantic similarity is expressed by the angle between vectors rather than their magnitude, and the stored vectors have not been normalized. What should the team change so that retrieval ranks candidates correctly?

**Correct answer:** Compute cosine distance instead, or normalize the vectors to unit length before applying a magnitude-sensitive measure.

**Explanation (correct option):** Cosine distance compares direction and is unaffected by vector magnitude, which is what the model's training assumes. Normalizing to unit length makes Euclidean distance rank identically to cosine, so either change restores correct ordering.

**Overall explanation:** The distance measure used at query time has to match the geometry the embedding model was trained under, or the ranking it produces will not reflect semantic similarity. Most text embedding models are trained so that meaning is encoded in the direction of the vector, which makes cosine similarity the appropriate comparison and leaves magnitude irrelevant. A magnitude-sensitive measure such as Euclidean distance can then rank a longer or more emphatic passage as distant even when its meaning is close. Normalizing every vector to unit length removes magnitude from the comparison entirely, after which Euclidean distance and cosine distance produce the same ordering. Choosing the measure deliberately, and applying it consistently when documents are indexed and when queries are issued, is what keeps retrieval quality stable.

*Domain (Udemy):* Design and implement intelligent search


#### 169. Udemy Set 4, Q8

**Question**

A table in a SQL database in Microsoft Fabric stores document chunks together with their embedding vectors. When a clinician submits a question, a notebook generates an embedding for that question and must return the five most semantically similar chunks. The team wants the similarity computation to run inside Fabric without exporting data to an external search service. Which approach should the team use?

**Correct answer:** Use the built-in vector distance function available in Fabric to compute the distance between the query embedding and each stored vector, order by that distance, and limit the result to five rows.

**Explanation (correct option):** A built-in distance function evaluates similarity inside the engine, so no data leaves the database. Ordering by the computed distance and limiting the result yields the nearest chunks in one operation.

**Overall explanation:** Retrieval is the step that turns a question into evidence, and it works by measuring distance in embedding space rather than by matching text. Fabric provides distance functions that operate on stored vector columns, so the comparison between a query embedding and every candidate chunk happens where the data already lives. Ordering the result by the computed distance and taking a small number of rows produces the top matches, which are then inserted into the prompt as grounding context. Keeping the computation inside the database avoids the cost and governance burden of moving document text into a separate service. Understanding that similarity retrieval is a ranking operation over a distance measure is the foundation for the rest of the pipeline.

*Domain (Udemy):* Design and implement intelligent search


### Summary-only items (starttest, examtopics, certlibrary)

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 63 | starttest Q63 | Vector design for a 2 million row catalog | VECTOR(768), structured CategoryID and Price, B-tree index, cosine vector index |  |
| 65 | starttest Q65 | Compliance query on under 4,000 rows | Filter by TenantId, VECTOR_DISTANCE, top 10 (exact search) |  |

## 5. Full-text and hybrid search

*5 complete Udemy questions, 4 summary-only items from other sources.*

#### 120. Udemy Set 2, Q9

**Question**

A retailer stores product descriptions and their embeddings in Azure SQL Database. Users search with natural language phrases that often share no words with the description text, but they also search by exact model codes that must match precisely. The team wants one search experience that handles both. Which search approach should be implemented?

**Correct answer:** Hybrid search that combines a full-text ranking over the description with a vector distance ranking over the embeddings.

**Explanation (correct option):** The lexical component handles exact tokens such as model codes, where embeddings perform poorly. The vector component handles paraphrased and conceptual phrasing, so combining the two rankings covers both query styles in one experience.

**Overall explanation:** The two retrieval families fail in opposite directions, which is why the choice depends on the mix of query styles rather than on which technique is newer. Lexical search excels at exact tokens such as part numbers, serial codes, and rare proper nouns that an embedding model has little signal for. Vector search excels at paraphrase and conceptual similarity, where the query and the document express the same idea in different words. A hybrid approach runs both and fuses their rankings, so a query is served well regardless of which style it falls into. Deciding among full-text, vector, and hybrid based on the observed query mix is an explicit design skill for intelligent search.

*Domain (Udemy):* Design and implement intelligent search


#### 122. Udemy Set 2, Q11

**Question**

A team has implemented hybrid search in Azure SQL Database and wants to know whether adding the vector component actually improved result quality over the previous full-text-only implementation. They have assembled a set of representative queries with human-labelled relevance judgements. Which evaluation approach should they use?

**Correct answer:** Compute a rank-aware relevance metric such as normalized discounted cumulative gain for both configurations over the labelled query set and compare the scores.

**Explanation (correct option):** A rank-aware metric rewards placing highly relevant results near the top, which is what users actually experience. Running it against the same labelled queries for both configurations isolates the effect of the change.

**Overall explanation:** Evaluating retrieval requires a ground truth, which is why the labelled query set is the essential input rather than an optional extra. A rank-aware metric discounts relevance by position, so a correct result at the top of the list contributes far more than the same result at position ten, which reflects how people read result pages. Normalizing the score against the ideal ordering makes results comparable across queries of differing difficulty and across configurations. Running the same queries through both the previous and the new configuration then attributes the difference to the change rather than to query mix. Latency and cost remain worth measuring, but they answer a separate question from whether the results improved.

*Domain (Udemy):* Design and implement intelligent search


#### 133. Udemy Set 2, Q22

**Question**

A data engineer at a retail company is building a product catalog search solution using Microsoft Fabric. The catalog contains millions of product descriptions stored in a SQL database in Microsoft Fabric, and a full-text index has been created on the description column. Users search for specific words and phrases such as "waterproof hiking boot", and the engineer must return matching products ordered from most to least relevant, using the relevance score produced by full-text search. Which T-SQL construct should the engineer use?

**Correct answer:** Use the CONTAINSTABLE function to return a rowset with KEY and RANK columns, JOIN that rowset back to the product table on the full-text key, and ORDER BY RANK descending.

**Explanation (correct option):** Microsoft Learn documents CONTAINSTABLE as a table-valued function that returns a row per match with a full-text KEY column and a relevance RANK column, using the same search conditions as the CONTAINS predicate. Joining the rowset back to the base table on the key and ordering by RANK descending produces results sorted from most to least relevant, which is what a word-and-phrase search experience needs.

**Overall explanation:** Full-text search returns a relevance score, and using it requires a function that surfaces that score as data rather than a predicate that only filters. Microsoft Learn documents four full-text constructs: the predicates CONTAINS and FREETEXT, which are used in a WHERE clause and expose no score, and the table-valued functions CONTAINSTABLE and FREETEXTTABLE, which return a KEY column and a RANK column. CONTAINS and CONTAINSTABLE match specific words and phrases, whereas FREETEXT and FREETEXTTABLE match on meaning rather than exact wording. A scenario that searches for particular words and phrases and needs a relevance ordering therefore calls for CONTAINSTABLE, joined back to the base table on the full-text key and ordered by RANK descending. Choosing between predicate and rowset form, and between the contains family and the freetext family, is the point being tested.

*Domain (Udemy):* Design and implement intelligent search


#### 140. Udemy Set 3, Q4

**Question**

A developer is implementing hybrid search in Azure SQL Database. A full-text query returns rows with a relevance rank, and a vector query returns rows with a distance, and the two scores are on incompatible scales that cannot be added or averaged meaningfully. The developer must merge them into a single ordered list. Which technique should be used?

**Correct answer:** Rank the results of each query independently, then combine them with reciprocal rank fusion so each document is scored from the reciprocal of its position in each list.

**Explanation (correct option):** Fusion uses only the position of a document within each list, so the incompatible raw score scales never need to be reconciled. A document that appears reasonably high in both lists outranks one that appears very high in only one.

**Overall explanation:** Fusing results from two retrieval methods is difficult precisely because their scores are not on a common scale, and attempts to rescale them are sensitive to the distribution of each individual query. Reciprocal rank fusion sidesteps the problem entirely by discarding the raw scores and using only each document's position within its own ranked list. Each document receives a contribution equal to the reciprocal of its rank plus a smoothing constant, and the contributions from both lists are summed. The effect is that documents ranked well by both methods rise to the top while a document ranked first by only one method is not automatically dominant. Because it needs no tuning to a particular score distribution, this fusion is robust across query types and is the standard way to implement hybrid ranking.

*Domain (Udemy):* Design and implement intelligent search


#### 154. Udemy Set 3, Q18

**Question**

A developer must write a single T-SQL statement in Azure SQL Database that returns the twenty most relevant products for a user query, considering both the wording of the description and the semantic similarity of a supplied query embedding. The table has a full-text index on the description and a vector column holding the embeddings. How should the statement be constructed?

**Correct answer:** Produce a ranked candidate set from the full-text rowset function and a second ranked candidate set from the vector search, then join the two on the key and order by their combined fused score.

**Explanation (correct option):** Generating the two candidate sets independently means neither retrieval path is constrained by the other, so lexical-only and semantic-only matches both survive. Joining on the key and ordering by the fused score then produces one list that reflects both signals.

**Overall explanation:** A hybrid statement is structured as two independent retrievals whose outputs are combined, rather than as one retrieval that constrains the other. The lexical side uses the table-valued form of the containment function, which returns a key and a relevance rank that can be ordered and joined. The semantic side uses vector search over the embedding column, which returns keys and distances and can take advantage of a vector index. Joining the two candidate sets on the primary key, typically with a full outer join so that matches found by only one method are retained, then allows a fused score to determine the final order. Applying one method as a filter before the other is the most common mistake, because it silently caps recall at whatever the first method found.

*Domain (Udemy):* Design and implement intelligent search


#### Starttest Q40 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 that contains a table named dbo.Article. dbo.Article has a full-text index on Body and a cosine vector index on BodyVector. The table contains 800,000 rows. Users report that keyword searches find exact terms, but natural-language searches miss articles that use different wording. You need to implement one retrieval workflow. The solution must meet the following requirements: include articles returned by either keyword search or vector search; produce one ranking without comparing raw full-text scores to vector distances; use the vector index for semantic candidates. Which query pattern should you use?

**Options**

- A. Use FREETEXTTABLE and VECTOR_SEARCH, join both ranked lists with an inner join, and order by an RRF score.
- B. Use FREETEXTTABLE and VECTOR_SEARCH, join both score lists with a full outer join, and order by summed raw scores.
- C. Use FREETEXTTABLE and VECTOR_SEARCH, join both ranked lists with a full outer join, and order by an RRF score.
- D. Use FREETEXTTABLE and VECTOR_DISTANCE, join both ranked lists with a left join, and order by an RRF score.

**Correct answer:** C

**Rationale:** Not captured.

Screen result: A, B and D marked incorrect; C marked correct. Objective: 3.2 Design and implement intelligent search.

#### Starttest Q42 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 that contains a table named dbo.Product. dbo.Product has a full-text index on Description and a DiskANN vector index on DescriptionVector. You need to implement one hybrid-search endpoint. The solution must meet the following requirements: support keyword and semantic matches; include results from either search method; use the vector index and promote results ranked highly by both methods. Which implementation should you use?

**Options**

- A. Use FREETEXTTABLE and VECTOR_SEARCH, combine results with FULL OUTER JOIN, and order by an RRF score.
- B. Use FREETEXTTABLE and VECTOR_SEARCH, combine results with INNER JOIN, and order by an RRF score.
- C. Use FREETEXTTABLE and VECTOR_DISTANCE, combine results with FULL OUTER JOIN, and order by an RRF score.
- D. Use FREETEXTTABLE and VECTOR_SEARCH, combine results with UNION ALL, and order by summed raw scores.

**Correct answer:** A

**Rationale (shown on screen):** The correct implementation uses FREETEXTTABLE for keyword matches, VECTOR_SEARCH for indexed semantic candidates, FULL OUTER JOIN to include results from either method, and RRF to promote results that rank highly in both lists. INNER JOIN excludes results found by only one method, VECTOR_DISTANCE does not use the vector index for candidate retrieval, and summed raw scores mixes incompatible ranking signals.

Screen result: B, C and D marked incorrect; A marked correct. Objective: 3.2 Design and implement intelligent search.

#### Starttest Q45 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 that contains product catalog data. You need to implement search for the catalog. The solution must meet the following requirements: support exact product identifiers; support natural-language queries that use synonyms; return results in a single ranked list. Which search approach should you use?

**Options**

- A. full-text search with BM25
- B. hybrid search with Reciprocal Rank Fusion
- C. semantic reranking with a cross-encoder
- D. vector search over embeddings

**Correct answer:** B

**Rationale (shown on screen):** The correct answer is hybrid search with Reciprocal Rank Fusion because the requirement combines two different retrieval needs: exact product identifiers and natural-language synonym matching, with all results returned in one ranked list. Full-text search alone would miss synonym-based queries, vector search alone would be weak on exact identifiers, and semantic reranking is not the primary retrieval method because it only reranks candidates after an initial retrieval stage.

Screen result: A, C and D marked incorrect; B marked correct. Objective: 3.2 Design and implement intelligent search.

### Summary-only items (starttest, examtopics, certlibrary)

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 66 | starttest Q66 | Full-text WHERE predicates | CONTAINS(Name, N'"mountain bike"') and FREETEXT(Description, N'ride') |  |

## 6. RAG pipeline, prompts and chat calls

*8 complete Udemy questions, 6 complete starttest questions (Q48 has an answer-key conflict).*

#### 110. Udemy Set 1, Q24

**Question**

You are building a Retrieval-Augmented Generation (RAG) solution in Microsoft Fabric using Azure OpenAI Service. After retrieving relevant document chunks with a vector search over the embedding column and passing them to the language model, you need to extract only the final answer text from the model's response object to store in a SQL database in Microsoft Fabric table. The Azure OpenAI Service chat completion API returns a response object. Which property path correctly extracts the generated answer text from this response object?

**Correct answer:** response.choices[0].message.content

**Explanation (correct option):** The Azure OpenAI Service chat completions API returns a response object where the generated text is accessed via response.choices[0].message.content. The choices array contains one or more completion candidates, and message.content holds the actual text generated by the language model, which is the standard structure for chat-based models such as GPT-4.

**Overall explanation:** The chat completions response is a structured object rather than a plain string, and extracting the answer means navigating that structure correctly. The response contains a choices collection because the service can be asked to return more than one candidate completion, so the first element is selected explicitly. Each choice carries a message object that holds the role and the generated text, and the text itself lives in the content property of that message. Reading the value from that path yields the answer alone, without the metadata that surrounds it. Handling the case where the collection is empty or the request was filtered is also necessary before persisting the result downstream.

*Domain (Udemy):* Design and implement retrieval-augmented generation (RAG)


#### 111. Udemy Set 1, Q25

**Question**

You are a data engineer at a retail company building a retrieval-augmented generation (RAG) solution in Microsoft Fabric. You need to use the sys.sp_invoke_external_rest_endpoint system stored procedure within a SQL database in Microsoft Fabric to send a user question along with retrieved product context to the Azure OpenAI Service chat completions API. The retrieved context has already been stored in a variable @context (nvarchar), and the user question is stored in @question (nvarchar). Which T-SQL code correctly constructs and sends the prompt to the Azure OpenAI Service endpoint?

**Correct answer:** DECLARE @payload NVARCHAR(MAX) = JSON_OBJECT( 'messages': JSON_ARRAY( JSON_OBJECT('role': 'system', 'content': 'You are a helpful assistant.'), JSON_OBJECT('role': 'user', 'content': @context + ' ' + @question) ), 'max_tokens': 500);EXEC sys.sp_invoke_external_rest_endpoint @url = 'https://&lt;your-resource&gt;.openai.azure.com/openai/deployments/&lt;deployment&gt;/chat/completions?api-version=2024-02-01', @method = 'POST', @payload = @payload, @credential = [https://&lt;your-resource&gt;.openai.azure.com], @response = @response OUTPUT;

**Explanation (correct option):** This option correctly uses the POST HTTP method required by the Azure OpenAI Service chat completions API, constructs the payload using the messages array format expected by the chat completions endpoint, and includes the @credential parameter referencing a database-scoped credential — which is required by sp_invoke_external_rest_endpoint to authenticate securely to external endpoints.

**Overall explanation:** Calling an external service from Transact-SQL requires three things to line up: the payload, the method, and the credential. The chat completions interface expects a JSON body containing a messages array in which the retrieved context and the user question are supplied as message objects, so the payload has to be constructed in that shape rather than as a flat prompt string. The call must be issued as a POST, since the request carries a body. Authentication is supplied through a database-scoped credential referenced by the procedure's credential parameter, which keeps the key out of the statement text and out of any code that calls it. Assembling all three correctly is what makes the call succeed rather than return an authentication or schema error.

*Domain (Udemy):* Design and implement retrieval-augmented generation (RAG)


#### 119. Udemy Set 2, Q8

**Question**

A data engineer at a financial services company is building a RAG solution using Microsoft Fabric. The solution retrieves relevant document chunks with a vector search over an embedding column and must pass them to Azure OpenAI Service to generate a response. The engineer needs to construct the prompt payload that will be sent to the Azure OpenAI Service chat completions endpoint. Which approach should the engineer use to correctly incorporate the retrieved chunks into the language model request?

**Correct answer:** Combine the retrieved document chunks and the user's question into a structured messages array, placing the chunks as context within the system or user message before invoking the Azure OpenAI Service chat completions endpoint.

**Explanation (correct option):** In a RAG pattern, retrieved document chunks must be injected directly into the prompt payload sent to the language model. By constructing a messages array that includes the retrieved context (typically in the system message or as part of the user message) alongside the user's question, the model can ground its response in the retrieved information when calling the Azure OpenAI Service chat completions endpoint.

**Overall explanation:** The defining move in retrieval-augmented generation is that retrieved text is injected into the request at inference time rather than learned by the model. Practically, this means composing a messages array in which the retrieved chunks are placed as context, typically in a system message that also states how the model should use them, with the user question supplied as a separate message. Keeping the context and the question in distinct messages makes the model's task explicit and makes it easier to instruct it to answer only from the supplied material. The amount of context included has to be bounded by the model's context window, which is why retrieval returns a small number of chunks rather than every candidate. This construction step is where grounding is actually enforced.

*Domain (Udemy):* Design and implement retrieval-augmented generation (RAG)


#### 135. Udemy Set 2, Q24

**Question**

You are building a Retrieval-Augmented Generation (RAG) solution in Microsoft Fabric using Azure OpenAI Service embeddings. Your source data consists of lengthy technical support articles, each averaging 4,000 tokens. You need to design a chunking strategy that maximizes retrieval accuracy while ensuring that each chunk fits within the token limit of the text-embedding-3-large model (8,191 tokens). Users frequently ask questions that require understanding a specific procedure described within a single section of an article. Which chunking strategy should you implement?

**Correct answer:** Split each article into section-based chunks aligned to headings or logical boundaries, with a 10–15% token overlap between adjacent chunks.

**Explanation (correct option):** Section-based chunking aligns chunk boundaries with the logical structure of the document, ensuring that each chunk represents a coherent topic or procedure. Adding a 10–15% token overlap between adjacent chunks preserves context at boundaries, preventing information loss when a procedure spans the end of one section and the beginning of another, which directly improves retrieval precision.

**Overall explanation:** Chunking determines what the retrieval step can return, so it has to balance semantic completeness against the embedding model's input limit. Splitting on the document's own logical sections keeps each chunk internally coherent, which matters when users ask about a procedure that is described in one place. Section-sized chunks also sit far below the model's token ceiling, so no truncation occurs and each vector represents a focused topic. Adding a small overlap between adjacent chunks preserves context that would otherwise be lost at a boundary, so a sentence split across two chunks still retrieves correctly. Chunks that are too large dilute the embedding with unrelated content, while chunks that are too small lose the surrounding context a reader needs.

*Domain (Udemy):* Design and implement retrieval-augmented generation (RAG)


#### 145. Udemy Set 3, Q9

**Question**

A financial services company wants an assistant that answers employee questions about internal compliance policies. The policy documents are revised frequently, answers must cite content the company has approved, and the assistant must not rely on the language model's pre-trained knowledge. Which solution design meets these requirements?

**Correct answer:** Index the approved policy documents in a search service and have the assistant retrieve the most relevant chunks at query time, then pass them to the language model as grounding context.

**Explanation (correct option):** Retrieval at query time means the assistant always reads whatever version is currently indexed, so policy revisions take effect as soon as the index updates. Passing the retrieved text as context also lets the response reference the specific source passages.

**Overall explanation:** Retrieval-augmented generation separates what the model knows from what it is told, which is precisely what a frequently changing document corpus requires. Documents are chunked, embedded, and indexed once, and each user question triggers a retrieval step that returns the passages most relevant to it. Those passages are inserted into the prompt so the model reasons over supplied evidence rather than over memorized training data, which both improves currency and makes the origin of an answer traceable. Updating a policy therefore means reindexing a document rather than retraining a model, which keeps operational cost proportional to content change. This grounding property is why the pattern is chosen for regulated content.

*Domain (Udemy):* Design and implement retrieval-augmented generation (RAG)


#### 150. Udemy Set 3, Q14

**Question**

A financial services company has a working retrieval-augmented generation assistant over its policy library. A second requirement now arrives: the assistant's responses must consistently follow the firm's house style, use a fixed set of internal terminology, and always return answers in a defined section structure. The underlying facts still change weekly and must continue to come from the document library. Which approach should the team take for the new requirement?

**Correct answer:** Fine-tune the model on examples of correctly styled and structured answers while keeping retrieval as the source of factual content.

**Explanation (correct option):** Fine-tuning is effective for teaching consistent form, tone, and vocabulary because those properties are stable rather than volatile. Retrieval continues to supply the changing facts, so the two techniques address different parts of the problem.

**Overall explanation:** Retrieval and fine-tuning solve complementary problems, and choosing between them depends on whether the requirement concerns knowledge or behaviour. Volatile facts belong in a retrieval index because reindexing is cheap and the model reads them fresh on every request. Stable characteristics such as tone, terminology, and response structure are behavioural, and fine-tuning on curated examples teaches them far more reliably than instructions repeated in every prompt. Combining the two keeps the assistant current on policy while making its output predictable in form. Recognizing that these techniques are layered rather than alternatives is the discrimination this item tests.

*Domain (Udemy):* Design and implement retrieval-augmented generation (RAG)


#### 153. Udemy Set 3, Q17

**Question**

You are building a retrieval-augmented generation solution over a sales table in a SQL database in Microsoft Fabric containing OrderID, CustomerName, ProductName, Quantity, UnitPrice, and OrderDate. You need to convert each row into a form that can be passed to a language model as context, so that the model can tell which value belongs to which attribute. Which approach should you use in a Fabric notebook?

**Correct answer:** Convert each Spark row to a dictionary and serialize it to a JSON object so every value is labelled with its column name.

**Explanation (correct option):** Serializing to JSON keeps each value paired with its field name, which gives the model explicit structure to reason over. It also produces a stable, parseable representation that downstream prompt construction can rely on.

**Overall explanation:** Language models reason over text, so structured rows must be flattened in a way that survives that conversion without losing meaning. Serializing each row into a JSON object keeps the column name attached to its value, which allows the model to distinguish a customer name from a product name even when both are short strings. Converting a Spark row to a dictionary and then to a JSON string is the idiomatic way to do this inside a Fabric notebook and produces one self-describing record per row. Positional formats such as bare delimited strings save tokens but force the model to guess at meaning, which degrades answer quality on wide tables. Preserving field context during serialization is the design principle being tested.

*Domain (Udemy):* Design and implement retrieval-augmented generation (RAG)


#### 176. Udemy Set 4, Q15

**Question**

A multinational retailer analyses product reviews written in English, Spanish, Japanese, and Arabic. For each review the pipeline must produce a sentiment score and several extracted attributes such as defect type and urgency, and downstream systems require the output to be valid JSON on every call. The team is choosing how to deploy and call an Azure OpenAI model from Fabric notebooks. Which configuration best satisfies the requirements?

**Correct answer:** Deploy a current multilingual chat completion model and call it with a system message that defines the required fields, using the response format setting that constrains output to JSON.

**Explanation (correct option):** A current chat model handles all four languages without a separate translation stage, which keeps the pipeline simple. Constraining the response format guarantees parseable JSON rather than relying on the model to follow a formatting instruction.

**Overall explanation:** Two requirements drive this choice: the content spans several languages, and the consumer is a machine rather than a person. Current chat completion models are trained across many languages, so a single deployment can read all four scripts and reason over them without an upstream translation step. The output requirement is met by the response format setting rather than by prompt wording, because that setting causes the service itself to constrain generation to syntactically valid JSON. The system message still matters, since it defines which fields must appear and what values they may take, but it no longer has to police syntax. Separating the model capability decision from the output enforcement mechanism is what this question assesses.

*Domain (Udemy):* Design and implement retrieval-augmented generation (RAG)


#### Starttest Q38 (starttest.com, ITD version)

**Question**

You have an enterprise procurement application named App1. App1 stores purchase requests, approval limits, supplier contracts, and inventory reservations in Azure SQL Database. App1 uses an LLM to draft messages from a static procurement policy guide. You need to identify the assistant feature that requires structured query results from Azure SQL Database. Which feature should you select?

**Options**

- A. Summarize the procurement policy guide into section headings, a summary, and action items.
- B. Classify a supplier email by comparing the message text with predefined categories and examples.
- C. Check a purchase request against current approval, contract, and inventory data before drafting a recommendation.
- D. Rewrite a purchase request justification to match a formal tone, reading level, and word limit.

**Correct answer:** C

**Rationale (shown on screen):** The correct feature is checking a purchase request against current approval, contract, and inventory data because the assistant must retrieve current structured records from Azure SQL Database before generating a recommendation. Rewriting text, summarizing a static guide, and classifying an email can be performed from supplied text, instructions, or examples without retrieving current relational data.

Screen result: A, B and D marked incorrect; C marked correct. Objective: 3.3 Design and implement RAG.

#### Starttest Q39 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 that stores product support articles. An application retrieves the five closest article passages for each customer question. Each passage includes Url and Text. Generated answers sometimes include product limits that are not present in the retrieved passages. You need to assemble the next LLM request. The solution must meet the following requirements: use the retrieved passage text as grounding data; constrain answers to the retrieved passages; include inline citations that reference passage URLs. Which prompt assembly should you use?

**Options**

- A. System message: include retrieved passages. User message: request an answer from model knowledge and include citation instructions.
- B. System message: use a support-agent tone. User message: include conversation history, the question, and citation instructions.
- C. System message: answer only from provided context. User message: include passage IDs, the question, and citation instructions.
- D. System message: answer only from provided context. User message: include delimited passage text, URLs, the question, and citation instructions.

**Correct answer:** D

**Rationale (shown on screen):** The correct prompt assembly provides the retrieved passage text and URLs, asks the model to answer only from that context, and gives citation instructions that can be satisfied from the provided URLs. Passage IDs alone do not provide grounding text, tone and history do not address unsupported facts, and requesting an answer from model knowledge conflicts with the grounding requirement.

Screen result: A, B and C marked incorrect; D marked correct. Objective: 3.3 Design and implement RAG.

#### Starttest Q41 (starttest.com, ITD version)

**Question**

You have an Azure SQL database that contains a stored procedure named dbo.Procedure1. The procedure inserts AI-generated values into the Category, Priority, and RouteQueue columns of dbo.Table1. A prototype uses an embeddings external model and AI_GENERATE_EMBEDDINGS for similarity search over ticket text. You need to move the AI call into T-SQL and produce values that dbo.Procedure1 can parse into the three target columns. Which implementation should you use?

**Options**

- A. Call the embeddings external model by using AI_GENERATE_EMBEDDINGS and parse the vector in T-SQL.
- B. Invoke a chat endpoint by using sp_invoke_external_rest_endpoint and parse the JSON response in T-SQL.
- C. Create one embeddings external model for each target column and call each model from T-SQL.
- D. Alter the embeddings external model by setting PARAMETERS to the target column names.

**Correct answer:** B

**Rationale (shown on screen):** The correct implementation calls a chat endpoint by using sp_invoke_external_rest_endpoint and parses the JSON response because the procedure needs discrete, schema-aligned values for database columns. AI_GENERATE_EMBEDDINGS returns vectors for similarity search, not categorical values. Setting PARAMETERS on an embeddings model does not convert vector output into structured values, and creating multiple embeddings models still produces embeddings rather than parseable column values.

Screen result: A, C and D marked incorrect; B marked correct. Objective: 3.1 Design and implement models and embeddings.

#### Starttest Q43 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 that contains a table named dbo.RagResponse. The table includes an AnswerText column of type nvarchar(max). A stored procedure calls an Azure OpenAI chat completions endpoint by using sp_invoke_external_rest_endpoint. The procedure stores the returned JSON payload in @response. You need to save the generated answer from the first chat choice. The solution must meet the following requirements: preserve answers longer than 4,000 characters; store only the assistant message content. How should you complete the statement? Select the appropriate options in the answer area.

**Answer area (completed statement, selections inferred)**

DECLARE @answer nvarchar(max);
SELECT @answer = GeneratedAnswer FROM [dropdown not captured] (@response, '$.result.choices[0]') WITH (GeneratedAnswer nvarchar(max) [dropdown not captured]);
INSERT dbo.RagResponse(RequestId, AnswerText) VALUES (@requestId, @answer);

**Correct answers (from rationale):** OPENJSON in the FROM clause, and '$.message.content' as the WITH path.

**Rationale (shown on screen):** The correct completion uses OPENJSON with a WITH clause that returns nvarchar(max), which preserves long assistant responses, and extracts the generated text from $.message.content. JSON_VALUE returns nvarchar(4000), JSON_QUERY returns objects or arrays rather than scalar answer text, and JSON_MODIFY changes JSON instead of extracting the assistant message content from the chat choice.

Verify this: the dropdown selections were not visible in the captured images, so both answers are taken from the rationale. Objective: 3.3 Design and implement RAG.

#### Starttest Q44 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1. A stored procedure has the following variables: @question stores the user question; @contextJson stores retrieved product context; @response stores the JSON returned from an Azure OpenAI chat deployment. The procedure calls the deployment by using sp_invoke_external_rest_endpoint. You need to generate a grounded answer. The solution must meet the following requirements: restrict answers to the retrieved context; send both @question and @contextJson; return only the assistant message content. Which implementation should you use?

**Options**

- A. Use a system message and a user message that contains @question and @contextJson; extract $.result.choices[0].message.content.
- B. Use a system message and a user message that contains @question and @contextJson; extract $.choices[0].message.content.
- C. Use one user message that contains @question and @contextJson; extract $.result.choices[0].message.content.
- D. Use a system message and a user message that contains only @question; extract $.result.choices[0].message.content.

**Correct answer:** A

**Rationale (shown on screen):** The correct implementation uses a system message for fixed grounding instructions, a user message that includes both the retrieved context and question, sp_invoke_external_rest_endpoint for the T-SQL HTTP call, and the response path that accounts for the SQL wrapper around the endpoint response. Omitting the system message weakens the fixed instruction, omitting the retrieved context prevents grounded generation, and using $.choices[0].message.content does not match the wrapped response shape.

Screen result: B, C and D marked incorrect; A marked correct. Objective: 3.3 Design and implement RAG.

#### Starttest Q48 (starttest.com, ITD version)

**Question**

You have an Azure SQL stored procedure for a support assistant. The procedure stores the user question in @question and the top five retrieved product rows in @contextJson. The LLM endpoint accepts a JSON request body that contains one prompt property. You need to build the prompt payload. The solution must meet the following requirements: ground the answer in retrieved product rows; include the user question; instruct the model to avoid answers not supported by the context. Which payload should you use?

**Options**

- A. A prompt that includes @question and @contextJson only.
- B. A prompt that includes general product-answering instructions and @question.
- C. A prompt that includes grounding instructions, @question, and @contextJson.
- D. A prompt that includes grounding instructions and @question only.

**Correct answer:** A on screen; the rationale describes C. ANSWER KEY CONFLICT.

**Rationale (shown on screen):** The correct payload includes instructions, the user question, and the retrieved context, which are all needed for grounded generation. Instructions and the question without context cannot ground the answer in database results, question and context without explicit grounding instructions are less constrained, and general product-answering instructions allow unsupported model knowledge.

Screen result: A marked correct; B, C and D marked incorrect. Objective: 3.3 Design and implement RAG.

### Summary-only items (starttest, examtopics, certlibrary)

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|

## 7. External models, credentials and model choice

*3 complete Udemy questions, 2 complete starttest questions, 3 summary-only items from other sources.*

#### 95. Udemy Set 1, Q9

**Question**

A data engineering team at a financial services company is building a semantic search solution over a SQL database in Microsoft Fabric. They want to use an Azure OpenAI Service embedding model (text-embedding-3-large) that is already deployed in their Azure subscription. The team needs to reference that deployment from T-SQL so that embeddings can be generated inside the database, without any API key or endpoint URL appearing in the queries themselves. Which approach should the team use?

**Correct answer:** Create a database-scoped credential for the Azure OpenAI endpoint, then run CREATE EXTERNAL MODEL specifying LOCATION, API_FORMAT = 'Azure OpenAI', MODEL_TYPE = EMBEDDINGS, MODEL = 'text-embedding-3-large' and CREDENTIAL, and reference the model by name from AI_GENERATE_EMBEDDINGS.

**Explanation (correct option):** Microsoft Learn documents CREATE EXTERNAL MODEL as the statement that creates a database object holding the location, authentication method and purpose of an AI model inference endpoint, and it applies to SQL database in Microsoft Fabric. AI_GENERATE_EMBEDDINGS then generates vectors by naming that external model, so the endpoint address and credential live in the object definition rather than in every query.

**Overall explanation:** Registering an externally hosted model as a database object gives the engine a governed reference to it. The Azure OpenAI resource and its deployment are provisioned in Azure first. Inside the database, a database-scoped credential is created for the endpoint (using either a managed identity or an API key), and CREATE EXTERNAL MODEL then records the LOCATION, API_FORMAT, MODEL_TYPE, MODEL and CREDENTIAL as a single named object. AI_GENERATE_EMBEDDINGS refers to that object by name, so no key or endpoint string appears in the statements that generate vectors and rotating the credential is a single administrative action. Because the external model is a database object, access to it follows the normal permission model and its metadata is visible through sys.external_models. The same model must later be used to embed query text, because vectors produced by different models are not comparable.

*Domain (Udemy):* Design and implement intelligent search


#### 144. Udemy Set 3, Q8

**Question**

A database in Azure SQL Database calls an external embedding model through a registered external model object. A security review requires that no API key be stored anywhere in the database or in the object definition, and that the credential used to reach the model endpoint rotate without administrator action. How should the external model's access be configured?

**Correct answer:** Configure the external model to authenticate with the database's managed identity, and grant that identity access to the model endpoint.

**Explanation (correct option):** A managed identity has no secret to store, because the platform issues and rotates its tokens automatically. Granting that identity access on the model resource supplies authorization without any key material.

**Overall explanation:** Securing a model endpoint follows the same principle as securing any other outbound dependency: remove the secret rather than hide it. A managed identity is an Entra ID principal tied to the database resource, and the platform issues short-lived tokens for it without any stored credential and without an expiry that an administrator must track. The external model object is configured to authenticate as that identity, so its definition contains an endpoint and an identity reference but no key. Authorization is then granted on the model resource by assigning the identity a suitable role, which keeps the permission narrow and auditable. This passwordless pattern is the preferred approach wherever the target service supports Entra ID authentication.

*Domain (Udemy):* Design and implement models and embeddings


#### 181. Udemy Set 4, Q20

**Question**

The same retailer now sends both a product photograph and its accompanying description to an Azure OpenAI model, and requires that every response conform exactly to a fixed schema with a defined set of category values, a numeric confidence, and no additional properties. Records that deviate from the schema currently have to be rejected and retried downstream. Which approach should the team adopt?

**Correct answer:** Use a model deployment that accepts image and text input in the same message and supply a JSON schema in the response format so generation is constrained to that exact structure.

**Explanation (correct option):** A multimodal deployment lets the photograph and the description be evaluated together in one request, which is what the classification depends on. Supplying an explicit schema rather than a general JSON instruction constrains field names, types, and permitted values, which removes the downstream rejection loop.

**Overall explanation:** Requests that combine an image with text need a deployment whose model accepts both content types in a single message, so the visual and written evidence are weighed together rather than reconciled afterwards. The second requirement is stricter than valid JSON: it demands a specific structure, and that is addressed by supplying a JSON schema in the response format so the service constrains generation to conform. This removes an entire class of downstream validation failures, since fields cannot be renamed, omitted, or invented. The schema should still be kept as tight as the business allows, with enumerated values for categorical fields, because looser schemas readmit the variability the feature is meant to eliminate. Distinguishing general JSON mode from schema-constrained output is the finer point being tested.

*Domain (Udemy):* Design and implement models and embeddings


#### Starttest Q46 (starttest.com, ITD version)

**Question**

You have a SQL Server 2025 database named Database1. Database1 contains an external model named Model1. Stored procedures reference Model1 to generate embeddings. An Azure OpenAI deployment named Deployment1 uses text-embedding-3-small. The deployment pipeline provides an Azure OpenAI API key. Database1 does not have a database identity configured. A database role named Role1 executes the stored procedures. You need to update Database1 so the stored procedures use Deployment1. The solution must meet the following requirements: keep the stored procedure definitions unchanged; keep the API key out of procedure code and query calls; grant Role1 only runtime invocation access. Which three actions should you perform? Each correct answer presents part of the solution.

**Options**

- A. Alter Model1 to use the Deployment1 embeddings endpoint.
- B. Grant EXECUTE ANY EXTERNAL ENDPOINT to Role1.
- C. Configure Model1 to use Managed Identity authentication.
- D. Create a new external model and update the stored procedures.
- E. Create a database-scoped credential that stores the API key by using HTTPEndpointHeaders.
- F. Grant ALTER ANY EXTERNAL MODEL to Role1.

**Correct answers:** A, B and E

**Rationale (shown on screen):** The correct actions store the API key in a database-scoped credential, alter the existing external model to point to the new embeddings deployment, and grant Role1 the runtime permission needed to call external endpoints. Creating a new model would require stored procedure changes, ALTER ANY EXTERNAL MODEL is broader than runtime invocation requires, and managed identity is not supported by the stated database configuration because no database identity is configured.

Screen result: A, B and E marked correct; C, D and F marked incorrect. Objective: 3.1 Design and implement models and embeddings.

#### Starttest Q47 (starttest.com, ITD version)

**Question**

You have an Azure SQL database application that stores product descriptions in English, Spanish, and Japanese. The application uses vector search for a RAG workflow. Users can ask questions in any supported language, and relevant product descriptions might be stored in a different language. The application will not use a translation service. You need to select an embedding model and a generation model. The solution must meet the following requirements: support cross-language retrieval; return answers in the user's language as JSON; minimize deployments, then model size. Which model selection should you make?

**Options**

- A. A single English-only embedding model and a medium multilingual JSON generation model
- B. A single multilingual embedding model and a large multilingual JSON generation model
- C. A single multilingual embedding model and a small multilingual text-only generation model
- D. A single multilingual embedding model and a medium multilingual JSON generation model
- E. One multilingual embedding model per language and a medium multilingual JSON generation model

**Correct answer:** D

**Rationale (shown on screen):** The correct selection uses a single multilingual embedding model to support cross-language retrieval with the fewest deployments and a medium multilingual JSON generation model to return structured answers in the user's language. An English-only embedding model does not support cross-language retrieval, one embedding deployment per language does not minimize deployments, a text-only generation model does not meet the JSON requirement, and a large JSON generation model is larger than necessary when a medium model meets the requirements.

Screen result: D marked correct; A, B, C and E marked incorrect. Objective: 3.1 Design and implement models and embeddings.

### Summary-only items (starttest, examtopics, certlibrary)

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 49 | starttest Q49 | Model characteristics for embeddings and RAG | Smaller focused model for embeddings; larger reasoning model for RAG | Final placement not clearly visible |
| 58 | starttest Q58 | Remove the Azure OpenAI API key from dbo.GetEmbedding, select three | Grant EXECUTE to app-service-identity role; Cognitive Services User role for Server1 identity; managed-identity database-scoped credential |  |
| 80 | certlibrary Q2 | Database-scoped credential line for an Azure OpenAI chat call with the highest security | WITH IDENTITY = 'Managed Identity', SECRET = '{"resourceid":"<value>"}' |  |

## 8. Embedding generation and maintenance

*4 complete Udemy questions, 2 summary-only items from other sources.*

#### 98. Udemy Set 1, Q12

**Question**

A product catalogue table in Azure SQL Database holds a description column and an embedding column derived from it. Descriptions are updated throughout the day by several applications that cannot be modified, and the embedding column must be refreshed for changed rows with low latency and without reprocessing the whole table. Which embedding maintenance method should be chosen?

**Correct answer:** Enable change tracking on the database and on the table, and have an Azure Function with an Azure SQL trigger binding regenerate embeddings for the changed rows.

**Explanation (correct option):** Microsoft Learn states that the Azure SQL trigger uses SQL change tracking functionality to monitor a table and fire a function when a row is created, updated or deleted, and that change tracking must be enabled at both the database and table level. Because the trigger polls change tracking after commit, no writing transaction is lengthened and the source applications need no modification, while embeddings are regenerated only for the rows that actually changed.

**Overall explanation:** Keeping a derived vector column current is a change-propagation problem, and the method chosen determines both latency and the impact on the writing applications. Microsoft Learn documents the Azure SQL trigger binding for Azure Functions as using SQL change tracking to detect inserts, updates and deletes, with change tracking enabled at the database and table level and the trigger polling for changes after they commit. No application code changes and no writing transaction is lengthened, which is what makes it suitable for a busy table whose writers cannot be modified. The event-driven function then regenerates vectors only for affected rows, keeping the number of model calls proportional to the change rate. Synchronous approaches that call the model from inside a trigger couple every write to the availability and latency of an external service, a computed column cannot call an external model, and a full nightly rebuild is both wasteful and too slow.

*Domain (Udemy):* Design and implement models and embeddings


#### 107. Udemy Set 1, Q21

**Question**

A retail company is building a product recommendation system using Microsoft Fabric. The data engineering team has a product catalog table with the following columns: ProductID (integer surrogate key), ProductName (text), CategoryName (text), ProductDescription (text), Price (decimal), StockQuantity (integer), LastRestockedDate (datetime), and IsDiscontinued (boolean). They plan to use the Azure OpenAI Service to generate vector embeddings that will be stored in a Fabric database and used to power semantic similarity searches. Which columns should the team include when constructing the text input for generating embeddings?

**Correct answer:** ProductName, CategoryName, and ProductDescription

**Explanation (correct option):** ProductName, CategoryName, and ProductDescription are the columns that carry rich semantic meaning about what a product is, what it does, and how it relates to other products. These text-based columns allow the Azure OpenAI Service embedding model to generate a vector that accurately represents the product's conceptual identity, enabling meaningful similarity searches between products.

**Overall explanation:** Embedding quality depends on giving the model text that actually carries meaning about the entity. Descriptive fields such as a product name, its category label, and its free-text description express what the item is and are therefore the columns that should form the embedded string. Surrogate identifiers, prices, stock counts, timestamps, and status flags carry no conceptual meaning to a language model and shift the resulting vector in ways that weaken discrimination between genuinely different products. Those attributes remain useful and are kept as separate stored fields for filtering and display rather than being folded into the text. Deciding what belongs in the embedded payload is one of the highest-impact choices in a semantic search design.

*Domain (Udemy):* Design and implement models and embeddings


#### 116. Udemy Set 2, Q5

**Question**

A developer needs to populate an embedding column for several thousand product descriptions held in Azure SQL Database, using a model deployment that has already been registered in the database as an external model. The work must be done in T-SQL without exporting the rows to an application tier. Which approach should the developer use?

**Correct answer:** Reference the registered external model from a T-SQL statement that generates embeddings for the description column and writes the resulting vectors into the embedding column.

**Explanation (correct option):** Registering the model first means the endpoint and its credential are already encapsulated, so the generating statement refers to the model by name. Producing and storing the vectors in one set-based operation keeps the data in the database and avoids an application round trip.

**Overall explanation:** Generating embeddings inside the database keeps the source text, the derived vectors, and the retrieval query in one place. The prerequisite is an external model object that encapsulates the endpoint address and the credential used to reach it, so no key or URL appears in the statement that generates the vectors. With that in place, a set-based statement can send the text column to the model and write the returned arrays into a vector column in a single operation. The same model must later be used to embed query text, because vectors produced by different models occupy different spaces and cannot be compared meaningfully. Batching matters in practice, since per-call overhead and service rate limits dominate runtime when rows are processed individually.

*Domain (Udemy):* Design and implement models and embeddings


#### 158. Udemy Set 3, Q22

**Question**

You are designing the ingestion step for a semantic product search solution over a SQL database in Microsoft Fabric catalogue table containing ProductID, ProductName, CategoryName, ProductDescription, Price, StockQuantity, and LastRestockedDate. Users will search in natural language and will also expect to narrow results by category and price range. You must decide how to divide the columns between the text that is embedded and the data stored alongside each vector. Which approach should you use?

**Correct answer:** Embed the descriptive text columns and store the identifier, category, price, and date columns as separate retrievable and filterable fields alongside each vector.

**Explanation (correct option):** Only the columns that carry natural language meaning belong in the embedded text, because that is what similarity is computed over. Keeping the structured attributes as separate fields lets category and price act as filters and as returned metadata without polluting the vector.

**Overall explanation:** Preparing a structured table for semantic search involves deciding what similarity should actually be measured over. Embeddings capture meaning in natural language, so the text that is embedded should be limited to columns like a product name, category label, and description that a user might paraphrase in a query. Surrogate keys, prices, stock counts, and timestamps contribute no semantic signal and, when embedded, shift vectors in ways that weaken discrimination between genuinely different products. Those attributes remain valuable, so they are stored as separate fields next to the vector where they can be used as pre-filters, post-filters, and display values. Separating the semantic payload from the structured metadata is a foundational design decision for this workload.

*Domain (Udemy):* Design and implement models and embeddings


### Summary-only items (starttest, examtopics, certlibrary)

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 50 | starttest Q50 | Source columns for ticket embeddings | Title, ProblemDescription, ResolutionNotes; exclude IDs, status, timestamps, and PII |  |
| 81 | certlibrary Q3 | Keep embeddings updated without CPU load on SalesDB | Change data capture on dbo.Articles with an Azure Functions app |  |

## 9. Indexes and columnstore

*2 complete Udemy questions, 1 complete starttest question, 3 summary-only items from other sources.*

#### 155. Udemy Set 3, Q19

**Question**

You are designing a FactSales table in Azure SQL Database that will hold 500 million rows. Analysts run aggregations over SalesAmount and Quantity that filter on SaleDateKey and group by ProductKey and StoreKey, and these queries scan very large portions of the table. Single-row lookups are not part of the workload, and storage size should be kept as low as practical. Which table design should you implement?

**Correct answer:** Create the table with a clustered columnstore index so data is stored column by column with high compression and batch mode execution.

**Explanation (correct option):** Columnar storage reads only the columns an aggregation touches and compresses repeated values heavily, which addresses both the performance and the size requirement. Batch mode processing then evaluates rows in groups rather than one at a time, which suits large grouped aggregates.

**Overall explanation:** Analytical fact tables are read in a fundamentally different pattern from transactional tables, and the storage format should reflect that. A clustered columnstore index stores each column separately in compressed segments, so a query that aggregates two measures and groups by two keys reads only those columns instead of every byte of every row. Compression ratios are high because column values repeat, which reduces both storage and the volume of data moved during a scan. Batch mode execution then processes rows in groups of up to nine hundred, cutting per-row overhead for aggregation and filtering. Rowstore structures remain the right choice for selective single-row access, which this workload explicitly does not require.

*Domain (Udemy):* Design and implement database objects


#### 175. Udemy Set 4, Q14

**Question**

A fact table in SQL Server uses a clustered columnstore index and is loaded by frequent small batches of a few thousand rows each. Query performance has degraded over several months, and inspection shows a very large number of open delta rowgroups and many compressed rowgroups holding far fewer rows than the maximum. Which maintenance action addresses this?

**Correct answer:** Reorganize the columnstore index so that open delta rowgroups are compressed and undersized rowgroups are merged.

**Explanation (correct option):** Reorganizing forces open rowgroups into the compressed store and combines small compressed rowgroups into fuller ones. Larger, fuller rowgroups restore the segment elimination and batch mode efficiency that make columnstore fast.

**Overall explanation:** Columnstore performance depends on rows being organized into large compressed rowgroups, because segment elimination and batch mode processing both operate at that granularity. Small trickle loads bypass direct compression and accumulate in delta rowgroups, and even once compressed they can leave many rowgroups far below the target row count. The result is a scan that opens far more segments than necessary and gains little from compression, which shows up as steadily worsening query time. Reorganizing the index compresses open delta rowgroups and merges undersized compressed ones, restoring the structure the engine expects. Increasing load batch size prevents recurrence and is a sensible complement, but it does not repair rowgroups that already exist.

*Domain (Udemy):* Optimize database performance


#### Starttest Q34 (starttest.com, ITD version)

**Question**

You have an Azure SQL database that contains a table named dbo.EventLog. The table has 600 million rows, a clustered rowstore primary key on EventID, and an EventPayload column of the xml data type. A dashboard query scans approximately 120 million rows and calculates COUNT_BIG(*) and AVG(DurationMs) by CustomerID, Severity, and day. The query does not reference EventID or EventPayload. You need to improve the performance of the dashboard query. The solution must meet the following requirements: preserve single-row lookups by EventID; support large aggregate scans; avoid indexing the EventPayload column; minimize application changes. Which index should you create?

**Options**

- A. A clustered columnstore index on dbo.EventLog
- B. A nonclustered columnstore index on CreatedAt, CustomerID, Severity, and DurationMs
- C. A nonclustered rowstore index on CreatedAt, CustomerID, and Severity that includes DurationMs
- D. A clustered rowstore index on CreatedAt and EventID

**Correct answer:** B

**Rationale (shown on screen):** The correct answer is a nonclustered columnstore index on the analytical columns because the query scans a large portion of the table and performs aggregations, while preserving the existing clustered rowstore primary key for EventID lookups. It also avoids the xml column because a nonclustered columnstore index can include only selected columns. A clustered columnstore index would replace the existing rowstore storage and include all supported table columns, which conflicts with the rowstore lookup requirement. A nonclustered rowstore index is less suitable for a very large aggregate scan, and a clustered rowstore index would change the table's primary access path without providing the same columnstore benefit.

Screen result: A, C and D marked incorrect; B marked correct. Objective: 1.1 Design and implement database objects.

### Summary-only items (starttest, examtopics, certlibrary)

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 59 | starttest Q59 | Key Lookup on dbo.Orders | Add returned columns as INCLUDE columns to IX_Orders_CustomerID |  |
| 75 | examtopics Q27 (Topic 2) | Telemetry table statements: partitioning, JSON property querying, heading filter uses the JSON index | No, Yes, Yes as marked | Heading statement looks wrong; verify |
| 78 | examtopics Q30 (Topic 2) | Slow dashboard query on VehicleHealthSummary | Nonclustered index on FleetId including LastUpdatedUtc, EngineStatus, BatteryHealth (100% vote) |  |

## 10. Partitioning

*2 complete Udemy questions, 1 complete starttest question, 1 partial starttest question.*

#### 166. Udemy Set 4, Q5

**Question**

An architect is designing partitioning for a large transaction table in SQL Server that will also carry a clustered index and two nonclustered indexes. Monthly data must be removed by switching out the oldest partition as a metadata-only operation. What must be true of the indexes for the switch to succeed?

**Correct answer:** Every index must be partitioned on the same column using the same partition function and scheme as the table, so the indexes are aligned.

**Explanation (correct option):** A partition switch is a metadata operation only when the source and target share an identical physical layout, which requires every index to be aligned with the table. An unaligned index has no single partition to move, so the engine rejects the switch.

**Overall explanation:** Sliding window archiving depends on the switch operation being a metadata change rather than a data movement, which is what makes removing a month of data nearly instantaneous regardless of its size. That guarantee holds only when the structures involved are physically identical in layout, so every index on the table must be built on the same partition scheme and partitioning column as the table itself. Such indexes are described as aligned, and alignment means each index partition corresponds exactly to one table partition that can be detached as a unit. An unaligned index spans partition boundaries, so there is no single unit to move and the engine refuses the operation. Designing for alignment from the outset, including ensuring the partitioning column is part of any unique index key, avoids an expensive rebuild later.

*Domain (Udemy):* Design and implement database objects


#### 180. Udemy Set 4, Q19

**Question**

A five hundred million row transaction table in Azure SQL Database is partitioned by a partition function on the transaction date column. Analysts filter almost every query on a date range, but execution plans show that all partitions are being read. Investigation reveals the queries filter on an expression that wraps the partitioning column in a date conversion function. What should be changed?

**Correct answer:** Rewrite the predicate so the partitioning column is compared directly to a date range rather than being wrapped in a function.

**Explanation (correct option):** Partition elimination requires the optimizer to relate the predicate to the partitioning column, which a function applied to that column prevents. Expressing the filter as a range comparison on the bare column allows the optimizer to discard the partitions that cannot contain matching rows.

**Overall explanation:** Partitioning improves query performance only when the optimizer can prove that a partition cannot contain qualifying rows, which is what partition elimination does. That proof requires the filter predicate to reference the partitioning column in a form the optimizer can compare against the boundary values. Wrapping the column in a conversion or other function makes the predicate non-sargable, so the optimizer loses the relationship and must read every partition. Rewriting the filter as a half-open range comparison against the bare column restores elimination and, in the same stroke, allows index seeks that the function was also preventing. The same reasoning explains why a computed column or a redesigned partitioning key is sometimes needed when the natural query predicate cannot be expressed against the stored column directly.

*Domain (Udemy):* Optimize database performance


#### Starttest Q5 (starttest.com, ITD version)

**Question**

You have an Azure SQL database that contains a table named Sales.Orders. The table has 1.8 TB of order data. Most reports filter by OrderDate. Customer service queries filter by CustomerID only after a date range is selected. Data older than 36 months is archived at the end of each month. You need to recommend a partitioning and indexing configuration before loading three more years of data. The solution must meet the following requirements: support partition elimination for reports; support monthly archival by partition switching; minimize administrative complexity. Which configuration should you recommend?

**Options**

- A. Use daily OrderDate partitions on PRIMARY, include OrderDate in the clustered key, and create aligned nonclustered indexes.
- B. Use monthly CustomerID partitions on PRIMARY, include CustomerID in the clustered key, and create aligned nonclustered indexes.
- C. Use monthly OrderDate partitions on PRIMARY, include OrderDate in the clustered key, and create aligned nonclustered indexes.
- D. Keep the table unpartitioned, create nonclustered indexes on OrderDate and CustomerID, and archive rows by using batch deletes.
- E. Use monthly OrderDate partitions on PRIMARY, include OrderDate in the clustered key, and create nonaligned nonclustered indexes.

**Correct answer:** C

**Rationale (shown on screen):** The correct configuration uses monthly OrderDate partitions on PRIMARY, includes OrderDate in the clustered key, and uses aligned nonclustered indexes because the dominant query and archival patterns are date-based. Partitioning by CustomerID does not support date-based elimination or monthly archival, daily partitions add unnecessary administrative overhead, nonaligned indexes reduce the benefits of partition switching, and batch deletes do not provide partition elimination or efficient archival.

Screen result: A, B, D and E marked incorrect; C marked correct. Objective: 2.2 Optimize database performance.

#### Starttest Q25 (starttest.com, ITD version)

**Question**

You have an Azure SQL database that contains a table named dbo.Orders. The table is partitioned monthly by OrderDate and uses a partition scheme named PS_OrderDate. Customer service queries filter to one month, search for orders for one customer, and return OrderAmount and OrderStatus. You need to create a nonclustered rowstore index for the queries. The solution must meet the following requirements: keep the index aligned to the existing table partitions; support customer lookups after partition elimination; avoid adding unnecessary columns to the index key. How should you complete the T-SQL statement? Select the appropriate options in the answer area. Each correct selection is worth one point.

**Answer area (partial)**

CREATE NONCLUSTERED INDEX IX_Orders_Cust... ON dbo.Orders ( [key column dropdown] ) INCLUDE (OrderAmount, OrderStatus) ON [partition dropdown]

- Key column: CustomerID (per the rationale; the selected dropdown value was not visible)
- Partition clause: PS_OrderDate(OrderDate) (per the rationale; the selected dropdown value was not visible)

**Rationale (shown on screen):** The correct completion uses CustomerID as the nonclustered index key because the query searches for a specific customer after the monthly partition is selected, and it places the index on PS_OrderDate(OrderDate) to align the index with the table's existing monthly partitions. The returned columns are already included as nonkey columns, so they should not be added as key columns. The other key choices either are returned columns or do not support the customer lookup pattern, and the other storage choices either use the wrong partitioning column, a different partition scheme, or no partition scheme alignment.

Verify this: the screens show the dropdown options and the rationale, but the selected values in the answer area were cut off, so both answers are taken from the rationale. Objective: 1.1 Design and implement database objects.

## 11. Data API builder (REST and GraphQL)

*6 complete Udemy questions, 5 complete starttest questions, 2 summary-only items from other sources.*

#### 93. Udemy Set 1, Q7

**Question**

A data engineer is configuring Data API builder (DAB) to expose a SQL database table named Products as a REST endpoint. The Products table contains over 500,000 rows, and the team wants to ensure that API consumers can retrieve results efficiently without overloading the database. The engineer needs to configure DAB so that a request which does not specify a page size returns 100 records, and so that consumers can navigate through additional records using the continuation token returned in nextLink. Which property in the Data API builder runtime configuration should the engineer set?

**Correct answer:** Set the runtime.pagination.default-page-size property to 100.

**Explanation (correct option):** Microsoft Learn documents runtime.pagination.default-page-size as the number of records returned when the consumer does not supply an explicit page size with $first (REST) or first (GraphQL); its own default is 100. When the result set is truncated, DAB returns a nextLink containing the $after continuation token, which is exactly the navigation pattern the scenario requires.

**Overall explanation:** Data API builder controls result set size through the pagination section of its runtime configuration, which is set once at the runtime level rather than per entity. Microsoft Learn documents runtime.pagination.default-page-size (default 100) as the number of records returned when a request does not ask for a specific number, which is exactly what the scenario needs. The separate runtime.pagination.max-page-size property (default 100000) bounds what a consumer may explicitly request with $first, so the two work together to protect the database from unbounded reads. When a result set is truncated by pagination, the response carries a nextLink containing an $after continuation token that the client follows to fetch the following page. Distinguishing the default from the ceiling, and both from response-size and caching controls, is the point being tested.

*Domain (Udemy):* Integrate SQL solutions with Azure services


#### 108. Udemy Set 1, Q22

**Question**

A data engineer is working with Azure SQL Database and needs to expose specific tables to a modern web application. The development team requires an endpoint that allows client applications to request exactly the fields they need, combine data from multiple tables in a single network call, and avoid the over-fetching and under-fetching problems common with traditional REST APIs. The engineer decides to use Azure API Management (APIM) to publish this endpoint. Which resolver approach should the engineer configure in Azure API Management to meet these requirements?

**Correct answer:** Configure a synthetic GraphQL API in Azure API Management by importing the Azure SQL Database schema, then define resolvers that map GraphQL query fields to SQL queries executed against the database.

**Explanation (correct option):** Azure API Management supports creating synthetic GraphQL APIs where the engineer defines a GraphQL schema and configures resolvers that translate each GraphQL field or query into backend calls—such as SQL queries against Azure SQL Database. This approach directly addresses the requirement to let clients specify exactly which fields they need and retrieve data from multiple tables in a single request, eliminating over-fetching and under-fetching.

**Overall explanation:** A GraphQL surface lets a client specify exactly which fields it wants and retrieve related entities in one request, which is what removes the over-fetching and under-fetching problems the team described. API Management supports this by allowing a schema to be defined and then attaching resolvers to its fields, where each resolver executes a backend operation such as a query against the database. The schema therefore becomes the contract while the resolvers hold the mapping to relational structures, keeping the two concerns separate. Because the gateway handles the protocol, the underlying database is not exposed directly and existing gateway policies for throttling and authentication continue to apply. This resolver-based approach is the supported pattern for exposing relational data as GraphQL through the gateway.

*Domain (Udemy):* Integrate SQL solutions with Azure services


#### 115. Udemy Set 2, Q4

**Question**

A Data API builder configuration exposes a Products entity over REST. Client developers report that they must download the whole collection and filter it in the browser, because the endpoint accepts no way to restrict rows by category or to sort by price. Which change to the entity configuration addresses this?

**Correct answer:** Enable the filtering and sorting capabilities for the entity so that consumers can supply filter and ordering parameters on the request.

**Explanation (correct option):** These capabilities let a caller express a predicate and an ordering as query string parameters, which the runtime translates into a database query. Filtering therefore happens in the database rather than in the browser.

**Overall explanation:** An API that can only return whole collections pushes work to the client and moves far more data than necessary across the network. Data API builder supports request-level filtering, ordering, and field selection, and these capabilities are enabled in the entity configuration rather than being available unconditionally. Once enabled, a consumer supplies a filter predicate and an ordering as query parameters, and the runtime composes the corresponding database query so only matching rows leave the server. Pagination then bounds the size of each response, and the two features work together rather than substituting for one another. Restricting which capabilities an entity exposes is also a safeguard, since unrestricted filtering over an unindexed column can generate expensive scans.

*Domain (Udemy):* Integrate SQL solutions with Azure services


#### 167. Udemy Set 4, Q6

**Question**

A Data API builder configuration already exposes Product and Category entities over GraphQL. Client developers report that a Product query cannot navigate to its related Category, so they must issue a second request and join the results themselves. The underlying tables are related by a foreign key. What should be added to the configuration to enable navigation from Product to Category in a single GraphQL query?

**Correct answer:** Add a relationships section to the Product entity that names the target entity, states the cardinality, and identifies the linking fields.

**Explanation (correct option):** Relationships must be declared explicitly so the runtime can expose a navigation field on the Product type. Declaring the cardinality and the source and target fields tells the runtime how to resolve the nested selection into a join.

**Overall explanation:** The value of a GraphQL surface is that a client can express a nested selection and receive exactly the shape it asked for in one round trip. Data API builder does not infer relationships from database metadata, so each navigation must be declared in a relationships section on the entity that will expose it. That declaration names the related entity, states whether the relationship is one-to-one, one-to-many, or many-to-many, and identifies the source and target fields used to link the rows. For many-to-many relationships an additional linking object is named so the runtime can resolve through the junction table. Once declared, the runtime generates the navigation field on the type and translates a nested query into an efficient join rather than multiple requests.

*Domain (Udemy):* Integrate SQL solutions with Azure services


#### 170. Udemy Set 4, Q9

**Question**

A team is deploying Data API builder alongside a web application and must supply the database connection details. The configuration file is committed to source control and is used for local development as well as production. The team wants to avoid storing any credential at all and to follow least privilege. Which approach should they use?

**Correct answer:** Reference an environment variable from the configuration file, and set that variable in each environment to a connection string that authenticates with a managed identity granted only the required database roles.

**Explanation (correct option):** Referencing an environment variable keeps the value out of the committed file and lets each environment supply its own. Authenticating with a managed identity removes the password entirely, and restricting the identity to the roles it needs enforces least privilege.

**Overall explanation:** Configuration that is committed to source control should describe where a value comes from rather than contain it. Data API builder supports referencing environment variables from its configuration file, so the same committed file works in every environment while each supplies its own value at run time. The stronger step is to remove the credential from the picture entirely by authenticating with a managed identity, which the platform issues and rotates without any operator action. Least privilege is then applied on the database side by granting that identity only the roles the API actually needs, typically read and targeted write access rather than ownership. Combining indirection in the configuration with identity-based authentication addresses both the source control exposure and the credential lifecycle in one design.

*Domain (Udemy):* Integrate SQL solutions with Azure services


#### 171. Udemy Set 4, Q10

**Question**

You are configuring Data API builder to expose a dbo.SalesOrders table. The REST endpoint must be reachable at the path /orders and must accept only GET and POST requests. Which entity definition is correct?

**Correct answer:** An entity whose source is dbo.SalesOrders, with a rest object that enables the endpoint, sets path to /orders, and lists get and post in its methods array, followed by a permissions array.

**Explanation (correct option):** The rest object carries the endpoint settings for the entity, where path overrides the default name-based route and the methods array restricts which verbs are accepted. The permissions array is still required because Data API builder denies access to an entity that defines no roles or actions.

**Overall explanation:** Each entity in a Data API builder configuration declares the database object it maps to and then configures each protocol surface independently. Inside the rest object, enabling the endpoint exposes the entity over HTTP, the path property replaces the default route derived from the entity name, and the methods array narrows which verbs the runtime will accept. Restricting verbs at this level is a defence in depth measure that complements, rather than replaces, the permissions array. Permissions remain mandatory because the runtime denies every request against an entity with no role and action defined, which is a frequent cause of unexpected forbidden responses during first deployment. Understanding the separation between routing configuration and authorization configuration is the objective here.

*Domain (Udemy):* Integrate SQL solutions with Azure services


#### Starttest Q1 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 exposed through Data API Builder. Database1 contains: dbo.Order (order headers); dbo.OrderDetail (order lines related by OrderID); dbo.Procedure1 (inserts an order header and order lines in one transaction). A mobile app uses GraphQL. The app must submit orders by using dbo.Procedure1 and retrieve each order with its related order lines in one request. You need to update the Data API Builder configuration. Which configuration should you add?

**Options**

- A. A stored-procedure entity for dbo.Procedure1 as a mutation with read, and a one-to-one relationship from Order to OrderDetail.
- B. A stored-procedure entity for dbo.Procedure1 as a query with execute, and a one-to-many relationship from Order to OrderDetail.
- C. Table entities for Order and OrderDetail with read and create permissions, and no stored-procedure entity.
- D. A stored-procedure entity for dbo.Procedure1 as a mutation with execute, and a one-to-many relationship from Order to OrderDetail.

**Correct answer:** D

**Rationale (shown on screen):** The correct configuration exposes dbo.Procedure1 as a GraphQL mutation with execute permission because it performs database changes, and defines a one-to-many relationship so one order can return related order lines in a single GraphQL request. A query is for read operations, table entities do not use the required stored procedure for transactional order submission, read is not the action for stored-procedure execution, and a one-to-one relationship does not match order lines.

Screen result: A, B and C marked incorrect; D marked correct. Objective: 2.4 Integrate SQL solutions with Azure services.

#### Starttest Q7 (starttest.com, ITD version)

**Question**

You have a Data API Builder project that contains the following files: dab-config.json; dab-config.Development.json; dab-config.Production.json. The same container image is deployed to development and production. Each environment must load its own Data API Builder configuration file at runtime without renaming files. You need to configure the production deployment to use dab-config.Production.json. Which setting should you configure? Options: A. DAB_ENVIRONMENT; B. ENVIRONMENT; C. ASPNETCORE_URLS; D. DATABASE_CONNECTION_STRING.

**Correct answer:** A (DAB_ENVIRONMENT)

**Rationale (shown on screen):** DAB_ENVIRONMENT is the setting Data API Builder uses to select the environment-specific configuration file that overrides the base configuration at runtime. DATABASE_CONNECTION_STRING can be referenced for credentials, ASPNETCORE_URLS configures hosting URLs, and ENVIRONMENT is not the Data API Builder setting used to select the configuration file.

Screen result: A marked correct; B, C and D marked incorrect. Objective: 2.4 Integrate SQL solutions with Azure services.

#### Starttest Q8 (starttest.com, ITD version)

**Question**

You have a Data API Builder project for an Azure SQL database named Database1. The API will be hosted behind Azure Static Web Apps. The deployment environment contains a connection string variable named SQL_CONNECTION_STRING. Browser clients will call the API only from https://app1.contoso.com. You need to create the initial Data API Builder configuration. The solution must meet the following requirements: use Azure Static Web Apps authentication; keep database credentials out of the configuration file; expose REST endpoints under /data; disable GraphQL; allow browser calls only from https://app1.contoso.com. How should you configure dab init? Select the appropriate options in the answer area.

**Answer area (options and answers)**

- Database connection: @env('SQL_CONNECTION_STRING') (options shown: hard-coded connection string; @appsetting('SQL_CONNECTION_STRING'); @env('SQL_CONNECTION_STRING'); SQL_CONNECTION_STRING)
- Authentication provider: StaticWebApps (options shown: AzureAD; Simulator; StaticWebApps; Unauthenticated)
- REST path: /data (options shown: /api; /data; /graphql; /rest)

**Rationale (shown on screen):** The correct configuration references the connection string by using @env('SQL_CONNECTION_STRING'), uses the StaticWebApps authentication provider, and sets the REST path to /data. Using the variable name alone or a hard-coded connection string does not correctly keep credentials out of the configuration, @appsetting is not the Data API Builder environment-variable syntax, the other authentication providers do not meet the Azure Static Web Apps requirement, and the other REST paths do not match the required endpoint path.

Not captured: the GraphQL-disable and CORS (allowed origin) fields named in the requirements were not visible in the screenshots, so only the three targets above are recorded. Objective: 2.4 Integrate SQL solutions with Azure services.

#### Starttest Q10 (starttest.com, ITD version)

**Question**

You have a Data API Builder configuration that contains an entity named Entity1 for the dbo.Table1 table. dbo.Table1 contains the following columns: ProductID (primary key); ProductName; UnitPrice; UnitsInStock. A web app uses GraphQL only. The app queries a collection named products and filters by the fields name, price, and stockQuantity. You need to complete the entity configuration. The solution must meet the following requirements: disable REST for the entity; use the required GraphQL collection name; expose the required client-facing field names. How should you complete the configuration? Select the appropriate options in the answer area.

**Answer area (partial)**

The JSON shown has source (object dbo.Table1, type table), rest (enabled false) and graphql (enabled true, type singular "product", plural <blank>). The field-map key before ": {" is also blank, and the map is ProductID to id, ProductName to name, UnitPrice to price, UnitsInStock to stockQuantity.

- Plural (type.plural): "products" (options shown: "entity1s", "product", "products", "tables")
- Field-map key: "mappings" (options shown: "aliases", "columns", "fields", "mappings")

Verify this: the screenshots show the two drop-down options but no result screen, so these two answers are my inference from the requirements and the Data API Builder mapping syntax, not confirmed by the site. Objective not captured.

#### Starttest Q16 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 that contains a table named dbo.Table1. An application is hosted in Azure Container Apps. Browser and mobile clients can call HTTPS APIs but must not connect directly to Database1. You need to expose dbo.Table1 for application consumption. The solution must meet the following requirements: provide REST and GraphQL endpoints; allow read operations only; minimize custom API code. What should you configure?

**Options**

- A. A .NET minimal API in Azure Container Apps that queries dbo.Table1
- B. Data API Builder in Azure Container Apps with dbo.Table1 as a read-only entity
- C. A local Data API Builder container from the MSSQL extension
- D. A Fabric API for GraphQL item connected to Database1

**Correct answer:** B

**Rationale (shown on screen):** The correct configuration is Data API Builder in Azure Container Apps with dbo.Table1 defined as a read-only entity because it can expose Azure SQL objects through REST and GraphQL endpoints with minimal custom code. A .NET minimal API requires custom API implementation, a Fabric API for GraphQL does not match the Azure Container Apps hosting requirement for this Azure SQL API layer, and a local Data API Builder container is for local development rather than a deployed client-facing API.

Screen result: A, C and D marked incorrect; B marked correct. Objective: 2.4 Integrate SQL solutions with Azure services.

### Summary-only items (starttest, examtopics, certlibrary)

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 55 | starttest Q55 | REST caching for Entity1 | TTL 60 and cache level L1L2 | Dropdown placement not visible |
| 61 | starttest Q61 | Checkout through GraphQL | Stored-procedure entity with mutation operation and execute permission |  |

## 12. Entra ID, secrets and endpoint authentication

*3 complete Udemy questions, 1 complete starttest question, 1 summary-only item from other sources.*

#### 96. Udemy Set 1, Q10

**Question**

A data engineering team at a financial services company is building a Microsoft Fabric solution that exposes analytical data through REST and GraphQL endpoints. The security team requires that all API access be authenticated using OAuth 2.0 tokens issued by Microsoft Entra ID, and that only specific service principals assigned to an approved security group should be permitted to query the endpoints. Additionally, the team must ensure that tokens cannot be reused after expiration and that access can be revoked immediately if a service principal is compromised. Which combination of configurations should the team implement to meet these requirements?

**Correct answer:** Register an application in Microsoft Entra ID, assign the service principals to a security group, configure the Fabric workspace to use that security group for role-based access, and enable continuous access evaluation (CAE) on the Entra ID tenant to enforce near-real-time token revocation.

**Explanation (correct option):** Registering an application in Microsoft Entra ID and assigning service principals to a security group allows centralized, group-based access control that satisfies the requirement for only approved principals to access the endpoints. Enabling continuous access evaluation (CAE) ensures that revocation events—such as disabling a compromised service principal—are enforced within seconds rather than waiting for token expiration, directly meeting the immediate revocation requirement.

**Overall explanation:** Endpoints exposed from Microsoft Fabric authenticate through Microsoft Entra ID, so authorization is expressed by assigning access to a security group rather than to individual service principals. Group-based assignment scales as principals are added and removed and keeps the endpoint configuration stable. Token expiry alone does not satisfy an immediate revocation requirement, because an already-issued token remains valid for the rest of its lifetime. Continuous access evaluation closes that window by allowing the resource to reject a token as soon as a critical event such as a disabled principal is signalled. Combining group-based assignment with continuous access evaluation is what satisfies both the manageability and the revocation requirements.

*Domain (Udemy):* Implement data security and compliance


#### 152. Udemy Set 3, Q16

**Question**

An Azure Function with a SQL trigger binding has been assigned a system-assigned managed identity, and Microsoft Entra ID authentication is enabled on the target Azure SQL Database. The function still fails to connect. Which action must a database administrator take inside the database?

**Correct answer:** Create a contained database user for the managed identity from the external provider and add it to an appropriate database role.

**Explanation (correct option):** Authentication only succeeds once a principal for the identity exists inside the database itself. Adding that user to a role such as a reader role then supplies the authorization needed to read the monitored table.

**Overall explanation:** Passwordless connectivity has two independent halves, and a failure once the identity exists almost always lies in the second one. Enabling the identity and Entra ID authentication establishes who the caller is, but the database holds no record of that principal and therefore rejects the session. Creating a contained user from the external provider registers the identity inside the database, after which role membership or explicit grants determine what it may do. Least privilege usually means a read role for a source table and a targeted write grant for anything the function updates, rather than broad ownership. Distinguishing resource-level role assignments from in-database authorization is the troubleshooting skill this item targets.

*Domain (Udemy):* Integrate SQL solutions with Azure services


#### 162. Udemy Set 4, Q1

**Question**

An Azure DevOps pipeline deploys a SQL Database Project and currently contains a service principal client secret written in plain text in the YAML file, which is committed to the repository. The secret must be removed from source control while the pipeline continues to run unattended. What should be done?

**Correct answer:** Store the secret in Azure Key Vault, link a variable group to that vault, and reference the variable in the pipeline so the value is retrieved at run time.

**Explanation (correct option):** The secret then lives only in the vault, and the pipeline holds a reference rather than a value. Access is granted to the pipeline's service connection identity, which also produces an audit trail of retrievals.

**Overall explanation:** Anything committed to a repository must be assumed to be readable by everyone with access to it, including in the history after a later removal. Azure Key Vault provides a managed store with its own access policies, auditing, and rotation support, which keeps the secret out of the pipeline definition entirely. Linking a variable group to the vault makes the secret available to the pipeline as a variable whose value is fetched when the run starts, so the YAML holds only a name. The identity that the pipeline uses is granted retrieval rights on the specific secrets it needs, which keeps the blast radius small. Rotating the secret afterwards is essential, because a value that was once committed should be treated as compromised.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects


#### Starttest Q9 (starttest.com, ITD version)

**Question**

You have a .NET API named App1 hosted in Azure App Service. App1 uses Microsoft.Data.SqlClient and an App Service connection string named AZURE_SQL_CONNECTIONSTRING to connect to an Azure SQL database named DB1 on a logical server named Server1. Server1 has a Microsoft Entra admin configured. The current connection string contains a SQL username and password. You need to migrate App1 to passwordless authentication. The solution must meet the following requirements: remove secrets from the App Service connection string; minimize manual identity and database-permission configuration. What should you do?

**Options**

- A. Use Service Connector to create the Azure SQL connection by using a system-assigned managed identity.
- B. Enable a system-assigned managed identity for App1 only.
- C. Replace the connection string manually with an Active Directory Default authentication string.
- D. Assign the SQL DB Contributor Azure RBAC role to the App1 managed identity.

**Correct answer:** A

**Rationale (shown on screen):** The correct answer is to use Service Connector because it can create the App Service connection to Azure SQL by using a system-assigned managed identity and automate the related identity, database user, and role assignment steps. Enabling only the managed identity does not complete the database user and permission setup. Manually replacing the connection string removes the password but does not minimize administrative effort because the database access configuration remains manual. Assigning SQL DB Contributor is not sufficient because Azure RBAC for managing the database resource is separate from Azure SQL database authentication and data access.

Screen result: A marked correct; B, C and D marked incorrect. Objective: 2.1 Implement data security and compliance.

### Summary-only items (starttest, examtopics, certlibrary)

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 85 | certlibrary Q14 | SqlUsers permissions on SalesAPI (View and Edit only, Viewer role) | No, No, No as marked | Verify |

## 13. Security: RLS, masking, encryption and permissions

*8 complete Udemy questions, 3 complete starttest questions, 3 summary-only items from other sources.*

#### 125. Udemy Set 2, Q14

**Question**

A financial services company stores customer Social Security Numbers in an Azure SQL Database. The security team requires that database administrators and cloud operators must never be able to read plaintext values, even when querying the table directly. The application team has confirmed the client can be updated to use a driver that supports client-side encryption, and the only query pattern against the column is an exact-match lookup used to locate a single customer record. Which encryption approach should you implement?

**Correct answer:** Implement Always Encrypted with the column master key stored in Azure Key Vault and configure the column with deterministic encryption.

**Explanation (correct option):** Always Encrypted performs encryption and decryption inside the client driver, so the database engine and anyone with administrative access only ever see ciphertext. Deterministic encryption produces the same ciphertext for the same input, which is what allows the exact-match lookup to continue working.

**Overall explanation:** Always Encrypted separates the people who manage the data from the people who may read it by moving cryptographic operations into the client driver. The column master key is held in an external store such as Azure Key Vault, so administrators of the database never possess the key needed to decrypt column values. Encryption type then determines which query patterns survive: deterministic encryption always produces the same ciphertext for a given plaintext, which preserves equality comparisons, joins, and grouping. Transparent Data Encryption and Dynamic Data Masking both leave plaintext visible to privileged sessions and therefore fail the stated requirement. Matching the encryption type to the required query pattern is the key decision in this scenario.

*Domain (Udemy):* Implement data security and compliance


#### 126. Udemy Set 2, Q15

**Question**

A data engineering team at a financial services company uses Microsoft Fabric to process sensitive customer transaction data. The compliance team requires a complete audit trail of all data access and modification activities within the Fabric workspace. A Fabric administrator needs to enable auditing so that activities such as dataset queries, report views, and pipeline executions are captured and available for review. Which action should the administrator take to meet this requirement?

**Correct answer:** Enable the audit log search in the Microsoft Purview compliance portal and ensure that Microsoft Fabric activities are included in the unified audit log.

**Explanation (correct option):** Microsoft Fabric activity auditing is integrated with the Microsoft Purview compliance portal through the unified audit log. An administrator must ensure audit log search is enabled in the Microsoft Purview compliance portal, after which Fabric-specific activities (such as dataset access, report views, and pipeline runs) are captured and available for compliance review and investigation.

**Overall explanation:** Auditing in Microsoft Fabric surfaces through the unified audit log rather than through a per-workspace setting. Activities such as item access, dataset queries, report views, and pipeline runs are emitted as records that are collected centrally once audit log search is enabled for the organization. Compliance staff then search that log by activity type, user, workspace, or time range to reconstruct who did what and when. Because the log spans other Microsoft services as well, investigations that cross service boundaries stay in one place. Enabling the search capability is the administrative prerequisite, after which the records become available for review and export.

*Domain (Udemy):* Implement data security and compliance


#### 129. Udemy Set 2, Q18

**Question**

Regional sales managers query a Sales table in Azure SQL Database through a shared application, and each manager must see only the rows for their own region. The restriction must be enforced by the database rather than by the application, and existing queries must not be rewritten. Which approach should be implemented?

**Correct answer:** Create an inline table-valued function that evaluates the caller's identity against the region column, and bind it to the table with a security policy as a filter predicate.

**Explanation (correct option):** A filter predicate is applied by the engine to every query against the table, so the restriction cannot be bypassed by querying the table directly. Because it is transparent, existing queries continue to run unchanged and simply return fewer rows.

**Overall explanation:** Row-level security moves a filtering rule from application code into the engine, where it is applied consistently to every session. The rule itself is written as an inline table-valued function that receives the column to be evaluated and returns a row when access is permitted, typically by comparing the caller's identity against a mapping of users to regions. A security policy then binds that function to the table as a filter predicate, after which every select, update, and delete is silently constrained. Because the predicate is applied by the optimizer as part of the query, existing statements need no modification and there is no way to read around it. Writing the predicate function to be schema-bound and inline is important, since the optimizer must be able to fold it into the calling plan.

*Domain (Udemy):* Implement data security and compliance


#### 161. Udemy Set 3, Q25

**Question**

A financial services company has already protected a CreditCardNumber column in Azure SQL Database with Always Encrypted using randomized encryption, with the column master key held in Azure Key Vault. A new reporting requirement asks analysts to run range predicates and pattern searches against a separate EncryptedAnnualIncome column without the database engine or its administrators ever gaining access to plaintext outside a protected boundary. Which approach allows these richer predicates while preserving the protection guarantee?

**Correct answer:** Configure Always Encrypted with secure enclaves and enable the enclave-capable key so that range and pattern predicates are evaluated inside the protected enclave.

**Explanation (correct option):** Secure enclaves create an isolated region of memory that the database engine itself cannot inspect, where the driver can delegate operations on encrypted data. This permits comparison and pattern matching over randomized-encrypted columns while plaintext never becomes visible to administrators.

**Overall explanation:** Standard Always Encrypted restricts server-side computation because the engine holds only ciphertext, which is why randomized columns support no predicates at all and deterministic columns support equality alone. Secure enclaves extend the model by giving the engine a hardware or software isolated memory region that it cannot read into, where the client driver provisions column encryption keys for the duration of a query. Inside that boundary the enclave can evaluate range comparisons, pattern matching, and index seeks over randomized-encrypted data. The keys and plaintext never leave the enclave, so administrators of the database still cannot observe values. Selecting enclaves rather than downgrading the encryption type is what preserves both the query capability and the confidentiality guarantee.

*Domain (Udemy):* Implement data security and compliance


#### 163. Udemy Set 4, Q2

**Question**

After a masking rule is applied to a PhoneNumber column, most analysts see masked values as expected, but one analyst who was recently granted SELECT permission still sees complete unmasked numbers. The rule itself is confirmed to be present on the column and no queries have been changed. What is the most likely cause and the appropriate remediation?

**Correct answer:** The analyst is a member of a role holding the UNMASK permission, so that permission should be revoked from the principal or the role.

**Explanation (correct option):** The UNMASK permission causes masking rules to be bypassed for that principal, which produces exactly this symptom. Removing it from the analyst or from the role that carries it restores the masked output.

**Overall explanation:** Masking is evaluated per principal at query time, so an inconsistent result across users points to permissions rather than to the rule definition. The UNMASK permission exists precisely to allow nominated principals to read the underlying values, and it is inherited through role membership as well as granted directly, which makes it easy to acquire unintentionally. Highly privileged principals also see unmasked data, so a recently elevated account produces the same symptom. Diagnosis therefore starts by enumerating the effective permissions of the affected principal rather than by re-examining the mask. It is also worth remembering that masking never changes what is stored, so it complements rather than replaces access controls and encryption.

*Domain (Udemy):* Implement data security and compliance


#### 174. Udemy Set 4, Q13

**Question**

A table named TransactionData must remain fully queryable by the ReportingGroup for analysis, except that two columns holding a national identifier and an account number must never be returned to that group. All other columns must stay available, and existing queries that select the permitted columns must continue to work. Which approach should be used?

**Correct answer:** Apply column-level security by denying SELECT on the two sensitive columns to the ReportingGroup while leaving table-level SELECT in place.

**Explanation (correct option):** Column-level permissions restrict individual columns while the rest of the table remains readable, which matches the requirement precisely. Queries that select only permitted columns continue to succeed, and those that reference a restricted column are rejected.

**Overall explanation:** Column-level security narrows an existing table grant by denying SELECT on named columns to a specific principal. The table itself remains readable, so analysis that never touches the restricted columns is unaffected and continues to run without modification. When a query does reference a denied column, whether explicitly or through a wildcard projection, the engine rejects the statement rather than silently omitting the column, which makes the restriction unambiguous. This is a genuine access control because the values are never returned, unlike masking, which changes only how a value is rendered while leaving the underlying data intact. Selecting between table-level and column-level restriction based on how much of the table must remain usable is the core judgement here.

*Domain (Udemy):* Implement data security and compliance


#### 179. Udemy Set 4, Q18

**Question**

A SQL database in Microsoft Fabric contains several tables, one of which holds sensitive customer financial records. Only members of the FinanceAnalysts security group may query that table, while all other workspace members must retain access to the remaining tables. The solution must not change database-wide roles and must not create an additional database. What should the data engineer do?

**Correct answer:** Grant SELECT on the sensitive table to the FinanceAnalysts group and deny SELECT on that table to the other principals, leaving permissions on the remaining tables unchanged.

**Explanation (correct option):** Object-level permissions are granted and denied per securable, so SELECT can be controlled on a single table without altering database-level roles or moving data. A DENY overrides any GRANT inherited from a broader role membership, which makes the restriction reliable even when wider read access exists elsewhere in the database.

**Overall explanation:** Access to database objects is layered, and the correct layer depends on how narrow the restriction needs to be. Server-level and database-level roles are coarse and grant access to every object at once, which makes them unsuitable when one table must behave differently from its neighbours. The database engine exposes standard object-level permissions, so SELECT can be granted and denied per table without disturbing anything else in the database. A deny always overrides a grant inherited from elsewhere, which is what makes this reliable even when broader access exists at a higher level. Choosing the narrowest effective control, rather than restructuring the database, is the governance principle being assessed.

*Domain (Udemy):* Implement data security and compliance


#### 182. Udemy Set 4, Q21

**Question**

A healthcare organization stores a PhoneNumber column in a format such as 555-867-5309. Compliance requires that analysts see only the final four digits, with the preceding characters replaced so a value renders as XXX-XXX-5309. The data engineer alters the column to add a mask using the partial function with a prefix length of zero, the padding string XXX-XXX-, and a suffix length of four. What will an analyst who has SELECT permission but no additional privileges see?

**Correct answer:** XXX-XXX-5309, because no leading characters are exposed, the supplied padding is inserted, and the final four characters are revealed.

**Explanation (correct option):** The first argument controls how many leading characters remain visible, and zero means none are exposed. The padding string is then emitted literally and the last four characters of the stored value follow it.

**Overall explanation:** The partial masking function takes three arguments that map directly to the rendered output. The first is the number of characters retained from the start of the value, the second is a literal string emitted in place of everything that is hidden, and the third is the number of characters retained from the end. Setting the prefix count to zero means nothing from the beginning survives, so the visible result is the padding string followed by the requested trailing characters. Because masking is applied at query time and does not alter storage, the same column continues to hold the full value for principals permitted to see it. Reading the three arguments in order is what makes the rendered result predictable.

*Domain (Udemy):* Implement data security and compliance


#### Starttest Q4 (starttest.com, ITD version)

**Question**

You have an Azure SQL database for a multitenant application. The application connects by using a shared database user and sets SESSION_CONTEXT(N'TenantID') to the authenticated tenant ID. A table named dbo.Orders contains tenant order rows and includes a TenantID column. The database contains an inline table-valued function named Security.fn_TenantAccessPredicate. The function returns a row only when the supplied tenant ID matches the tenant ID in SESSION_CONTEXT. You need to enforce tenant isolation for dbo.Orders. The solution must meet the following requirements: allow tenants to read, update, and delete only their own rows; prevent tenants from inserting or updating rows for another tenant. Which security policy should you create?

**Options**

- A. A policy that uses only a filter predicate on TenantID.
- B. A policy that uses only block predicates after insert and after update.
- C. A policy that uses a filter predicate on TenantID and block predicates after insert and after update.
- D. A policy that uses a filter predicate on TenantID and block predicates before update and before delete.

**Correct answer:** C

**Rationale (shown on screen):** The correct policy uses a filter predicate to limit rows visible to the current tenant and block predicates after insert and after update to prevent new or changed rows from crossing tenant boundaries. A filter-only policy would not stop inserts for another tenant, and a block-only policy would not restrict which rows are returned by read operations. Using before-update and before-delete block predicates does not meet the insert and update enforcement requirement for tenant ownership.

Screen result: A, B and D marked incorrect; C marked correct. Objective: 2.1 Implement data security and compliance.

#### Starttest Q11 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named DB1 that contains a table named dbo.Patients. The table includes NationalId (a sensitive identifier used for exact-match searches) and BirthDate (a sensitive date displayed only to authorized users). A .NET application uses Microsoft.Data.SqlClient and a managed identity to access DB1. Database administrators manage data in DB1, and a security team manages an Azure Key Vault. You need to encrypt NationalId and BirthDate. The solution must meet the following requirements: support exact-match searches on NationalId; allow the application to insert, query, and decrypt protected values; prevent database administrators from viewing plaintext unless they are granted key access. Which configuration should you implement?

**Options**

- A. Use Always Encrypted, deterministic encryption for NationalId, randomized encryption for BirthDate, Key Vault key access for the application and database administrators, and column encryption in the client.
- B. Use Always Encrypted, randomized encryption for both columns, Key Vault key access for the application, and column encryption in the client.
- C. Use Transparent Data Encryption, a customer-managed key in Key Vault, database access for the application, and no client encryption changes.
- D. Use Always Encrypted, deterministic encryption for NationalId, randomized encryption for BirthDate, Key Vault key access for the application, and column encryption in the client.

**Correct answer:** D

**Rationale (shown on screen):** The correct configuration uses Always Encrypted, deterministic encryption for NationalId, randomized encryption for BirthDate, Azure Key Vault for the column master key, and client-side column encryption support for the application. Deterministic encryption supports exact lookups on NationalId, while randomized encryption is appropriate for BirthDate because it does not need equality search. Randomized encryption on NationalId would not support the required lookups. Transparent Data Encryption protects data at rest but does not prevent database administrators from viewing plaintext through database permissions. Granting database administrators key access breaks the required separation between data access and key access.

Screen result: A, B and C marked incorrect; D marked correct. Objective: 2.1 Implement data security and compliance.

#### Starttest Q12 (starttest.com, ITD version)

**Question**

You have an Azure SQL database that contains a table named dbo.Customers. The dbo schema also contains other tables. A database role named Role1 needs read access to rows in dbo.Customers only. You need to grant the required access. The solution must meet the following requirements: grant the least privilege required to read table rows; avoid granting access to other objects in the dbo schema; avoid granting object-management permissions. What should you grant?

**Options**

- A. SELECT on the dbo schema
- B. SELECT on dbo.Customers
- C. CONTROL on dbo.Customers
- D. VIEW DEFINITION on dbo.Customers

**Correct answer:** B

**Rationale (shown on screen):** The correct permission is SELECT on dbo.Customers because it grants read access to the specific table without extending permissions to other objects. Granting SELECT on the schema would include other tables and views in the schema, CONTROL would grant broader management rights than needed, and VIEW DEFINITION exposes metadata rather than table rows.

Screen result: A, C and D marked incorrect; B marked correct. Objective: 2.1 Implement data security and compliance.

### Summary-only items (starttest, examtopics, certlibrary)

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 53 | starttest Q53 | Server-level auditing for Server1 | Server-level scope; Log Analytics workspace destination |  |
| 54 | starttest Q54 | Dynamic data masking for support agents | Custom text mask exposing zero leading and four trailing characters |  |
| 76 | examtopics Q28 (Topic 2) | CustomerProfiles masking and RLS statements | Yes, No, Yes as marked | Admin statement looks wrong; verify |

## 14. Transactions, isolation and blocking

*3 complete Udemy questions, 2 complete starttest questions, 2 summary-only items from other sources.*

#### 101. Udemy Set 1, Q15

**Question**

A reporting workload in Azure SQL Database runs long analytical queries against tables that a transactional application writes to continuously. The reports must see a stable, committed view of the data for the duration of each query, and they must not block the writers or be blocked by them. Which concurrency setting should be applied?

**Correct answer:** Enable snapshot isolation on the database and run the reporting transactions under SNAPSHOT isolation.

**Explanation (correct option):** Snapshot isolation serves readers from row versions taken at the start of the transaction, so they see a consistent committed state without acquiring shared locks. Writers proceed unimpeded because readers never block them and are never blocked by them.

**Overall explanation:** Mixing a long analytical read with continuous writes is the classic case for row versioning rather than locking. Under snapshot isolation the engine maintains previous row versions in the version store, and a reading transaction is served the versions that were committed at the moment it began. That gives the reader a stable, transactionally consistent view for its whole duration without taking shared locks, so writers are neither blocked nor blocking. The cost is version store space in tempdb and the possibility of update conflicts if the snapshot transaction also writes, which is why it suits read-mostly reporting. Choosing versioning over a stricter locking isolation level is what satisfies both the consistency and the concurrency requirements.

*Domain (Udemy):* Optimize database performance


#### 109. Udemy Set 1, Q23

**Question**

You are a data engineer working with a SQL database in Microsoft Fabric. Users report that a daily report query is taking significantly longer than usual to complete. You investigate and discover that the query is being blocked by a long-running transaction from a data ingestion pipeline that holds locks on several tables. You need to identify the blocking session and terminate it with minimal impact to other active queries. Which dynamic management view (DMV) should you query FIRST to identify the blocking session ID in the database?

**Correct answer:** Query sys.dm_exec_requests and examine the blocking_session_id column to find the session that is blocking the report query.

**Explanation (correct option):** sys.dm_exec_requests contains a blocking_session_id column that directly identifies which session is blocking a given request. Querying this view and filtering for the blocked report query will immediately surface the session ID of the blocking transaction, making it the most direct first step for diagnosing blocking issues.

**Overall explanation:** Diagnosing a blocking chain starts by identifying which session is holding the resource that the waiting session needs. The request-level dynamic management view exposes one row per executing request and includes a column that names the session currently blocking it, which gives the answer directly without joining several views together. From there the blocking session can be inspected to see what it is doing and how long it has been running before any action is taken. Terminating the session releases its locks and allows the waiting queries to proceed, though the work it had performed is rolled back. Starting from the request view rather than the lock or wait views keeps the investigation short and targeted.

*Domain (Udemy):* Optimize database performance


#### 117. Udemy Set 2, Q6

**Question**

A data engineering team is developing a SQL database in Microsoft Fabric that processes financial transactions. A long-running reporting query reads account balances multiple times during its execution. Concurrently, other transactions are continuously updating those balances. The team notices that the reporting query returns different balance values for the same account within a single execution, causing inconsistent report totals. The team must use a pessimistic, lock-based isolation level. Which is the least restrictive lock-based transaction isolation level that eliminates the anomaly the team is observing?

**Correct answer:** REPEATABLE READ

**Explanation (correct option):** REPEATABLE READ holds shared locks on every row it reads until the end of the transaction, which prevents another transaction from modifying those rows. That eliminates the non-repeatable read the team observed, and it is the least restrictive lock-based level that does so. It still permits phantom rows, which the scenario does not require preventing.

**Overall explanation:** The scenario describes a non-repeatable read: a transaction reads the same row twice and sees different committed values because another transaction changed it in between. Isolation levels are the control for this, and the correct choice is the least restrictive one that eliminates the specific anomaly observed. READ UNCOMMITTED and READ COMMITTED both allow non-repeatable reads, so neither fixes the problem. REPEATABLE READ holds shared locks for the duration of the transaction, keeping previously read rows stable so a second read returns the same value. SERIALIZABLE would additionally prevent new rows from appearing within a queried range, which addresses phantom reads that the scenario never mentions and restricts concurrency further than necessary. Note that outside the lock-based family, SNAPSHOT isolation solves the same anomaly using row versioning without taking shared locks, and is generally the better choice when writers must not be blocked; the scenario constrains the answer to pessimistic levels specifically so that the ordering of the lock-based levels is what is being tested.

*Domain (Udemy):* Optimize database performance


#### Starttest Q13 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 that is used by an order-processing application. Read Committed Snapshot Isolation is enabled. Users report that order updates are timing out. While the issue occurs, you find the following session activity: Session 64 is sleeping, has one open transaction, and is not blocked by another session. Sessions 78, 79, and 83 are suspended while waiting on locks held by session 64. Sessions 78, 79, and 83 do not have open transactions. You need to release the locks that are causing the timeouts. The solution must affect the fewest sessions. What should you do?

**Options**

- A. Terminate sessions 78, 79, and 83.
- B. Enable snapshot isolation on Database1.
- C. Terminate session 64.
- D. Rebuild the indexes used by the order updates.

**Correct answer:** C

**Rationale (shown on screen):** The correct action is to terminate session 64 because it is the unblocked head blocker and has an open transaction that is holding locks needed by the suspended sessions. Terminating sessions 78, 79, and 83 affects more sessions and does not release the source locks. Enabling snapshot isolation does not clear locks from the current uncommitted transaction, and rebuilding indexes does not address the active blocking chain.

Screen result: A, B and D marked incorrect; C marked correct. Objective: 2.2 Optimize database performance.

#### Starttest Q14 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1. READ_COMMITTED_SNAPSHOT and snapshot isolation are enabled. A reporting transaction runs multiple aggregate queries while order-processing transactions continue to write data. Users report that one reporting transaction can return totals from different committed states. You need to configure the reporting transaction. The solution must meet the following requirements: return all queries from the same point in time; avoid blocking write transactions; return only committed data. Which transaction isolation level should the application use?

**Options**

- A. SNAPSHOT
- B. READ UNCOMMITTED
- C. SERIALIZABLE
- D. READ COMMITTED

**Correct answer:** A

**Rationale (shown on screen):** The correct isolation level is SNAPSHOT because it provides transaction-level consistency from one point in time while using row versioning to avoid blocking writers. READ COMMITTED with read committed snapshot provides statement-level consistency, not transaction-level consistency across multiple statements. SERIALIZABLE can increase blocking, and READ UNCOMMITTED can return dirty data.

Screen result: A marked correct; B, C and D marked incorrect. Objective: 2.2 Optimize database performance.

### Summary-only items (starttest, examtopics, certlibrary)

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 52 | starttest Q52 | Deadlock recurrence in usp_CancelOrder | Update dbo.Inventory before dbo.OrderLine so both procedures lock in the same order |  |
| 86 | certlibrary Q15 | Cause of blocking with an open explicit transaction | An explicit transaction was started but not committed or rolled back |  |

## 15. Stored procedures and error handling

*3 complete Udemy questions, 0 summary-only items from other sources.*

#### 94. Udemy Set 1, Q8

**Question**

You are a data engineer working with Microsoft Fabric. You are developing a stored procedure in a SQL database in Microsoft Fabric to process customer orders. The procedure must insert a new record into the Orders table and then update the Inventory table. If either operation fails, roll back all changes and record the error details in the ErrorLog table.

You write the following T-SQL code:

CREATE PROCEDURE usp_ProcessOrder

@CustomerID INT,

@ProductID INT,

@Quantity INT

AS

BEGIN

BEGIN TRY

BEGIN TRANSACTION;

INSERT INTO Orders (CustomerID, ProductID, Quantity, OrderDate)

VALUES (@CustomerID, @ProductID, @Quantity, GETDATE());

UPDATE Inventory

SET StockLevel = StockLevel - @Quantity

WHERE ProductID = @ProductID;

COMMIT TRANSACTION;

END TRY

BEGIN CATCH

-- Replace this comment with the appropriate code

END CATCH

END;

Which code block should replace the comment (--) to ensure that the transaction is rolled back and the error details are recorded in the ErrorLog table?

**Correct answer:** IF @@TRANCOUNT &gt; 0 ROLLBACK TRANSACTION;INSERT INTO ErrorLog (ErrorNumber, ErrorMessage, ErrorDate)VALUES (ERROR_NUMBER(), ERROR_MESSAGE(), GETDATE());

**Explanation (correct option):** This option first checks @@TRANCOUNT &gt; 0 to confirm an active transaction exists before issuing the rollback, which prevents a secondary error if no transaction is active. It then uses ERROR_NUMBER() and ERROR_MESSAGE() — the correct T-SQL error functions available within a CATCH block — to log accurate error details to the ErrorLog table.

**Overall explanation:** Error handling around a multi-statement transaction has a required order of operations. The catch block should first confirm that a transaction is still active before rolling back, because issuing a rollback with no open transaction raises a second error that masks the original one. The rollback should also precede any logging write, so the database is returned to a consistent state before another modification is attempted. Error details must be read using the dedicated error functions available inside a catch block, since the legacy global error variable resets after each statement and is therefore unreliable in that context. Following this sequence keeps both the data and the diagnostic record trustworthy when something fails.

*Domain (Udemy):* Implement programmability objects


#### 100. Udemy Set 1, Q14

**Question**

You are a data engineer at a retail company working in Microsoft Fabric. You need to create a stored procedure in a SQL database in Microsoft Fabric that accepts a date parameter and returns aggregated daily sales totals for that date. The stored procedure must also handle cases where no sales data exists for the provided date by returning a result set with zero values rather than an empty result set. Which T-SQL statement correctly defines this stored procedure?

**Correct answer:** CREATE PROCEDURE usp_GetDailySales @SaleDate DATEASBEGIN SELECT ISNULL(SUM(SalesAmount), 0) AS TotalSales, ISNULL(COUNT(OrderID), 0) AS TotalOrders, @SaleDate AS SaleDate FROM dbo.SalesOrders WHERE OrderDate = @SaleDate;END;

**Explanation (correct option):** SUM over an empty set returns NULL, so wrapping it in ISNULL guarantees a numeric zero. COUNT already returns 0 for an empty set, so ISNULL around it is harmless but redundant. Because the outer SELECT is an ungrouped aggregate query, it always returns exactly one row, which means the procedure produces a single row of zeros rather than an empty result set when no sales exist for the supplied date. The CREATE PROCEDURE syntax and parameter declaration are also valid Transact-SQL.

**Overall explanation:** An ungrouped aggregate query always returns exactly one row, but SUM applied to an empty set returns NULL rather than zero, which is the behaviour the requirement has to work around. Wrapping SUM in a null-replacement function such as ISNULL guarantees a numeric value regardless of whether any rows match the supplied date. COUNT behaves differently and already returns 0 over an empty set, so wrapping it is redundant rather than wrong. The procedure itself uses standard CREATE PROCEDURE syntax with the date supplied as a parameter used in the filter. Adding a HAVING clause would filter the single aggregate row away and produce an empty result set, and the OR REPLACE form of CREATE PROCEDURE is not valid Transact-SQL syntax.

*Domain (Udemy):* Implement programmability objects


#### 118. Udemy Set 2, Q7

**Question**

You are a data engineer working in Microsoft Fabric. You need to write a T-SQL stored procedure that transfers funds between two bank accounts in a SQL database in Microsoft Fabric. The procedure must ensure that if the debit from the source account succeeds but the credit to the destination account fails, the debit is rolled back. Additionally, any error details must be captured and re-raised to the calling application. Which T-SQL implementation correctly satisfies these requirements?

CREATE PROCEDURE TransferFunds

@SourceAccount INT,

@DestAccount INT,

@Amount DECIMAL(18,2)

AS

BEGIN

BEGIN TRANSACTION;

BEGIN TRY

UPDATE Accounts

SET Balance = Balance - @Amount

WHERE AccountID = @SourceAccount;

UPDATE Accounts

SET Balance = Balance + @Amount

WHERE AccountID = @DestAccount;

COMMIT TRANSACTION;

END TRY

BEGIN CATCH

ROLLBACK TRANSACTION;

DECLARE @Msg NVARCHAR(2048) = ERROR_MESSAGE();

RAISERROR(@Msg, 16, 1);

END CATCH

**Correct answer:** CREATE PROCEDURE TransferFunds

**Explanation (correct option):** This implementation wraps both UPDATE statements inside a single transaction with BEGIN TRANSACTION and COMMIT TRANSACTION, ensuring atomicity — if either update fails, the CATCH block executes ROLLBACK TRANSACTION to undo both operations. The use of THROW (without arguments) re-raises the original error with its full error number, severity, state, and message, satisfying the requirement to propagate error details to the calling application.

**Overall explanation:** A transactional procedure has three separate obligations, and a correct implementation addresses each one. Wrapping the two updates in an explicit transaction provides atomicity, so a failure after the debit cannot leave the accounts out of balance. A try and catch structure provides the control flow, with the rollback issued in the catch block so partial work is undone before anything else happens. Re-raising the error without arguments inside the catch block propagates the original error number, severity, state, and message to the caller, which the older raise mechanism cannot do because it constructs a new error. Checking a global error variable after each statement is unreliable in a multi-statement procedure because it reflects only the immediately preceding statement.

*Domain (Udemy):* Implement programmability objects


## 16. Triggers, change tracking and CDC

*4 complete Udemy questions, 3 summary-only items from other sources.*

#### 143. Udemy Set 3, Q7

**Question**

A retail company needs to synchronize an Inventory table in Azure SQL Database to a search index once every fifteen minutes. The synchronization job only needs to know which primary keys were inserted, updated, or deleted since its last run so it can re-read those current rows from the base table. Historical values are not required, and the team wants the lightest possible overhead and the smallest storage footprint on the source database. Which technology should be enabled?

**Correct answer:** Change Tracking on the Inventory table.

**Explanation (correct option):** Change Tracking records only the primary keys of changed rows and the operation type, which is precisely what a job that re-reads current rows requires. Its storage footprint and overhead are correspondingly smaller than a full change feed.

**Overall explanation:** Change Tracking and Change Data Capture look similar at first glance but answer different questions, and picking the lighter one when it suffices avoids unnecessary cost. Change Tracking is a synchronous, minimal mechanism that records the primary key of each changed row and the type of operation, letting a consumer ask which rows have changed since a given version number. It deliberately does not keep old values, so its storage requirement stays small and predictable, which suits a job that will read the current row anyway. Change Data Capture retains full row images from the log and is the correct choice only when the history itself is part of the requirement. Matching the mechanism to whether historical values are actually needed is the discrimination being tested.

*Domain (Udemy):* Integrate SQL solutions with Azure services


#### 147. Udemy Set 3, Q11

**Question**

A retail company needs to propagate row-level insert, update, and delete activity from an Orders table in Azure SQL Database to a downstream real-time pipeline. The pipeline requires the column values both before and after each change, the source applications cannot be modified, and the impact on the transactional workload must remain low. Which technology should be enabled on the database?

**Correct answer:** Change Data Capture on the Orders table, with a downstream reader that queries the generated change tables.

**Explanation (correct option):** Change Data Capture reads the transaction log asynchronously and writes both the old and new versions of each affected row into change tables. Because it works from the log rather than from triggers, it adds little overhead to the writing transactions and requires no application changes.

**Overall explanation:** Capturing a change feed with before and after images requires a mechanism that reads the transaction log rather than one that observes the current row. Change Data Capture does exactly that: a capture process scans the log asynchronously and populates per-table change tables in which updates appear as a pair of rows representing the old and new values, alongside insert and delete entries. Because capture happens after commit, writing transactions are not extended and application code remains untouched. Consumers read the change tables through the supplied enumeration functions using log sequence number boundaries, which makes incremental, resumable reads straightforward. Choosing log-based capture over trigger-based capture is the design decision this question assesses.

*Domain (Udemy):* Integrate SQL solutions with Azure services


#### 164. Udemy Set 4, Q3

**Question**

You manage a dbo.Products table in Azure SQL Database and need every UPDATE to record an audit row in dbo.Products_AuditLog containing the product key, the unit price before the change, the unit price after the change, and the time of the change. The trigger must fire once per statement and must handle statements that modify many rows at once. Which implementation is correct?

**Correct answer:** An AFTER UPDATE trigger that joins the inserted and deleted pseudo-tables on the product key and inserts one audit row per affected row in a single set-based statement.

**Explanation (correct option):** Joining inserted to deleted pairs the new and old version of each modified row, which yields both prices in one pass. A single set-based INSERT correctly handles a multi-row update because the pseudo-tables contain every affected row.

**Overall explanation:** Transact-SQL triggers fire once per statement rather than once per row, and the rows affected by that statement are exposed through the inserted and deleted pseudo-tables. For an update, inserted holds the post-change version of each row and deleted holds the pre-change version, so joining them on the primary key reconstructs a before-and-after pair for every modified row. Writing the audit insert as one set-based statement over that join is both correct for multi-row updates and far cheaper than a cursor. Assigning pseudo-table contents into scalar variables is the classic defect in this pattern because it silently truncates the work to a single arbitrary row. An INSTEAD OF trigger suppresses the original operation entirely and is reserved for cases where the trigger itself performs the modification.

*Domain (Udemy):* Implement programmability objects


#### 185. Udemy Set 4, Q24

**Question**

An application writes to a view in Azure SQL Database that joins two base tables. Inserts through the view currently fail because the engine cannot determine how to distribute the supplied columns across both tables. The application cannot be changed to write to the base tables directly. Which object should be created?

**Correct answer:** An INSTEAD OF INSERT trigger on the view that reads the supplied rows and inserts the appropriate columns into each base table.

**Explanation (correct option):** An INSTEAD OF trigger replaces the failing operation with logic the developer controls, so the ambiguity about which table receives which column is resolved explicitly. The application continues to issue an insert against the view unchanged.

**Overall explanation:** A view spanning more than one base table is generally not updatable, because the engine has no way to decide which underlying row each supplied column belongs to. An INSTEAD OF trigger resolves this by intercepting the data modification and substituting logic that the developer writes, so the operation against the view becomes a facade over explicit inserts into each base table. The rows the caller supplied are available through the inserted pseudo-table, which the trigger reads and distributes as required, handling key generation and ordering between the tables. Because the trigger replaces the original operation entirely, nothing is written unless the trigger writes it. This is the standard technique for making a joined view writable without changing the calling application.

*Domain (Udemy):* Implement programmability objects


### Summary-only items (starttest, examtopics, certlibrary)

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 64 | starttest Q64 | Keep embeddings synchronised with article changes | Change Event Streaming |  |
| 74 | starttest Q74 | Log table schema changes | Database-scoped DDL trigger for DDL_TABLE_EVENTS with EVENTDATA() |  |
| 77 | examtopics Q29 (Topic 2) | Trigger trgMaintenanceEvents_UpdateTimestamp ON clause | ON m.VehicleId = i.VehicleId; WHERE m.LastModifiedUtc <> i.LastModifiedUtc | ON clause looks wrong; MaintenanceId would match the requirement |

## 17. Table types: temporal, ledger, memory-optimized, external

*2 complete Udemy questions, 1 summary-only items from other sources.*

#### 88. Udemy Set 1, Q2

**Question**

A financial services company uses a SQL database in Microsoft Fabric. They need to track all changes made to a customer account balance table over time so that auditors can query the exact state of any account balance as it existed on any given date in the past. The solution must automatically maintain historical records without requiring custom application logic. Which type of specialized table should you implement?

**Correct answer:** A temporal table configured with SYSTEM_TIME versioning to automatically capture and retain historical row versions with valid time periods.

**Explanation (correct option):** A system-versioned temporal table automatically maintains a history table that stores previous row versions along with their valid time periods (SysStartTime and SysEndTime). Auditors can use the FOR SYSTEM_TIME AS OF clause to query the exact state of any account balance at any point in the past, with no custom application logic required.

**Overall explanation:** A system-versioned temporal table is the built-in answer when history must be retained automatically and queried as of a point in time. The engine adds period columns recording when each row version became current and when it ceased to be current, and it moves superseded versions into an associated history table on every update or delete. Auditors then query the table with a temporal clause naming a date, and the engine transparently resolves the result from the current and history data. Because the mechanism lives in the engine, no application logic, trigger, or scheduled snapshot process is required. Temporal tables address time travel specifically, which distinguishes them from ledger tables whose purpose is cryptographic tamper evidence.

*Domain (Udemy):* Design and implement database objects


#### 156. Udemy Set 3, Q20

**Question**

An order intake table in SQL Server receives extremely high concurrent insert rates from many sessions, and monitoring shows that latch contention on the last page of the clustered index is the dominant wait. The rows are short-lived and are moved to a reporting table within minutes. Which table design should be considered?

**Correct answer:** Implement the intake table as a memory-optimized table with a hash index on the insert key.

**Explanation (correct option):** Memory-optimized tables use a lock-free and latch-free structure, which removes the page-level contention that is dominating the workload. A hash index suits the point lookups used when rows are subsequently moved out.

**Overall explanation:** Last-page contention arises when many sessions insert into an ever-increasing key, so every insert targets the same page and sessions queue on its latch. Adding indexes or partitioning by a value that is identical for all current rows does not disperse that hot spot. Memory-optimized tables use an entirely different engine that maintains rows in structures requiring no latches or locks, which removes the contention rather than distributing it. They fit this workload particularly well because the data is short-lived and quickly moved elsewhere, so durability and memory footprint are manageable. Choosing among specialized table types according to the specific bottleneck observed is the design skill being assessed.

*Domain (Udemy):* Design and implement database objects


### Summary-only items (starttest, examtopics, certlibrary)

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 67 | starttest Q67 | Specialised table types | ProvenanceEvents append-only ledger; SensorArchive external; RelationshipModel graph node and edge |  |

## 18. Graph tables

*2 complete Udemy questions, 0 summary-only items from other sources.*

#### 142. Udemy Set 3, Q6

**Question**

A fraud analysis team models accounts as node tables and money movements as a Transfers edge table in Azure SQL Database. Analysts need to find funds that reach a flagged account through a chain of intermediate accounts, where the number of hops is not known in advance and may be anywhere from two to six. Which querying approach should be used?

**Correct answer:** Use the SHORTEST_PATH function with a recursive edge pattern and an occurrence quantifier, and project the traversed path with the aggregate path functions.

**Explanation (correct option):** A recursive pattern with a quantifier lets one expression match chains of varying length up to a bound. The path aggregate functions then return the sequence of nodes traversed so the chain can be inspected.

**Overall explanation:** Fixed MATCH patterns describe a shape of a known size and are the right tool when the number of hops is part of the question. Variable-length traversal is a different problem and is expressed with the shortest path capability, where an edge pattern is written recursively and followed by a quantifier that bounds how many times it may repeat. The engine then explores paths of each permitted length from the starting node and returns the shortest qualifying route to each reachable node. Because the result is a path rather than a single row, the values along it are projected using the path aggregate functions inside the SELECT list. Bounding the quantifier matters in practice, since an unbounded search over a dense transfer graph can expand very quickly.

*Domain (Udemy):* Write advanced T-SQL code


#### 160. Udemy Set 3, Q24

**Question**

You have an Employee node table, a Department node table, and a WorksIn edge table in Azure SQL Database. You need a query that returns pairs of employees who work in the same department, together with the department name, using the MATCH operator. Which expression correctly forms the pattern?

**Correct answer:** MATCH(e1-(w1)-&gt;d&lt;-(w2)-e2) with two aliases of the WorksIn edge table and a filter excluding the case where both employees are the same row.

**Explanation (correct option):** Aliasing the edge table twice lets each traversal bind to a separate WorksIn row while both arrive at the same department node. Adding a predicate that the two employee keys differ removes the trivial self-pairing.

**Overall explanation:** The MATCH operator expresses a traversal as an ASCII-art pattern in which arrows point from one node table alias through a named edge alias to another node alias. Finding two entities that share a relationship to a common node requires two separate hops into that node, which means the edge table must appear twice under different aliases so each hop binds to its own edge row. All aliases used in the pattern must also appear in the FROM clause, and the pattern itself is placed in the WHERE clause. A predicate comparing the two node keys is needed to discard the pairing of a row with itself, and a further inequality can be used to return each pair only once. Recognizing that shared-neighbour patterns need duplicated edge aliases is the central skill.

*Domain (Udemy):* Write advanced T-SQL code


## 19. T-SQL querying: JSON, regex, window functions and CTEs

*9 complete Udemy questions, 7 complete starttest questions, 4 summary-only items from other sources.*

#### 103. Udemy Set 1, Q17

**Question**

You are a data engineer working in Microsoft Fabric. You have a SQL database in Microsoft Fabric that contains an Orders table with the following structure: OrderID (INT), CustomerID (INT), OrderDate (DATE), OrderDetails (NVARCHAR(MAX)) The OrderDetails column stores JSON data in the following format:{"product": "Laptop", "quantity": 2, "price": 1299.99} You need to write a query that returns one row per order, with a new JSON array column called SummaryArray that combines the CustomerID and the product value extracted from OrderDetails into a JSON array. For example, a row should produce: [101, "Laptop"]. Which T-SQL query correctly produces this result?

**Correct answer:** SELECT OrderID, JSON_ARRAY(CustomerID, JSON_VALUE(OrderDetails, '$.product')) AS SummaryArrayFROM Orders;

**Explanation (correct option):** JSON_ARRAY() constructs a JSON array from a list of scalar values, making it the right function to combine CustomerID and the extracted product string into a single JSON array like [101, "Laptop"]. JSON_VALUE() correctly extracts the scalar string value from the OrderDetails JSON column using the path expression '$.product'.

**Overall explanation:** The JSON_ARRAY function builds a JSON array literal from a list of scalar arguments and evaluates once per row, which is what a per-row array column requires. JSON_VALUE is its companion for reading a single scalar out of a stored JSON document using a path expression. Composing the two produces an array whose first element is the relational column and whose second element is the extracted property, matching the required output shape. The aggregate form of array construction is a different function that collapses many rows into one array and is only appropriate with grouping. Choosing between the per-row constructor and the aggregate constructor is the distinction this item rests on.

*Domain (Udemy):* Write advanced T-SQL code


#### 106. Udemy Set 1, Q20

**Question**

You are a data engineer working in Microsoft Fabric. You need to write a T-SQL query against a SQL database in Microsoft Fabric to retrieve all customers from the Sales.Customers table who have placed at least one order with a total amount greater than 5000 in the Sales.Orders table. The query must use a correlated subquery to check for the existence of qualifying orders for each customer. Which T-SQL query correctly accomplishes this requirement?

**Correct answer:** SELECT c.CustomerID, c.CustomerNameFROM Sales.Customers AS cWHERE EXISTS ( SELECT 1 FROM Sales.Orders AS o WHERE o.CustomerID = c.CustomerID AND o.TotalAmount &gt; 5000);

**Explanation (correct option):** This query uses a correlated subquery with EXISTS, where the inner SELECT references c.CustomerID from the outer query, making it a true correlated subquery. For each row in Sales.Customers, the subquery is evaluated to check whether at least one order exists with TotalAmount &gt; 5000, which precisely matches the stated requirement.

**Overall explanation:** A correlated subquery is one whose inner query references a column from the outer query, which forces it to be evaluated in the context of each outer row. Pairing that pattern with an existence test is the idiomatic way to ask whether at least one related row satisfies a condition, because the engine can stop searching as soon as the first match is found. Selecting a literal inside the existence test is conventional, since the projected value is never used and only the presence of a row matters. An uncorrelated subquery would evaluate once and return a set to compare against, which answers a different question and can behave unexpectedly when nulls are present. Recognizing the reference back to the outer query is what identifies the correlated form.

*Domain (Udemy):* Write advanced T-SQL code


#### 124. Udemy Set 2, Q13

**Question**

You are a data engineer working with Microsoft Fabric. You have a SQL database that contains an Orders table with the following columns:

OrderID    INT

CustomerID INT

OrderDate  DATE

Items      NVARCHAR(MAX)

The Items column stores order items as a JSON array, for example:

[

{"ProductID":101,"Qty":2},

{"ProductID":205,"Qty":1}

]

You need to return one row for each item in every order, with OrderID, ProductID, and Qty exposed as separate columns.

Which T-SQL query correctly uses OPENJSON to return the required result?

SELECT

o.OrderID,

JSON_VALUE(o.Items, '$.ProductID') AS ProductID,

JSON_VALUE(o.Items, '$.Qty') AS Qty

**Correct answer:** SELECT

**Explanation (correct option):** OPENJSON with a WITH clause parses each element of the JSON array stored in Items and maps the ProductID and Qty properties to typed columns. The CROSS APPLY causes one output row to be generated per array element, correctly flattening the array into individual rows for every order item.

**Overall explanation:** Shredding a JSON array stored in a column into relational rows is done with the JSON table-valued function together with a schema definition. The with clause names each output column, gives it a type, and supplies the path to the property inside each array element, which produces typed columns rather than untyped text. Applying the function per row of the outer table requires a lateral join, so that each order contributes one output row for every element in its array. Without that lateral application the function has no row context and cannot reference the column holding the document. The result is a flat, typed rowset that behaves like any other table for filtering, aggregation, and joining.

*Domain (Udemy):* Implement programmability objects


#### 127. Udemy Set 2, Q16

**Question**

You are designing an Azure SQL Database to store customer order data. The Orders table contains a JSON column named order_details, which includes a status field. Analysts frequently query orders by the status value stored in the JSON, for example:

SELECT order_id, order_details

FROM dbo.Orders

WHERE JSON_VALUE(order_details, '$.status') = 'Shipped';

The table contains millions of rows, and these queries are performing poorly. You need to improve query performance for this filtering pattern while making the fewest possible changes to the existing schema.

What should you do?

**Correct answer:** Add a computed column that extracts the status value using JSON_VALUE, and create a nonclustered index on that computed column.

**Explanation (correct option):** Adding a computed column that uses JSON_VALUE(order_details, '$.status') and then creating a nonclustered index on that computed column allows the query optimizer to use the index when filtering on the extracted JSON value. This approach improves query performance with minimal schema redesign, as the existing JSON column and application code remain unchanged.

**Overall explanation:** Filtering on a value that lives inside a JSON document normally forces a scan, because the engine has no statistics or index structure for a property it must extract at runtime. A computed column that extracts the property with a scalar JSON function gives that value a name and a type, and persisting or indexing it lets the optimizer treat it like any other column. A nonclustered index on the computed column then supports a seek for equality predicates on the extracted value, which is what removes the scan. The stored JSON stays as it is, so no application change or schema redesign is needed and existing queries continue to work. This makes it the lowest-disruption option for a filtering pattern over semi-structured data.

*Domain (Udemy):* Optimize database performance


#### 136. Udemy Set 2, Q25

**Question**

A data engineer at a retail company is building a customer deduplication pipeline in Microsoft Fabric using a Warehouse. The source table dbo.customers contains customer names that were entered manually and may include typos or slight variations. The engineer needs to identify pairs of customer records where the names are very similar but not identical, using a threshold that returns only highly similar matches. Specifically, they want to use a function that returns a value between 0 and 100, where 100 represents an exact match, and they want to return only pairs with a similarity score of 85 or above. Which T-SQL query correctly accomplishes this goal?

**Correct answer:** SELECT a.customer_id, b.customer_id, EDIT_DISTANCE_SIMILARITY(a.customer_name, b.customer_name) AS similarity_scoreFROM dbo.customers aJOIN dbo.customers b ON a.customer_id &lt; b.customer_idWHERE EDIT_DISTANCE_SIMILARITY(a.customer_name, b.customer_name) &gt;= 85;

**Explanation (correct option):** EDIT_DISTANCE_SIMILARITY returns an integer between 0 and 100, where 100 indicates an exact match and higher values represent greater similarity. Using &gt;= 85 correctly filters for highly similar name pairs, and a.customer_id &lt; b.customer_id ensures each pair is returned only once without self-joins.

**Overall explanation:** Fuzzy matching functions differ in the scale they return, and the requirement dictates which one fits. A normalized similarity function returns a value between zero and one hundred where one hundred means the strings are identical, which maps directly onto a business threshold expressed as a percentage. A raw edit distance instead returns a count of character operations, so the same numeric threshold means different things for short and long names and cannot be applied uniformly. Another common function returns a fractional value between zero and one, which would require the threshold to be rescaled. Filtering on a similarity score at or above the stated cutoff isolates the near-duplicate pairs that a deduplication process should review.

*Domain (Udemy):* Write advanced T-SQL code


#### 173. Udemy Set 4, Q12

**Question**

A table named customer_data has a phone_number column holding values in mixed formats such as parenthesized area codes, hyphenated groups, digits only, and values prefixed with a country code. You need to return only the rows whose value matches a ten digit North American pattern, permitting an optional leading country code, optional parentheses around the area code, and hyphens or spaces as separators. Which approach should you use?

**Correct answer:** Filter with REGEXP_LIKE, passing the column and a pattern anchored at both ends that makes the country code and the separators optional.

**Explanation (correct option):** REGEXP_LIKE evaluates a pattern as a boolean predicate, which is exactly what a WHERE clause needs. Anchoring the pattern at the start and end prevents partial matches inside longer strings.

**Overall explanation:** Validating a format is a predicate problem, so the function chosen must return a truth value rather than a transformed string. REGEXP_LIKE takes the input expression and a pattern and can be placed directly in a WHERE clause, which keeps the filter declarative and set-based. Anchoring the pattern matters because an unanchored expression matches anywhere in the value, which would accept a valid number embedded in surrounding junk. Optional elements are expressed with a question mark quantifier and character classes cover the acceptable separators, which allows one expression to admit all four documented formats. The classic wildcard operators cannot express optionality or repetition and are therefore unsuitable for format validation of this kind.

*Domain (Udemy):* Write advanced T-SQL code


#### 183. Udemy Set 4, Q22

**Question**

A table named customer_contacts contains a phone_number column in inconsistent formats. The rows have already been validated, and you now need to produce a normalized output column named clean_phone that contains only the ten digits, together with a separate column holding just the three digit area code extracted from each value. Which combination of functions should you use?

**Correct answer:** Use REGEXP_REPLACE with a negated digit character class to remove every non-numeric character, and REGEXP_SUBSTR to return the first three digit group.

**Explanation (correct option):** Replacing everything that is not a digit collapses any of the input formats to the bare digits needed for clean_phone. REGEXP_SUBSTR returns the matched text itself, which is what extracting the area code requires.

**Overall explanation:** Normalization and extraction are transformation problems, so they call for the regular expression functions that return strings rather than the one that returns a predicate. A replacement driven by a negated digit class is format-agnostic: it removes parentheses, spaces, dots, and hyphens without needing to know in advance which ones appear, leaving only the digits. Extraction is different again, because the requirement is the matched text itself rather than a cleaned copy of the whole value, and the substring function returns exactly that occurrence. Choosing among the predicate, replacement, and extraction members of this function family based on the shape of the required output is the skill being assessed. Applying these transformations in a set-based projection also keeps the work in the engine rather than in client code.

*Domain (Udemy):* Write advanced T-SQL code


#### 184. Udemy Set 4, Q23

**Question**

Using a SQL database in Microsoft Fabric, you must first aggregate a sales table into one row per region and month, then add a column showing the rank of each month within its region by total sales, with tied months receiving the same rank and no gaps in the numbering. Which approach produces this result?

**Correct answer:** Aggregate in a common table expression, then apply DENSE_RANK partitioned by region and ordered by the monthly total in descending order.

**Explanation (correct option):** Aggregating first is necessary because the ranking must operate on monthly totals rather than individual sales rows. DENSE_RANK assigns equal values to ties and continues numbering without skipping, which matches the stated requirement exactly.

**Overall explanation:** Two distinct decisions are combined here. The first is sequencing: a ranking over aggregated values requires that the aggregation happen in an earlier logical step, which a common table expression provides cleanly by producing one row per region and month for the outer query to rank. The second is the choice of ranking function, since the three available functions treat ties differently. ROW_NUMBER never produces a tie and assigns arbitrary ordering among equal values, RANK repeats a value for ties and then skips ahead by the number of tied rows, and DENSE_RANK repeats the value and continues with the next consecutive number. A requirement for equal ranks with no gaps therefore points to only one of them, and reading the tie-handling clause carefully is what separates these functions.

*Domain (Udemy):* Write advanced T-SQL code


#### 186. Udemy Set 4, Q25

**Question**

You are querying a sales table with RegionID, SaleDate, and Revenue columns through a SQL database in Microsoft Fabric. You need each row to carry a running total of revenue for its region, accumulated in date order and restarting for each region. Which construct produces this result?

SUM(Revenue) OVER (

PARTITION BY RegionID

ORDER BY SaleDate

ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW

**Correct answer:** SUM(Revenue) OVER (

**Explanation (correct option):** Partitioning restarts the accumulation for each region and ordering by date defines the sequence in which rows accumulate. The explicit frame from the start of the partition to the current row is what makes the aggregate cumulative rather than a partition total.

**Overall explanation:** A window function keeps every detail row while computing an aggregate over a defined set of neighbouring rows. The partition clause divides the result into independent groups so the calculation restarts at each region boundary, and the order clause fixes the sequence within a partition. The frame clause then states which rows contribute to each calculation, and a frame beginning at the start of the partition and ending at the current row is the definition of a running total. Omitting the frame while supplying an order clause defaults to a range-based frame that groups rows sharing the same ordering value, which produces subtly different results when several sales occur on one date. Stating the frame explicitly makes the intent unambiguous and is the recommended practice.

*Domain (Udemy):* Write advanced T-SQL code


#### Starttest Q19 (starttest.com, ITD version)

**Question**

You have an Azure SQL database that contains a table named dbo.Employee. The table stores an organizational hierarchy and includes the following columns: EmployeeID, which identifies the employee; ManagerID, which identifies the employee's manager and is NULL for top-level employees; DisplayName, which stores the employee name. You need to return all employees in the hierarchy, including top-level employees. The result must include a Depth value that starts at 0 for top-level employees and increases by 1 for each lower level. Which query pattern should you use?

**Options**

- A. A nonrecursive CTE that starts with ManagerID IS NULL and joins only the first level of direct reports.
- B. A recursive CTE that starts with ManagerID IS NOT NULL and matches each employee's ManagerID to the prior level's EmployeeID.
- C. A recursive CTE that starts with ManagerID IS NULL and matches the prior level's ManagerID to each employee's EmployeeID.
- D. A recursive CTE that starts with ManagerID IS NULL and matches each employee's ManagerID to the prior level's EmployeeID.

**Correct answer:** D

**Rationale (shown on screen):** The correct pattern uses a recursive CTE that starts with top-level employees and recursively joins each employee's ManagerID to the prior level's EmployeeID, which expands the hierarchy from managers to all lower-level employees while incrementing depth. Starting with non-top-level employees excludes the root rows, reversing the join direction walks the hierarchy incorrectly, and a nonrecursive one-level join cannot return all lower levels.

Screen result: A, B and C marked incorrect; D marked correct. Objective: 1.3 Write advanced T-SQL code.

#### Starttest Q21 (starttest.com, ITD version)

**Question**

You have a SQL Server database that contains a table named dbo.Customers. The table stores customer profiles and includes a Preferences column of the json type. Preferences contains the following JSON properties: interests, an array of interest values; loyaltyTier, a scalar loyalty tier value. The order of values in interests varies by customer. You need to return customers whose interests array contains premium, regardless of the value's position in the array. Which predicate approach should you use?

**Options**

- A. Extract the interests array by using JSON_QUERY and compare it to a scalar value.
- B. Search the loyaltyTier property by using JSON_CONTAINS.
- C. Search the interests array by using JSON_CONTAINS with an array wildcard path.
- D. Compare the first element of the interests array by using JSON_VALUE.

**Correct answer:** C

**Rationale (shown on screen):** The correct approach uses JSON_CONTAINS against the interests array with an array wildcard path because the required value can appear in any array position. Comparing only the first array element would miss matches later in the array, extracting the array with JSON_QUERY does not test whether a scalar value exists in the array, and searching loyaltyTier checks the wrong JSON property.

Screen result: A, B and D marked incorrect; C marked correct. Objective: 1.3 Write advanced T-SQL code.

#### Starttest Q27 (starttest.com, ITD version)

**Question**

You have a SQL Server database that contains a table named dbo.LeadIntake. The table stores leads from web forms and includes the following columns: LeadID, which identifies the lead; PhoneText, which stores a U.S. phone number as entered by a user. PhoneText can include spaces, punctuation, and parentheses. You need to create a query that validates and normalizes the phone numbers. The solution must meet the following requirements: ignore formatting characters during validation; mark a row as valid only when the normalized value has exactly 10 digits; return the normalized phone number as digits only. How should you complete the SELECT statement? Each correct selection is worth one point.

**Answer area (completed statement)**

WITH NormalizedPhones AS (SELECT LeadID, REGEXP_REPLACE(PhoneText, '\D', '') AS PhoneDigits FROM dbo.LeadIntake) SELECT LeadID, CASE WHEN REGEXP_LIKE(PhoneDigits, '^\d{10}$') THEN N'Valid' ELSE N'Invalid' END AS PhoneStatus, PhoneDigits FROM NormalizedPhones;

- First selection (REGEXP_REPLACE pattern): '\D' (options shown: '[0-9]'; '\D'; '\d'; '\s')
- Second selection (REGEXP_LIKE pattern): '^\d{10}$' (options shown: '\d{10}'; '^\D{10}$'; '^\d{10}$'; '^\d{7,10}$')

**Rationale (shown on screen):** The correct completion removes non-digit characters from PhoneText and then validates that the normalized value contains exactly 10 digits from start to end. Removing digits would leave only formatting characters, removing numeric ranges would also remove the required output, and removing only spaces would leave punctuation. A pattern without anchors could match a 10-digit substring inside a longer value, a non-digit pattern validates the wrong character type, and a 7-to-10 digit range does not enforce the required 10-digit phone number.

Verify this: the screens show the dropdown options, but the selected values were hidden behind the open list, so both answers are taken from the rationale. Objective: 1.3 Write advanced T-SQL code.

#### Starttest Q28 (starttest.com, ITD version)

**Question**

You have a SQL database that contains a table named dbo.SensorReadings. The table includes DeviceId, which identifies the device; ReadingId, which identifies the reading; ReadingTime, which stores when the reading occurred; and Temperature, which stores the measured temperature. For each device, ReadingTime and ReadingId define the reading order. You need to return each reading with the previous and next temperature for the same device. The solution must meet the following requirements: compare readings only within the same device; use chronological order by reading time and reading ID; use the current temperature when an adjacent reading does not exist. How should you complete the query? Each correct selection is worth one point.

**Answer area (completed statement)**

SELECT DeviceId, ReadingId, ReadingTime, Temperature, LAG(Temperature, 1, Temperature) OVER SensorWindow AS PreviousTemperature, LEAD(Temperature, 1, Temperature) OVER SensorWindow AS NextTemperature FROM dbo.SensorReadings WINDOW SensorWindow AS (PARTITION BY DeviceId ORDER BY ReadingTime, ReadingId);

- PARTITION BY: DeviceId (options shown: DeviceId; ReadingId; ReadingTime; Temperature)
- ORDER BY: ReadingTime, ReadingId (options shown: DeviceId, ReadingId; ReadingId; ReadingTime DESC, ReadingId DESC; ReadingTime, ReadingId)

**Rationale (shown on screen):** The correct completion partitions by DeviceId so previous and next values are compared only within the same device, and orders by ReadingTime, ReadingId to apply the required chronological reading order. Partitioning by reading, time, or temperature would group rows incorrectly, and the other order choices do not match the required sequence.

Verify this: the screens show the dropdown options, but the final selected values were not visible in the captured images, so both answers are taken from the rationale. Objective: 1.3 Write advanced T-SQL code.

#### Starttest Q30 (starttest.com, ITD version)

**Question**

You have a query that returns one row per order. The result includes: CustomerID, which identifies the customer; SalesOrderID, which identifies the order; OrderDate, which stores the order date; and TotalDue, which stores the order total. You need to calculate a three-row trailing moving average of TotalDue separately for each customer. Rows must be ordered by OrderDate and then SalesOrderID. Which window definition should you use?

**Options**

- A. Partition by CustomerID, order by OrderDate and SalesOrderID, and use a row frame from two preceding rows through the current row.
- B. Partition by CustomerID, order by OrderDate and SalesOrderID, and use a row frame from the current row through two following rows.
- C. Partition by CustomerID without defining an order or row frame.
- D. Use one partition for all rows, order by OrderDate and SalesOrderID, and use a row frame from two preceding rows through the current row.

**Correct answer:** A

**Rationale (shown on screen):** The correct window definition partitions rows by CustomerID, orders each customer's rows by OrderDate and SalesOrderID, and uses a frame from two preceding rows through the current row to calculate a three-row trailing moving average. Using one partition would average across customers, using following rows would calculate a forward-looking average, and omitting the order and row frame would not define the required moving window.

Screen result: B, C and D marked incorrect; A marked correct. Objective: 1.3 Write advanced T-SQL code.

#### Starttest Q31 (starttest.com, ITD version)

**Question**

You have an Azure SQL database that contains a table named dbo.Products. The table stores product records and includes: ProductID, which identifies the product; CategoryID, an indexed category identifier; IsActive, an indexed active-status flag; and Name, the product name. A product search feature accepts a category ID and a search term. Product names can contain typos and word variants. You need to return active products in the selected category whose names are at least 70 percent similar to the search term. The solution must reduce the number of rows evaluated by the fuzzy matching function. Which approach should you use?

**Options**

- A. Apply the indexed category and active filters first, then keep rows with an EDIT_DISTANCE_SIMILARITY score of at least 70.
- B. Apply EDIT_DISTANCE_SIMILARITY to all product rows first, then keep rows with a score of at least 70.
- C. Apply the indexed category and active filters first, then keep rows with an EDIT_DISTANCE value of at least 70.
- D. Apply the indexed category and active filters first, then keep rows with a JARO_WINKLER_DISTANCE value of at least 0.70.

**Correct answer:** A

**Rationale (shown on screen):** The correct approach first narrows the candidate rows by using the indexed category and active-status filters, then applies EDIT_DISTANCE_SIMILARITY because that function returns a 0-to-100 similarity score and a value of 70 represents at least 70 percent similarity. EDIT_DISTANCE and JARO_WINKLER_DISTANCE return distance values rather than percentage similarity scores, so the stated thresholds do not express the requirement. Applying fuzzy matching to all rows would ignore the requirement to reduce the number of rows evaluated by the fuzzy function.

Screen result: B, C and D marked incorrect; A marked correct. Objective: 1.3 Write advanced T-SQL code.

#### Starttest Q32 (starttest.com, ITD version)

**Question**

You have a query that needs two common table expressions (CTEs): ProductSales, which summarizes sales by product; and HighValueProducts, which filters the summarized rows from ProductSales. You need HighValueProducts to reference ProductSales in the same statement. Which CTE definition pattern should you use?

**Options**

- A. Use two WITH clauses, define one CTE in each clause, and define ProductSales before HighValueProducts.
- B. Use one WITH clause, separate the CTE definitions with a comma, and define HighValueProducts before ProductSales.
- C. Use one WITH clause, omit the comma between CTE definitions, and define ProductSales before HighValueProducts.
- D. Use one WITH clause, separate the CTE definitions with a comma, and define ProductSales before HighValueProducts.

**Correct answer:** D

**Rationale (shown on screen):** The correct pattern uses a single WITH clause, separates multiple CTE definitions with commas, and defines ProductSales before HighValueProducts so the second CTE can reference the first. A second WITH clause is not valid for defining multiple CTEs in one statement, a forward reference to a later CTE is not allowed, and omitting the comma between CTE definitions is invalid syntax.

Screen result: A, B and C marked incorrect; D marked correct. Objective: 1.3 Write advanced T-SQL code.

### Summary-only items (starttest, examtopics, certlibrary)

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 62 | starttest Q62 | FOR JSON option for a single-row query | WITHOUT_ARRAY_WRAPPER |  |
| 69 | starttest Q69 | Extract closed-order item rows | CROSS APPLY OPENJSON on items with JSON_VALUE for scalars |  |
| 71 | starttest Q71 | Extract a product code with REGEXP_SUBSTR | Case-insensitive match returning capture group 1 |  |
| 84 | certlibrary Q13 | Extract the first phone number, digits only, and a validity status | REGEXP_SUBSTR; REGEXP_REPLACE with \D; REGEXP_LIKE = 1 | Different from starttest Q27 |

## 20. Functions, views and table-valued functions

*4 complete Udemy questions, 2 complete starttest questions, 1 partial starttest question, 2 summary-only items from other sources.*

#### 104. Udemy Set 1, Q18

**Question**

You are a data engineer working in Microsoft Fabric. You need to create a reusable view in a SQL database in Microsoft Fabric that joins the Sales table and the Customers table, returning only customers who have made at least one purchase. The view must be queryable by downstream reporting clients without exposing the underlying table structures. Which T-SQL statement correctly creates this view?

**Correct answer:** CREATE VIEW SalesCustomerView ASSELECT c.CustomerID, c.CustomerName, s.SaleAmountFROM Customers cINNER JOIN Sales s ON c.CustomerID = s.CustomerID;

**Explanation (correct option):** Using CREATE VIEW with an INNER JOIN ensures that only customers who have matching records in the Sales table (i.e., customers who made at least one purchase) are returned. This standard T-SQL syntax is fully supported in the database, and the view can be queried by reporting clients without exposing the underlying table structures.

**Overall explanation:** A view is the appropriate object for encapsulating a join that downstream consumers should query without knowing the underlying structure. It stores only a query definition, so each time it is selected from it reflects the current contents of the base tables rather than a snapshot. An inner join between the customer and sales tables naturally restricts the result to customers with at least one matching order, which satisfies the business rule without an additional filter. Downstream tools connect to the view exactly as they would to a table, and permissions can be granted on the view alone so the base tables need not be exposed. Creating a physical table from a select statement would freeze the data and defeat both the freshness and the abstraction goals.

*Domain (Udemy):* Implement programmability objects


#### 113. Udemy Set 2, Q2

**Question**

You are a data engineer at a retail company using a SQL database in Microsoft Fabric. Reporting teams repeatedly write the same filter logic against the SalesTransaction table. You need to create a reusable object that accepts a start date and an end date as parameters, returns the matching transaction rows with two derived columns for tax amount and net revenue, and can be referenced in the FROM clause of a query and joined to the DimProduct table. The object must consist of a single SELECT statement so the query optimizer can expand its definition into the calling query. Which type of object should you create?

**Correct answer:** An inline table-valued function that accepts the start date and end date and returns a single SELECT statement containing the transaction rows and the two derived columns.

**Explanation (correct option):** An inline table-valued function is defined as one SELECT statement with parameters, returns a rowset, and can be referenced in a FROM clause and joined like a table. Because the optimizer expands the function definition into the calling query, it also avoids the estimation problems associated with multi-statement alternatives.

**Overall explanation:** An inline table-valued function is the programmability object designed for a parameterized rowset that behaves like a table. It is written as a single RETURN statement containing one SELECT, so it accepts the start and end date parameters, projects the derived tax amount and net revenue columns, and can be joined to dimension tables directly in the FROM clause. The optimizer inlines the function body into the calling statement, which produces a single execution plan and accurate cardinality estimates. Scalar functions return one value, stored procedures cannot appear in a FROM clause, and views accept no parameters, so none of them satisfy the combination of parameterization and joinability. Understanding which programmability object supports parameters and set-based results is a core SQL database in Microsoft Fabric design skill.

*Domain (Udemy):* Implement programmability objects


#### 132. Udemy Set 2, Q21

**Question**

A data engineer at a retail company is working in Microsoft Fabric and needs to implement a reusable calculation in a SQL database in Microsoft Fabric. The engineer must create a scalar function that accepts an integer parameter representing a product's base price in cents and returns the price formatted as a decimal value in dollars (e.g., an input of 1999 returns 19.99). The function will be called frequently within SELECT statements across multiple reports. Which T-SQL statement correctly creates this scalar function in the database?

**Correct answer:** CREATE FUNCTION dbo.ConvertCentsToDollars (@PriceCents INT)RETURNS DECIMAL(10, 2)ASBEGIN RETURN CAST(@PriceCents AS DECIMAL(10, 2)) / 100;END

**Explanation (correct option):** Casting the integer input to DECIMAL(10, 2) before the division makes the expression a decimal division, so the fractional part is preserved. An input of 1999 yields 19.99, matching the declared return type of DECIMAL(10, 2), and the object is correctly created as a scalar function so it can be called from a SELECT list.

**Overall explanation:** Scalar functions encapsulate a calculation so that it can be reused across many queries with consistent results. The subtle issue in a currency conversion of this kind is integer division: dividing one integer by another discards the fractional part before any decimal formatting is applied. Casting the input to a decimal type with the required scale before the division ensures the fractional component is preserved and the returned value carries two decimal places. Declaring the return type to match that precision keeps the result stable regardless of how the caller consumes it. Being deliberate about type conversion order is what makes an apparently simple calculation correct.

*Domain (Udemy):* Implement programmability objects


#### 134. Udemy Set 2, Q23

**Question**

You are a data engineer at a retail company using a SQL database in Microsoft Fabric. You need to build a reusable object that returns a rowset of monthly sales summaries for a supplied fiscal year. The logic cannot be expressed as a single SELECT statement: it must first load candidate rows into a table variable, apply several conditional UPDATE statements that adjust figures for returns and supplier rebates, and only then return the finished rows. The object must still be referenced in a FROM clause and joined to other tables. Which type of object should you create?

**Correct answer:** A multi-statement table-valued function that declares a table variable, populates and adjusts it with procedural statements, and returns the table variable.

**Explanation (correct option):** A multi-statement table-valued function declares an explicitly defined return table, allows several procedural statements to populate and modify it, and still exposes its result in a FROM clause. This is the only function type that supports staged logic while remaining joinable.

**Overall explanation:** A multi-statement table-valued function is chosen when a parameterized rowset requires more than one statement to produce. Its body declares a return table with an explicit column list, then uses procedural statements such as INSERT and UPDATE to build and refine the rows before RETURN hands the table back to the caller. Because it still returns a table, it can appear in a FROM clause and be joined like any other rowset. The trade-off is that the optimizer cannot expand it into the calling query, so cardinality estimates are less accurate than with an inline function and the object should be reserved for logic that genuinely cannot be written as one SELECT. Recognizing when staged logic forces the multi-statement form is the distinguishing skill here.

*Domain (Udemy):* Implement programmability objects


#### Starttest Q24 (starttest.com, ITD version)

**Question**

You have a table named Sales.Customers. The table stores customer records and includes the following columns: CustomerID, CustomerName, Email, CreditCardNumber, IsActive. You need to create a reusable query object for analysts. The solution must meet the following requirements: return active customer contact information; prevent access to credit card numbers through the exposed object. What should you create?

**Options**

- A. A view that selects CustomerID, CustomerName, and Email without filtering rows
- B. A view that selects all customer columns where IsActive = 1
- C. A view that selects CustomerID, CustomerName, Email, and CreditCardNumber where IsActive = 1
- D. A view that selects CustomerID, CustomerName, and Email where IsActive = 1

**Correct answer:** D

**Rationale (shown on screen):** The correct answer is a view that explicitly selects only the allowed contact columns and filters rows to active customers, because the exposed object must restrict both the columns and rows available to analysts. Selecting all columns would expose CreditCardNumber, and CreditCardNumber directly violates the sensitive-column requirement, while omitting the active-customer filter would allow analysts to query inactive customers.

Screen result: A, B and C marked incorrect; D marked correct. Objective: 1.2 Implement programmability objects.

#### Starttest Q26 (starttest.com, ITD version)

**Question**

You have an Azure SQL database that contains a table named Sales.OrderLine. The table stores sales order line items and includes LineAmount, the gross amount before discount, and DiscountPct, the discount as a fractional value. Application queries repeatedly calculate the net amount from these two columns. The calculation is used in SELECT lists and WHERE predicates. You need to centralize the calculation as a reusable object. The solution must meet the following requirements: return one DECIMAL(12,2) value; be referenced directly in expressions and predicates. Which object should you create?

**Options**

- A. A stored procedure that selects the net amount
- B. A scalar function that returns the net amount
- C. A view that exposes the net amount for all rows
- D. An inline table-valued function that returns the net amount

**Correct answer:** B

**Rationale (shown on screen):** The correct answer is a scalar function because it returns a single value of a specified data type and can be used directly in SELECT lists, WHERE predicates, and other expressions. A stored procedure returns result sets or output values but cannot be embedded directly in an expression. An inline table-valued function returns a rowset, not a single scalar value. A view can expose a calculated column for table rows, but it does not provide a reusable scalar expression that can be called directly with values in different predicates.

Screen result: A, C and D marked incorrect; B marked correct. Objective: 1.2 Implement programmability objects.

#### Starttest Q35 (starttest.com, ITD version, partial)

**Question**

You have a SQL database that contains the following tables: sales.OrderLines (OrderID, OrderDate, and other columns cut off at the screen edge), sales.Customers (CustomerKey, ParentCustomerKey, and other columns cut off), and sales.Products (ProductKey, ProductName, and other columns cut off). UnitPrice is recorded when the order is placed. The rest of the scenario text is cut off at the screen edge in the screenshots. You need to create a reusable view for order-line queries. The requirements visible on screen are: return the sold-to customer name; calculate LineAmount by using the recorded unit price; preserve historical order lines if customer status changes (the last requirement is cut off). How should you complete the T-SQL statement? Each correct selection is worth one point.

**Answer area (partial; dropdown selections not captured)**

CREATE VIEW app.vw_OrderLineDetails AS SELECT o.OrderID, o.OrderDate, c.CustomerName AS SoldToCustomerName, p.ProductName, p.Category, o.OrderedQuantity * [dropdown not captured] ... FROM sales.OrderLines AS o INNER JOIN sales.Customers AS c ON [dropdown not captured] INNER JOIN sales.Products AS p ON o.ProductKey = p.ProductKey;

- Unit price dropdown options shown: o.DiscountRate; o.OrderedQuantity; o.UnitPrice; p.CurrentUnitPrice
- Join dropdown options shown: o.ShipToCustomerKey = c.CustomerKey; o.SoldToCustomerKey = c.CustomerKey; o.SoldToCustomerKey = c.CustomerKey AND c.IsActive = 1; o.SoldToCustomerKey = c.ParentCustomerKey

**Correct answers:** o.UnitPrice and o.SoldToCustomerKey = c.CustomerKey. The selected dropdown values are not visible in the captured images, but the rationale confirms both answers.

**Rationale (shown on screen):** The correct completion uses o.UnitPrice because line amounts should use the price recorded at order time rather than the current catalog price, which would change historical calculations. The correct join uses o.SoldToCustomerKey = c.CustomerKey; joining to the ship-to customer produces an incorrect amount, and adding an active-customer condition can exclude historical order lines. Objective: 1.2 Implement programmability objects.

Verify this: the selected dropdown values were not visible in the captured images.

### Summary-only items (starttest, examtopics, certlibrary)

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 68 | starttest Q68 | Inline table-valued function completion | RETURNS TABLE and CROSS APPLY Sales.GetCustomerOrders(c.CustomerID, 1000.00) |  |
| 72 | starttest Q72 | Reusable rowset with a parameter | Inline table-valued function |  |

## 21. Monitoring and performance analysis

*3 complete Udemy questions, 2 complete starttest questions, 1 summary-only item from other sources.*

#### 130. Udemy Set 2, Q19

**Question**

A data engineering team at a financial services company uses Azure SQL Database to support a critical reporting application. The team needs to monitor the following requirements:- Track slow-running queries that exceed a 5-second execution threshold- Correlate database performance issues with application-layer exceptions- Retain diagnostic data for 90 days for compliance auditing Which Azure Monitor configuration should the team implement to meet all three requirements?

**Correct answer:** Enable Azure SQL Database diagnostic settings to send metrics and logs to a Log Analytics workspace. Configure Application Insights to instrument the reporting application and link it to the same Log Analytics workspace using Azure Monitor Logs. Set the Log Analytics workspace data retention to 90 days.

**Explanation (correct option):** Sending Azure SQL Database diagnostics (including QueryStoreRuntimeStatistics) to a Log Analytics workspace enables KQL-based queries to identify slow-running queries exceeding 5 seconds. Linking Application Insights to the same Log Analytics workspace via Azure Monitor Logs (workspace-based Application Insights) allows cross-resource correlation of database performance data with application exceptions in a single interface, and the workspace retention can be set to 90 days to satisfy the compliance requirement.

**Overall explanation:** Correlating database behaviour with application behaviour requires the telemetry from both to land in the same place. Routing the database's diagnostic logs, including its query runtime statistics, into a Log Analytics workspace makes them queryable with the same language used for application telemetry. Connecting the application monitoring resource to that same workspace means a single query can join a slow statement to the exception the application raised at that moment. The threshold for what counts as slow is then applied in the query or in an alert rule rather than being fixed at collection time, which keeps the raw data available for other investigations. Retention is configured once at the workspace level, which is how a multi-month compliance requirement is satisfied without additional export processes.

*Domain (Udemy):* Integrate SQL solutions with Azure services


#### 138. Udemy Set 3, Q2

**Question**

During a business-critical reporting window, users report that dashboards backed by a SQL database in Microsoft Fabric have stopped returning. A data engineer needs to see which requests are currently executing or queued right now, how long each has been running, and which of them are consuming the most resources, so that a single offending request can be identified while the incident is still in progress. Which approach should the engineer take?

**Correct answer:** Open the Performance Dashboard for the SQL database in Fabric from the Performance summary button in the query editor, and review its current queries and blocking queries views to see what is running, for how long, and which requests are consuming the most resources.

**Explanation (correct option):** Microsoft Learn documents the Performance Dashboard as the built-in monitoring surface for a SQL database in Microsoft Fabric, opened from the Performance summary button in the query editor or from the item's context menu. It gives a one-stop view of the performance status of the database with query-level analysis and identification, including current blocking queries with session ID, blocking session ID and request status, which is what allows a single offending request to be isolated while an incident is still in progress.

**Overall explanation:** Live incident response and historical regression analysis need different instrumentation, and confusing the two wastes time during an outage. For a SQL database in Microsoft Fabric, Microsoft Learn documents the Performance Dashboard, reached from the Performance summary button in the query editor or from the item's context menu, as the built-in view of the database's performance status with query-level analysis, including currently blocking queries with session ID, blocking session ID and request status. The same live information is available by querying the dynamic management views that Fabric SQL database shares with Azure SQL Database, such as sys.dm_exec_requests. Query Store, by contrast, aggregates completed executions into intervals and is built for comparing performance across days rather than observing the present second. Resource health and activity logs operate at a coarser grain and describe platform availability rather than individual requests. Note that Query Performance Insight is an Azure SQL Database portal feature and is not the Fabric surface for this task.

*Domain (Udemy):* Optimize database performance


#### 159. Udemy Set 3, Q23

**Question**

A data engineer is investigating a sales aggregation query that has grown steadily slower over the past week. The engineer needs to determine whether the query is now running under a different execution plan than before, and to compare its recent average duration and CPU time against the values recorded when it was performing well, without building any custom collection. Which feature should the engineer use?

**Correct answer:** Use Query Store and review its regressed queries view to compare plans and runtime statistics across the period.

**Explanation (correct option):** Query Store persists query texts, the plans chosen for them, and aggregated runtime statistics over configurable time intervals. Its regressed queries view surfaces exactly the case where a query has more than one plan and the recent plan performs worse than an earlier one.

**Overall explanation:** Diagnosing a gradual slowdown requires history, which is what separates Query Store from live plan inspection. Query Store captures each distinct query, every plan the optimizer has produced for it, and aggregated runtime metrics such as duration, CPU time, logical reads, and execution count bucketed into time intervals. Because that history is retained automatically, a query that has acquired a second, slower plan can be identified without any bespoke logging. The regressed queries view ranks queries by how much a recent plan has degraded relative to an earlier one, which points directly at plan choice as the cause. Once the better plan is identified it can be forced, making Query Store both the diagnostic and the remediation path.

*Domain (Udemy):* Optimize database performance


#### Starttest Q6 (starttest.com, ITD version)

**Question**

You have a web API named App1 that uses an Azure SQL database named Database1. You have an existing Log Analytics workspace named Workspace1 and an existing storage account named Storage1. You need to configure Application Insights monitoring for App1. The solution must meet the following requirements: store Application Insights telemetry in Workspace1; export request logs and metrics to Storage1. Which configurations should you use? Drag each configuration to the correct target. Each configuration may be used once, more than once, or not at all. Configurations: AppInsights1 to Storage1; Classic AppInsights1; Database1 to Storage1; Storage1 to Workspace1; Workspace-based AppInsights1; Workspace1 to Storage1.

**Answer area (targets)**

- Application Insights resource: Workspace-based AppInsights1
- Diagnostic setting (export to Storage1): AppInsights1 to Storage1

**Rationale (shown on screen):** The correct configuration is workspace-based AppInsights1 because Application Insights telemetry must be stored in Workspace1. The diagnostic setting must be scoped to AppInsights1 and sent to Storage1 to export request logs and metrics from the monitored resource. Classic Application Insights does not meet the workspace-based requirement, and diagnostic settings scoped to the workspace, storage account, or database target the wrong resource for exporting Application Insights telemetry.

Verify this: the second drop zone was not visible in the screenshots, and its answer is taken from the rationale. Objective: 2.4 Integrate SQL solutions with Azure services.

#### Starttest Q17 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 that has Query Store enabled. Database1 supports a web application that issues many short SELECT statements for each page request. During peak periods, CPU and I/O utilization are low, but page latency is high. You need to use Query Performance Insight to identify queries that contribute to excessive database round trips during the past week. How should you configure Query Performance Insight? Select the appropriate options in the answer area. Each correct selection is worth one point.

**Answer area (options and answers)**

- View: Custom (options shown: Custom; Long Running Queries; Resource Consuming Queries)
- Metric: Execution count (options shown: CPU; Data IO; Duration; Execution count)

**Rationale (shown on screen):** The correct configuration uses the Custom view and the Execution count metric because the problem is frequent short queries that create excessive round trips, not high CPU, high I/O, or long-running queries. Resource Consuming Queries is not the best fit because it focuses on resource usage, Long Running Queries targets duration-heavy workloads, and CPU, Duration, and Data IO do not directly identify chatty queries.

Verify this: the screens show the dropdown options, but the final selected values were not visible, so both answers are taken from the rationale. Objective: 2.2 Optimize database performance.

### Summary-only items (starttest, examtopics, certlibrary)

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 51 | starttest Q51 | Find regressed queries and review runtime trends | Regressed Queries; Query Performance Insight |  |

## 22. Schema design, constraints and sequences

*3 complete Udemy questions, 2 complete starttest questions, 3 summary-only items from other sources.*

#### 105. Udemy Set 1, Q19

**Question**

You are designing an Azure SQL Database to store sales order data. You need to implement a table called SalesOrderDetail with the following business rules: - Each row must be uniquely identified by a combination of OrderID and LineNumber.- The ProductID column must reference valid products in the Product table.- The Quantity column must always contain a value greater than zero.- The DiscountPercent column should automatically store 0 if no value is provided during an INSERT. Which Transact-SQL statement correctly implements all four business rules?

**Correct answer:** CREATE TABLE SalesOrderDetail ( OrderID INT NOT NULL, LineNumber INT NOT NULL, ProductID INT NOT NULL, Quantity INT NOT NULL, DiscountPercent DECIMAL(5,2) NOT NULL DEFAULT 0, CONSTRAINT PK_SalesOrderDetail PRIMARY KEY (OrderID, LineNumber), CONSTRAINT FK_SalesOrderDetail_Product FOREIGN KEY (ProductID) REFERENCES Product(ProductID), CONSTRAINT CHK_Quantity CHECK (Quantity &gt; 0));

**Explanation (correct option):** This statement defines a composite PRIMARY KEY on (OrderID, LineNumber) to enforce unique row identification, a FOREIGN KEY on ProductID to enforce referential integrity with the Product table, a CHECK constraint ensuring Quantity &gt; 0, and a DEFAULT of 0 on DiscountPercent declared as NOT NULL — all four business rules are satisfied precisely.

**Overall explanation:** Each stated business rule maps to a specific constraint type, and a correct answer has to satisfy all of them simultaneously. A composite primary key over the two identifying columns enforces uniqueness and prevents nulls, while a foreign key to the product table enforces referential integrity. A check constraint validates the value range, and the operator matters because a greater-than-or-equal comparison would admit a value the rule forbids. A default supplies a value only when the column is omitted from an insert, so it must be paired with a not null declaration to guarantee that a value is always stored. Reading the operator and the null handling carefully is what separates a fully compliant statement from a nearly correct one.

*Domain (Udemy):* Design and implement database objects


#### 148. Udemy Set 3, Q12

**Question**

You are a data engineer using a SQL database in Microsoft Fabric. You need a sequence object named dbo.OrderIDSequence that generates order identifiers starting at 1000, increasing by 5 each time, and never exceeding 9999. When the maximum is reached the sequence must return to its starting point and continue issuing values rather than raising an error. Which statement creates this sequence?

CREATE SEQUENCE dbo.OrderIDSequence

AS INT

START WITH 1000

INCREMENT BY 5

**Correct answer:** CREATE SEQUENCE dbo.OrderIDSequence

**Explanation (correct option):** The start, increment, and bounds match the stated rules, and CYCLE instructs the engine to restart at the minimum value instead of raising an error at the ceiling. Setting the minimum equal to the start value ensures the restart returns to 1000.

**Overall explanation:** A sequence is a schema-scoped object that produces values independently of any table, and its behaviour is fully determined by the clauses supplied at creation. START WITH sets the first value issued, INCREMENT BY sets the step, and MINVALUE and MAXVALUE bound the range the object may occupy. The cycle setting decides what happens at the boundary: cycling restarts from the minimum for an ascending sequence, while the non-cycling default raises an error once the range is exhausted. Omitting an explicit maximum silently defers to the limit of the declared data type, which is a common source of unintended behaviour.

*Domain (Udemy):* Design and implement database objects


#### 151. Udemy Set 3, Q15

**Question**

A SQL database in Microsoft Fabric already contains a sequence object named dbo.OrderSequence. You need new rows inserted into dbo.Orders to receive the next sequence value automatically when the application's INSERT statement does not supply an OrderID, while still allowing an existing OrderID to be supplied explicitly during a data migration. Which approach should you use?

**Correct answer:** Add a DEFAULT constraint on the OrderID column that calls NEXT VALUE FOR dbo.OrderSequence.

**Explanation (correct option):** A default constraint supplies the next sequence value only when the INSERT statement omits the column, which is exactly the required behaviour. An explicit value provided during migration overrides the default with no additional configuration.

**Overall explanation:** Sequences are deliberately decoupled from tables, which is what allows the same generator to feed several tables or to be called before an insert takes place. Binding one to a column is done with a default constraint whose expression calls NEXT VALUE FOR against the sequence. Because a default only fires when the column is absent from the INSERT column list, explicit values continue to be accepted, which is the behaviour a migration needs and which an identity column makes awkward. Sequence values are also allocated outside the scope of the surrounding transaction, so a rollback consumes numbers permanently and gaps are expected rather than a defect. Understanding both the binding mechanism and the gap behaviour is required for correct key design.

*Domain (Udemy):* Design and implement database objects


#### Starttest Q22 (starttest.com, ITD version)

**Question**

You have an Azure SQL database for a retail application. The database contains the following tables: dbo.Customer, which has CustomerID as the primary key; dbo.SalesOrder, which has a required CustomerID column. Existing data has been cleaned so that every sales order references a valid customer, and a customer can have multiple sales orders. You need to prevent future orphaned sales orders when rows are inserted, updated, or deleted. What statement should you run?

**Options**

- A. ALTER TABLE dbo.SalesOrder ADD CONSTRAINT UQ_SalesOrder_CustomerID UNIQUE (CustomerID);
- B. CREATE INDEX IX_SalesOrder_CustomerID ON dbo.SalesOrder(CustomerID);
- C. ALTER TABLE dbo.SalesOrder ADD CONSTRAINT CK_SalesOrder_CustomerID CHECK (CustomerID > 0);
- D. ALTER TABLE dbo.SalesOrder ADD CONSTRAINT FK_SalesOrder_Customer FOREIGN KEY (CustomerID) REFERENCES dbo.Customer(CustomerID);

**Correct answer:** D

**Rationale (shown on screen):** The correct statement adds a foreign key from dbo.SalesOrder.CustomerID to dbo.Customer.CustomerID, which prevents future sales orders from referencing customers that do not exist and prevents customer changes that would leave related orders orphaned. Creating an index can improve lookup performance but does not enforce referential integrity. A unique constraint would prevent a customer from having multiple orders, which conflicts with the scenario, and a check constraint can validate only a local expression; it cannot confirm that the customer exists in another table.

Screen result: A, B and C marked incorrect; D marked correct. Objective: 1.1 Design and implement database objects.

#### Starttest Q23 (starttest.com, ITD version)

**Question**

You have an e-commerce product catalog. Each product has fixed fields for name, price, and category. Products also have category-specific attributes that vary by category. You need to design the table storage. The solution must meet the following requirements: support filtering and sorting by the fixed fields; add new category-specific attributes without changing the table schema; avoid duplicating fixed fields across category-specific tables. Which design should you use?

**Options**

- A. Define one JSON column that stores both the fixed fields and the category-specific attributes.
- B. Define one table per product category and duplicate the fixed fields in each table.
- C. Define typed columns for the fixed fields and a JSON column for the category-specific attributes.
- D. Define typed columns for the fixed fields and nullable columns for all category-specific attributes.

**Correct answer:** C

**Rationale (shown on screen):** The correct answer stores predictable product fields as typed relational columns and variable category-specific attributes in a JSON column, which supports both structured data access and flexible attributes without frequent schema changes. Nullable columns for every possible attribute would create a sparse and difficult-to-maintain table. One table per category would duplicate fixed fields and complicate cross-category queries. Storing all data in one JSON column would lose the benefits of typed columns for fields that are common to every product.

Screen result: A, B and D marked incorrect; C marked correct. Objective: 1.1 Design and implement database objects.

### Summary-only items (starttest, examtopics, certlibrary)

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 70 | starttest Q70 | Shared invoice numbering | Sequence |  |
| 73 | starttest Q73 | ReviewQueue constraints | CHECK on Rating (range unconfirmed); DEFAULT (0) on HelpfulVotes | Rating range not confirmed |
| 79 | certlibrary Q1 | Ingestion pipeline with malformed JSON and duplicate payloads (question text not captured) | DE: unique index on a hash of the payload and a check constraint validating JSON | Question text not captured |

## 23. Service tiers and migration

*0 complete Udemy questions, 1 summary-only items from other sources.*


### Summary-only items (starttest, examtopics, certlibrary)

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 56 | starttest Q56 | Migrating a 6 TB database that grows 1 TB a year | vCore purchasing, Hyperscale tier, provisioned compute |  |
