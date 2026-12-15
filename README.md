<h1 align="center">
  <a href="https://github.com/pnp/cli-microsoft365-mcp-server">
    <img alt="CLI for Microsoft 365 MCP Server" src="./assets/logo.png" height="150">
  </a>
  <br>CLI for Microsoft 365 MCP Server<br>
</h1>

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_CLI_for_Microsoft_365_MCP_Server-0098FF?style=flat-square&logo=visualstudiocode&logoColor=ffffff)](https://insiders.vscode.dev/redirect/mcp/install?name=CLI%20for%20Microsoft%20365%20MCP%20Server&config=%7B%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22-y%22%2C%22%40pnp%2Fcli-microsoft365-mcp-server%40latest%22%5D%7D) [![Install in VS Code Insiders](https://img.shields.io/badge/VS_Code_Insiders-Install_CLI_for_Microsoft_365_MCP_Server-24bfa5?style=flat-square&logo=visualstudiocode&logoColor=ffffff)](https://insiders.vscode.dev/redirect/mcp/install?name=CLI%20for%20Microsoft%20365%20MCP%20Server&config=%7B%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22-y%22%2C%22%40pnp%2Fcli-microsoft365-mcp-server%40latest%22%5D%7D&quality=insiders)

## 💡 Description

This MCP server allows the use of natural language to execute any CLI for Microsoft 365 commands. It may handle complex prompts that will be executed as a chain of CLI for Microsoft 365 commands that will try to fulfill the user's request. Thanks to this, you may manage many different areas of Microsoft 365, for example: Entra ID, OneDrive, OneNote, Outlook, Planner, Power Apps, Power Automate, Power Platform, SharePoint Embedded, SharePoint Online, Teams, Viva Engage, and many more...

## Choose an integration

Use either option independently, or use both if you want skill guidance alongside MCP tools. They are distributed separately: the MCP npm package does not include the agent skill files.

| Option | Choose it when | Distribution |
|----------|----------|----------|
| [MCP server](#set-up-the-mcp-server) | Your agent supports MCP and you want structured tools to search CLI commands, read command documentation, and run commands. | Install `@pnp/cli-microsoft365-mcp-server` from npm. |
| [Agent skills](#set-up-agent-skills) | Your agent supports skills and you want guidance for using the CLI interactively or writing PowerShell automation. | Use the skill files in [`.github/skills/`](https://github.com/pnp/cli-microsoft365-mcp-server/tree/main/.github/skills); they are not included in the MCP npm package. |

## 📦 Prerequisites

- Node.js 24.x or higher
- CLI for Microsoft 365 installed globally (`npm i -g @pnp/cli-microsoft365`)

## Set up the MCP server

<h3>
  👉 Check out the <a href="https://pnp.github.io/cli-microsoft365/user-guide/using-cli-mcp-server/" title="CLI for Microsoft 365 MCP Server Guide">CLI for Microsoft 365 MCP Server Guide</a>
</h3>

<h3>
  👉 Check out the <a href="https://www.youtube.com/watch?v=p1PRLgN3Cqk" title="Getting Started recording">Getting Started recording 🎬</a>
</h3>

This MCP server uses the globally installed [CLI for Microsoft 365](https://pnp.github.io/cli-microsoft365) that you need to install globally using `npm i -g @pnp/cli-microsoft365`.

After you install the CLI for Microsoft 365 perform the initial setup by running the:

```
m365 setup
```

For more information, please follow the [Log in to Microsoft 365](https://pnp.github.io/cli-microsoft365/user-guide/connecting-microsoft-365)

After you set up the CLI for Microsoft 365, please update its configuration using the following commands:

```
m365 cli config set --key prompt --value false
m365 cli config set --key output --value text
m365 cli config set --key helpMode --value full
```

This will ensure that the MCP server will get as much information as possible from the CLI for Microsoft 365 when an error occurs or when a command is not executed properly.

The MCP server will not do any authentication for you. You will need to first authenticate using CLI for Microsoft 365 using [m365 login](https://pnp.github.io/cli-microsoft365/cmd/login) command. Once you are authenticated, the MCP server will use the same authentication context when running any tool.

Lastly, install the MCP server on your preferred MCP client, referring to the instructions of the picked MCP host. Below, you may find guidance for VS Code.

After starting the server, use its `validate-cli-for-microsoft365-mcp-setup` MCP prompt to check the global CLI installation and recommended configuration without changing them. In VS Code, type `/mcp.` in chat and select the prompt for your server. Slash command names and availability depend on the MCP client. The checks run in the environment where the server runs.

### Add to VS Code

There are multiple ways to add the MCP server to VS Code. The most common way is to:

1. Open the Command Palette (Ctrl+Shift+P or Cmd+Shift+P on macOS) and type `MCP: Add Server`.
2. Select `Command (stdio)` as the server type.
3. Enter the command to run the MCP server, which is:

   ```
   npx -y @pnp/cli-microsoft365-mcp-server@latest
   ```
4. Name the server (e.g., `CLI for Microsoft 365 MCP Server`).

As a result, you should have the following configuration in your `.vscode/mcp.json` file:

```json
{
    "servers": {
        "CLI for Microsoft 365 MCP Server": {
            "type": "stdio",
            "command": "npx",
            "args": [
                "-y",
                "@pnp/cli-microsoft365-mcp-server@latest"
          ]
        }
    }
}
```

Now when you open the GitHub Copilot chat in VS Code, you should be able to select the `CLI for Microsoft 365 MCP Server` from the list of available MCP servers and start using it to manage Microsoft 365 using natural language. In the prompt specify that "Using CLI for Microsoft 365, I want you to..." and GitHub Copilot Agent will use the MCP server to execute your request.

### Add to GitHub Copilot CLI

If you are using [GitHub Copilot CLI](https://docs.github.com/en/copilot/concepts/agents/about-copilot-cli), you may add the CLI for Microsoft 365 MCP server to Copilot by doing the following:

1. First of all start the [Copilot CLI](https://www.npmjs.com/package/@github/copilot) by running:

```
  copilot
```

2. Use the copilot mcp command to add the MCP server:

```
  /mcp add
```

3. This will open up the MCP form where you need to fill in the following details:
- Server name: basically whatever you like, but do not use space bar characters, e.g `cli-microsoft365-mcp-server`
- Server type: select `Local`
- Command: `npx`
- Arguments: `"-y", "@pnp/cli-microsoft365-mcp-server@latest"`
Rest of the fields you may leave with default values.

After that click on `Ctrl+S` to save the MCP server and `q` to exit the MCP form. 
Now you should be able to use the CLI for Microsoft 365 MCP server in GitHub Copilot CLI by specifying it in your prompt, e.g. "Using CLI for Microsoft 365, I want you to...".

### Add to Claude

When using [Claude Desktop](https://claude.ai/desktop) you may add the MCP server by adding it manually to the Claude Desktop configuration.

#### Manually add to Claude Desktop configuration

1. In Claude Desktop, open Settings by clicking on the hamburger icon in the top left corner.
2. Select File > Settings (or press `Ctrl + ,`)
3. In the Developer tab, click Edit Config
  Note: If you don't see the Developer tab, you need to enable it first from Help > Enable Developer Mode.
4. This opens explorer, edit `claude_desktop_config.json` in your favorite text editor.
Add the following configuration to the file.

```json
{
  "mcpServers": {
    "CLI-Microsoft365": {
      "command": "npx",
      "args": ["-y", "@pnp/cli-microsoft365-mcp-server@latest"]
    }
  }
}
```

5. Exit Claude Desktop and restart it. Every time you make changes to the code or configuration, you need to restart Claude desktop for the changes to take effect.

> Note: In Windows, Claude doesn't exit when you close the window, it runs in the background. You can find it in the system tray. Right-click on the icon and select Quit to exit the application completely.

All done! You should now be able to use the `CLI-Microsoft365` MCP server in Claude Desktop.

### Add to Cursor

When using [Cursor](https://www.cursor.so/) you can add the MCP server by doing the following:

1. From the chat option pick the `Agent settings` option
2. Go to `Tools & MCP` tab and click on `New MCP server`
3. Modify the `mcp.json` configuration as follows:

```json
{
  "mcpServers": {
    "CLI for Microsoft 365 MCP Server": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@pnp/cli-microsoft365-mcp-server@latest"
      ]
    }
  }
}
```

4. Save and enable the 'CLI for Microsoft 365 MCP Server' in the `Tools & MCP` tab and wait for the tools to load.

## Set up agent skills

The skills are separate from the MCP server and are not included in its npm package. Browse the source files in [`.github/skills/`](https://github.com/pnp/cli-microsoft365-mcp-server/tree/main/.github/skills):

- [`cli-microsoft365/SKILL.md`](https://github.com/pnp/cli-microsoft365-mcp-server/blob/main/.github/skills/cli-microsoft365/SKILL.md) helps agents use `m365` commands directly from the terminal.
- [`cli-microsoft365-script/SKILL.md`](https://github.com/pnp/cli-microsoft365-mcp-server/blob/main/.github/skills/cli-microsoft365-script/SKILL.md) helps agents write PowerShell automation using `m365`.

To use a skill in another GitHub Copilot workspace, copy its folder into that workspace's `.github/skills/` directory. For other agents, follow the host's supported skills installation method. The MCP server is not required to use these skills.

## 📷 Use Cases

The below uses cases are only a few example how you may use this MCP server. It is capable of handling many different tasks, so feel free to experiment with it and basically manage all of Microsoft 365 using natural language.

Also you may check the [CLI for Microsoft 365 wiki](https://github.com/pnp/cli-microsoft365-mcp-server/wiki) to find more [scenarios](https://github.com/pnp/cli-microsoft365-mcp-server/wiki/1.-Scenarios) how ClI for Microsoft 365 can be used to manage Microsoft 365.

### Manage SharePoint Online

In the following example, the MCP server created a SharePoint list with new columns and populated it with a few test items.

prompt: 
"Add a new list to this site with title "awesome ducks". Then add new columns to that list including them in the default view. The first should be a text description columns and the second one should be a user column.
Then add 3 items to this list with some funny jokes about docs added in the description column and adding my user in the user column. use emojis 🙂"

![Screenshot of Visual Studio Code with GitHub Copilot chat with a prompt to create a new SharePoint list and a web browser presenting the newly created SharePoint list with newly created columns and items](assets/mcp-example-1.png)

### Manage Microsoft Teams

The following example shows how to create a new Microsoft Teams team and add a welcome post to the General channel.

prompt:
"Create a new Team on Teams with name "Awesome Ducks" and in the General channel adda a welcome post"

![Screenshot of Visual Studio Code with GitHub Copilot chat with a prompt to create a new Teams team and add a welcome post to the general channel and a web browser presenting the newly created Teams team with the welcome post](assets/mcp-example-2.png)

### Manage Power Platform solutions 

In the example, the MCP server disables a Power Automate flow.

prompt:
"can you check if I have HoursReportingReminder flow and if so disable it"

![Screenshot of Visual Studio Code with GitHub Copilot chat with a prompt to disable a PowerAutomate Flow and a web browser presenting the list of flows with one being disabled from the prompt](assets/mcp-example-3.png)

### Manage Planner

In the following example, the MCP server creates a new Planner plan with sample buckets and tasks.

prompt:
"can you create a new plan in planner to manage work for the awesome ducks. I need some sample buckets and tasks to get started"

![Screenshot of Visual Studio Code with GitHub Copilot chat with a prompt to create a new Planner plan and a web browser presenting the newly created plan with sample buckets and tasks](assets/mcp-example-4.png)

## MCP tools

| Tool | Description |
|----------|----------|
| m365SearchCommands | Searches CLI for Microsoft 365 commands using fuzzy search based on a query string. This is more efficient than getting all commands as it returns only relevant matches. Use this tool first to find relevant commands. |
| m365GetCommandDocs | Gets documentation for a specified CLI for Microsoft 365 command to be used by the Model Context Protocol to provide detailed information about the command along with examples, use cases, and option descriptions |
| m365RunCommand | Runs a specified CLI for Microsoft 365 command to be used by the Model Context Protocol to execute the command and return the result and reason over the response |
| m365GetBestPractices | Gets best practices for using CLI for Microsoft 365 in scripts, including guidance on authentication checking, error handling, output handling, and configuration |

## Skill reference

| Skill | Description |
|-------|-------------|
| [`cli-microsoft365`](.github/skills/cli-microsoft365/SKILL.md) | Guides Copilot on running `m365` commands directly in the terminal. Covers command syntax, authentication methods, output formatting, JMESPath filtering, and common patterns for managing SharePoint Online, Entra ID, Teams, Power Platform, and more. Use when asking Copilot to run CLI for Microsoft 365 commands interactively. |
| [`cli-microsoft365-script`](.github/skills/cli-microsoft365-script/SKILL.md) | Guides Copilot on writing PowerShell scripts that automate Microsoft 365 management using `m365` commands. Covers script setup, structured error handling with the `Invoke-CLICommand` helper, CI/CD authentication, batch operations, CSV processing, and security best practices. Use when asking Copilot to create automation scripts. |

## 🏗️ How to build and run it locally

Before anything, first run `npm install` to install all dependencies.

Then, in order to build the project run:

```
npm run build
```

### Running MCP in VS Code from local build

It is also possible to run the MCP server in VS Code from your local build so that it may be used by GitHub Copilot Agent.
First, start the CLI for Microsoft 365 MCP server using the command:

```
npm run start
```

Now go to VS Code GitHub Copilot Agent mode click on the tools icon, and select `Add more tools`. Then select `Add MCP server` and then `Command (stdio)` and enter the following command:

```
node FULL_PATH_TO_YOUR_PROJECT/dist/index.js
```

Click Enter and name it however you like. It is recommended to add it to `workspace` scope for testing. After that, open up your `.vscode/mcp.json` file and modify it so pass the environment variables needed for auth.

```json
{
    "servers": {
        "m365-mcp-server": {
            "type": "stdio",
            "command": "node",
            "args": [
                "FULL_PATH_TO_YOUR_PROJECT/dist/index.js" // e.g. C:/workspace/repo/microsoft-365-mcp-server/dist/index.js
            ]
        }
    }
}
```


## 🔗 Resources

- [typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk/tree/main)
- [MCP servers](https://github.com/modelcontextprotocol/servers?tab=readme-ov-file)
- [Official MCP Registry](https://registry.modelcontextprotocol.io/)
