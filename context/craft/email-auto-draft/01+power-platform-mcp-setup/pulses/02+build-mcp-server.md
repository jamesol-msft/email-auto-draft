# Pulse 2: build-mcp-server

**Stage**: execution | **Role**: backend | **Status**: pending

## Objective

Build PowerPlatformConnectorSkill.exe from C# source, verify output, copy to plugin mcp-server/ directory with dependencies

## Tasks

- [ ] Verify .NET 8.0 SDK is installed (pre-flight check)
- [ ] Navigate to workiqdatateam/poc/PowerPlatformConnectorSkill directory
- [ ] Run `dotnet restore` to restore NuGet packages
- [ ] Run `dotnet build -c Release` to compile the MCP server
- [ ] Verify build output in bin/Release/net8.0/PowerPlatformConnectorSkill.exe
- [ ] Create mcp-server/ directory in plugin root
- [ ] Copy PowerPlatformConnectorSkill.exe to mcp-server/
- [ ] Copy required .dll dependencies (Microsoft.Identity.Client.dll, Newtonsoft.Json.dll, etc.)
- [ ] Document exact dependency list for deployment

## Success Criteria

- Build completes without errors
- PowerPlatformConnectorSkill.exe exists and is executable
- All required dependencies copied to mcp-server/
- Executable size is reasonable (~1-5MB)
