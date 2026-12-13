# C-Sweet Personal Financial Planner

Measure goal progress and illustrate cash coverage from reviewed totals.

## Use in C-Sweet

Review the manifest and requested permissions before installing the release from [GitHub](https://github.com/CrosswiredStudios/CSweet.Agent.Finance.PersonalFinancialPlanner/releases/latest). Hire the Personal Financial Planner from the agent marketplace.

Open Finance → Books & planning. Choose a specialist, check the amounts in the summary draft, then send it privately. The report is based on the selected currency, year and posted records. The response contains arithmetic and follow-up questions. There is no automatic account grant, model call, payment, filing or ledger mutation. Messages follow the chat retention policy.

## Build and test

Use .NET 10 and Python 3. With the pinned SDK dependencies available, run these commands from the repository root.

```sh
dotnet build src/FinanceSpecialist/FinanceSpecialist.csproj -c Release
dotnet src/FinanceSpecialist/bin/Release/net10.0/FinanceSpecialist.dll --self-test
dotnet pack src/FinanceSpecialist/FinanceSpecialist.csproj -c Release --no-build
```

The release workflow prepares pinned dependencies, verifies the manifest and runtime version, and packages the Linux x64 bundle with its SHA-256 checksum. To publish an update, synchronize the manifest, project and runtime versions, add the matching file in `releases/`, and run the release workflow on main.
