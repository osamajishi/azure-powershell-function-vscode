# Creating a PowerShell Function in Azure from Visual Studio Code

Hands-on Azure laboratory demonstrating Azure Functions with PowerShell: creating a PowerShell function project with an HTTP trigger in Visual Studio Code, running and testing it locally with Azure Functions Core Tools, provisioning the storage account and Function App in Central US with Azure CLI from the VS Code PowerShell terminal, publishing the function, and validating the deployed endpoint in the browser.

---

## 1. Architecture & Provisioned Resources

### Core Infrastructure Topology

| Resource Type | Resource Name | Specification / Tier | Region / Location |
| :--- | :--- | :--- | :--- |
| **Function App** | `appfunc11574` | PowerShell 7.6 runtime, Functions version 4, Consumption plan | Central US |
| **App Service Plan** | `CentralUSPlan` | Y1 Dynamic (Consumption), functionapp kind | Central US |
| **Storage Account** | `str115742297488` | StorageV2, Standard_LRS, Hot access tier, HTTPS traffic only, blob public access disabled | Central US |
| **Function** | `HttpExample` | PowerShell HTTP trigger, anonymous authorization, GET and POST | Central US |
| **Resource Group** | Lab resource group (name not shown in the screenshots) | Containing the Function App, App Service plan and storage account | East US (resources in Central US) |

### Function App Configuration

| Setting | Value |
| :--- | :--- |
| Invoke URL | `https://appfunc11574.azurewebsites.net/api/httpexample` |
| Runtime stack | PowerShell 7.6 |
| Functions version | 4 |
| Hosting plan | Consumption (Y1 Dynamic) |
| Storage account | `str115742297488` (Standard_LRS) |
| HTTP trigger authorization | Anonymous |
| HTTP methods | GET, POST |
| HTTPS only | Not enforced in the exported template (`httpsOnly` false), although the HTTPS endpoint responded |
| Minimum TLS version | 1.2 |
| FTPS state | FTPS only |
| Basic publishing credentials (FTP and SCM) | Not allowed |
| Always On | Disabled |
| Function app scale limit | 200 |
| Number of workers | 1 |
| Client affinity | Disabled |
| Public network access | Enabled |
| Deployment | ZipDeploy push deployment, active, completed successfully |

The exported Azure Resource Manager template for the resource group is included in this repository as [`template.json`](template.json). It contains the storage account with its blob, file, queue and table services, the Consumption App Service plan, the Function App, its site configuration, the FTP and SCM basic publishing credential policies, the `HttpExample` function, the hostname binding and the deployment record.

---

## 2. Step-by-Step Implementation

### Step 1: Create the PowerShell Function Project in Visual Studio Code

Created a new PowerShell function project in Visual Studio Code at `C:\LocalFunctionProject` using the Azure Functions extension. The Azure output panel confirmed the project was created successfully, the PowerShell project was initialized for VS Code, and a new HTTP trigger named `HttpExample` was created. The project contains the standard PowerShell function structure: the `HttpExample` folder with `function.json`, `run.ps1` and `sample.dat`, plus `host.json`, `local.settings.json`, `profile.ps1` and `requirements.psd1` at the project root.

![Create PowerShell Function Project in VS Code](images/01-create-powershell-function-project-vscode.png)

*Visual Studio Code showing the created PowerShell project structure and the Azure panel confirming the project and the `HttpExample` HTTP trigger were created successfully.*

---

### Step 2: Install PowerShell Locally with winget

Installed PowerShell on the local machine from the VS Code PowerShell terminal:

```powershell
winget install --id Microsoft.PowerShell -e
```

winget found PowerShell version 7.7.1.0, downloaded the package, verified the installer hash and reported that it was successfully installed. This is the local PowerShell installation; the Function App in Azure runs the PowerShell 7.6 runtime recorded in the template.

![Install PowerShell with winget](images/02-install-powershell-with-winget.png)

*The VS Code terminal showing PowerShell 7.7.1.0 installed successfully with winget.*

---

### Step 3: Run the Function Locally with Azure Functions Core Tools

Started the function host locally from Visual Studio Code with the `func host start` task. Azure Functions Core Tools 4.17.0 started with Function Runtime Version 4.1055.300.26527, listed the `HttpExample` function at `http://localhost:7071/api/HttpExample` for GET and POST, and reported that the worker process started and initialized. Core Tools noted that `AzureWebJobsStorage` from local settings was skipped because it was already defined in the environment variables.

![Run Function Locally with Core Tools](images/03-run-function-locally-core-tools.png)

*Azure Functions Core Tools running the `HttpExample` function locally at `http://localhost:7071/api/HttpExample`.*

---

### Step 4: Test the Function Locally in the Browser

Browsed to `http://localhost:7071/api/HttpExample`. The function responded with the default HTTP trigger message: "This HTTP triggered function executed successfully. Pass a name in the query string or in the request body for a personalized response."

![Test Function Locally in Browser](images/04-test-function-locally-in-browser.png)

*The local function endpoint returning the successful HTTP trigger response in the browser.*

---

### Step 5: Execute the Function from Visual Studio Code

Executed the `HttpExample` function from Visual Studio Code. The terminal log showed the PowerShell HTTP trigger function processed the request and executed successfully in 351 ms, and VS Code displayed the executed function response. The host also reported an unhealthy storage health check entry because a timeout occurred while running the check, even though the function itself executed successfully.

![Execute Function from VS Code](images/05-execute-function-from-vscode.png)

*The function execution log in Visual Studio Code showing `HttpExample` executed successfully, with a storage health check timeout also reported.*

---

### Step 6: Create the Storage Account with Azure CLI

Created the storage account for the Function App from the VS Code PowerShell terminal:

```powershell
az storage account create --name str115742297488 --location centralus --sku Standard_LRS --allow-blob-public-access false
```

The command returned the storage account configuration with the Hot access tier, blob public access disabled and HTTPS traffic only enabled. The resource group name is covered in the screenshot, so it is not reproduced here.

![Create Storage Account with Azure CLI](images/06-create-storage-account-azure-cli.png)

*Azure CLI creating the `str115742297488` storage account in Central US with Standard_LRS.*

---

### Step 7: Create the Function App with Azure CLI

Created the Function App from the VS Code PowerShell terminal:

```powershell
az functionapp create --consumption-plan-location centralus --runtime powershell --runtime-version 7.6 --functions-version 4 --name appfunc11574 --storage-account str115742297488
```

Azure CLI showed the Flex Consumption recommendation notice and an error while trying to create and configure Application Insights for the Function App, but the Function App itself was created with availability state Normal. The exported template confirms the PowerShell version is 7.6 on the Y1 Dynamic Consumption plan in Central US.

![Create Function App with Azure CLI](images/07-create-function-app-azure-cli.png)

*Azure CLI creating the `appfunc11574` Function App with the PowerShell runtime in Central US, with an Application Insights configuration error also shown.*

---

### Step 8: Publish the Function to Azure

Published the local project to the Function App with Azure Functions Core Tools:

```powershell
func azure functionapp publish appfunc11574
```

The deployment uploaded the 2.17 KB archive, reported "Deployment completed successfully", synced the triggers, and listed the `HttpExample` HTTP trigger with its invoke URL `https://appfunc11574.azurewebsites.net/api/httpexample`.

![Publish Function App](images/08-publish-function-app.png)

*Publishing the project to `appfunc11574` completed successfully and listed the `HttpExample` invoke URL.*

---

### Step 9: Test the Deployed Function in the Browser

Browsed to `https://appfunc11574.azurewebsites.net/api/httpexample`. The deployed function responded over HTTPS with the same successful HTTP trigger message, confirming the PowerShell function was live in Azure.

![Test Deployed Function in Browser](images/09-test-deployed-function-in-browser.png)

*The deployed `HttpExample` endpoint returning the successful HTTP trigger response over HTTPS.*

---

### Step 10: Review the Function in the VS Code Workspace

Reviewed the local project in the Visual Studio Code Azure workspace view, which lists the Local Project with the `HttpExample` HTTP function under Functions, together with Local Settings. The executed function response notification from the earlier local execution was also visible.

![Function in VS Code Workspace](images/10-function-in-vscode-workspace.png)

*The Visual Studio Code Azure workspace showing the Local Project and its `HttpExample` HTTP function.*

---

### Step 11: Review the Resource Group

Reviewed the lab resource group in the Azure portal. The resource group itself is located in East US and contained exactly three resources, all in Central US: the `appfunc11574` Function App, the `CentralUSPlan` App Service plan and the `str115742297488` storage account. The portal showed no deployments, which is expected because the function was published with ZipDeploy rather than an ARM deployment.

![Resource Group Resources](images/11-resource-group-resources.png)

*The resource group containing the Function App, App Service plan and storage account in Central US.*

---

## 3. Validation Summary

- The PowerShell function project and the `HttpExample` HTTP trigger were created successfully in Visual Studio Code.
- PowerShell 7.7.1.0 was installed locally with winget for local development.
- Azure Functions Core Tools 4.17.0 ran the function locally at `http://localhost:7071/api/HttpExample`, and the browser returned the successful HTTP trigger response.
- Executing the function from Visual Studio Code succeeded in 351 ms, although a storage health check timeout was also reported by the local host.
- The `str115742297488` storage account and the `appfunc11574` Function App were created in Central US with Azure CLI, with the PowerShell 7.6 runtime on the Consumption plan, as confirmed by the exported template.
- An Application Insights creation error was shown during Function App creation, but the Function App was still created with availability state Normal.
- Publishing with `func azure functionapp publish` completed successfully, and the deployed endpoint `https://appfunc11574.azurewebsites.net/api/httpexample` returned the successful HTTP trigger response over HTTPS.
- The resource group contained only the Function App, the `CentralUSPlan` App Service plan and the storage account, all in Central US.

---

## 4. Skills Demonstrated

- Azure Functions PowerShell project creation in Visual Studio Code
- HTTP trigger function structure (`function.json`, `run.ps1`, `host.json`, `profile.ps1`, `requirements.psd1`)
- Local PowerShell installation with winget
- Local function hosting and debugging with Azure Functions Core Tools
- Azure CLI provisioning of a storage account and a PowerShell Function App
- Runtime version selection (PowerShell 7.6) and Consumption plan hosting in Central US
- Function publishing with `func azure functionapp publish`
- Local and deployed endpoint validation in the browser
- Resource group validation of provisioned Function App resources
- Azure Resource Manager template export
