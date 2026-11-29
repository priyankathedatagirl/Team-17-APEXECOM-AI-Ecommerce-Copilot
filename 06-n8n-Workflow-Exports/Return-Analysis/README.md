# Returns Management – n8n Workflow Exports

This folder contains the n8n workflow exports for the Returns Pattern Analysis module.

The automation processes return records, calculates return statistics and uses AI-powered analysis to identify recurring return patterns and potential business issues.

## Available Workflow Exports

| Workflow JSON | Purpose |
|---|---|
| Return Pattern Analyzer.json | Returns pattern analysis workflow |
| Return Pattern_Supabase.json | Supabase-integrated returns workflow |
| Returns_2.11.26.json | Additional returns workflow export |

## Workflow Resources

- [View Returns Management Use Case Documentation](../../04-Use-Cases/Returns-Management/README.md)
- [View Returns Management Screenshots](../../07-Screenshots-and-Testing/)

## Import and Configuration

1. Import the required JSON file into n8n.
2. Configure Supabase and AI model credentials.
3. Verify the return records table and output tables.
4. Review the AI analysis and statistics processing nodes.
5. Test using sample return records before activation.

**Note:** Configure the required database tables and credentials before executing the workflow.
