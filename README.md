# Connecting Claude Desktop with Revit 2024 Using pyRevit and MCP Server for Revit Python

### Author: Syed Uzair Niaz Ali Shah

### Date: June 2026

---

# Objective

Connect Claude Desktop AI with Autodesk Revit 2024 so that Claude can:

* Read information from an open Revit project
* Query model elements, levels, and views
* Create and modify Revit elements
* Assist with BIM modeling and automation
* Execute Revit API-based operations through MCP (Model Context Protocol)

---

# System Requirements

## Software

1. Autodesk Revit 2024
2. pyRevit
3. Claude Desktop
4. Git for Windows
5. Python package manager (uv)
6. MCP Server for Revit Python

---

# Step 1: Install pyRevit

Download pyRevit from:

https://github.com/pyrevitlabs/pyRevit/releases

Install pyRevit.

Verify installation:

```powershell
pyrevit --version
```

Example output:

```powershell
pyrevit v6.4.0.26100+0515.06e6e8108e8aaccfbb7080163a437e19236a8533
You have the latest version.
```

Restart the computer.

Open Revit 2024.

Verify that the "pyRevit" tab appears in the ribbon.

---

# Step 2: Install MCP Server for Revit Extension

Inside Revit:

pyRevit → Extensions → Search

Search:

```
MCP
```

Select:

```
mcp-server-for-revit
```

Click:

```
Install Extension
```

The extension is installed in:

```
C:\Users\PC\AppData\Roaming\pyRevit\Extensions
```

---

# Step 3: Install Claude Desktop

Download and install:

https://claude.ai/download

Complete the installation.

---

# Step 4: Install uv

Open PowerShell:

```powershell
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Installation output:

```
everything's installed!
```

Then run this command:

```powershell
$env:Path = "C:\Users\PC\.local\bin;$env:Path"
```

Verify installation:

```powershell
uv --version
```

Example:

```powershell
uv 0.11.21
```

---

# Step 5: Clone MCP Server for Revit Python Repository

Navigate to Documents:

```powershell
cd $HOME\Documents
```

Clone using HTTPS:

```powershell
git clone https://github.com/mcp-servers-for-revit/mcp-server-for-revit-python.git
```

Do NOT use:

```powershell
git clone git@github.com:mcp-servers-for-revit/mcp-server-for-revit-python.git
```

unless GitHub SSH keys are configured.

Enter the project folder:

```powershell
cd .\mcp-server-for-revit-python\
```

---

# Step 6: Create Virtual Environment

Create environment:

```powershell
uv venv
```

Activate environment:

```powershell
.venv\Scripts\activate
```

Prompt becomes:

```powershell
(mcp-server-for-revit-python) PS C:\Users\PC\Documents\mcp-server-for-revit-python>
```

---

# Step 7: Install Dependencies

The README suggests:

```powershell
uv pip install -r requirements.txt
```

However, this produced dependency conflicts:

```
mcp==1.23.0 requires typing-inspection>=0.4.1
typing-inspection==0.4.0 pinned in requirements.txt
```

Solution:

Use:

```powershell
uv sync
```

Successful installation example:

```powershell
Resolved 34 packages
Installed 28 packages
```

Packages installed include:

* mcp
* httpx
* pydantic
* typer
* uvicorn
* typing-inspection
* etc.

---

# Step 8: Enable pyRevit Routes Server

Open:

Revit → pyRevit → Settings → Routes

Enable:

```
Routes Server
```

Save settings.

---

# Step 9: Verify Revit MCP Endpoint

Open browser:

```
http://localhost:48884/revit_mcp/status/
```

Successful response:

```json
{
  "status": "active",
  "health": "healthy",
  "api_name": "revit_mcp",
  "revit_available": true,
  "document_title": "Project1"
}
```

Meaning:

* Routes Server running
* Revit connected
* Open project detected
* MCP API healthy

---

# Step 10: Configure Claude Desktop

Locate:

```
%APPDATA%\Claude\claude_desktop_config.json
```

Example path:

```
C:\Users\PC\AppData\Roaming\Claude\claude_desktop_config.json
```

Use:

```json
{
  "mcpServers": {
    "Revit Connector": {
      "command": "uv",
      "args": [
        "run",
        "--with",
        "mcp[cli]",
        "mcp",
        "run",
        "C:\\Users\\PC\\Documents\\mcp-server-for-revit-python\\main.py"
      ]
    }
  }
}
```

Important:

The correct target is:

```
C:\Users\PC\Documents\mcp-server-for-revit-python\main.py
```

---

# Step 11: Restart Applications

Close:

* Claude Desktop
* Revit

Terminate all Claude processes in Task Manager.

Reopen:

1. Revit 2024
2. Open a project
3. Claude Desktop

---

# Step 12: Verify Connection

Test prompt:

```
What is the current Revit document title?
```

Response:

```
The current Revit document title is Project1.
```

Test prompt:

```
Get the Revit status.
```

Response:

```
Status: Active
Health: Healthy
API: revit_mcp
Current Document: Project1
Revit Available: True
```

This confirms successful integration.

---

# Final Architecture

Claude Desktop

  ↓

MCP Server (main.py)

   ↓

pyRevit Routes Server (localhost:48884)

   ↓

Revit 2024 API

   ↓

Open Revit Project

---

# Capabilities After Successful Setup

The integration can:

- Get model information
- List levels
- List views
- Get active view
- Get elements in current view
- Query families and categories
- Place certain elements
- Export view images
- Execute Revit API operations
- Assist in BIM automation and learning

---

# Recommended Use Cases for an MEP BIM Engineer

Electrical:

* List electrical equipment
* Generate schedules
* Analyze parameters

HVAC:

* Query ducts and equipment
* Inspect families
* Create views

Plumbing:

* Inspect pipes and accessories
* Generate schedules

BIM Coordination:

* Summarize models
* Review views
* Assist in repetitive tasks

---

# Safety Recommendations

1. Always work on a copy of the project.
2. Save before allowing AI to modify geometry.
3. Build models incrementally.
4. Verify each AI action.
5. Avoid using experimental tools on production projects.

---

# Conclusion

Claude Desktop was successfully connected to Revit 2024 through pyRevit and MCP Server for Revit Python. The system now allows AI-assisted querying, analysis, and automation of Revit models, making it a powerful learning and productivity tool for BIM and MEP engineering workflows.
