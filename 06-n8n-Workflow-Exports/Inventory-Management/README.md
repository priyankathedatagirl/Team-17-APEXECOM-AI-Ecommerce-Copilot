# Inventory Management – n8n Workflow Exports

This folder contains the n8n workflow exports developed for the Inventory Intelligence and Replenishment Automation module.

The module includes workflows for stock monitoring, inventory intelligence, stockout risk detection and procurement approval.

## Available Workflow Exports

| Workflow JSON | Purpose |
|---|---|
| Inventory – LowStock_SB.json | Low-stock monitoring and alert automation |
| Inventory Intelligence_Anjana.json | Inventory intelligence and analysis |
| Procurement Approval.json | Human-controlled procurement approval workflow |
| Stockout Risk_SB.json | Stockout risk detection and reporting |

## Workflow Resources

- [View Inventory Management Use Case Documentation](../../04-Use-Cases/Inventory-Management/README.md)
- [View Inventory Screenshots](../../07-Screenshots-and-Testing/)

## Import and Configuration

1. Import the required JSON file into n8n.
2. Configure Supabase, Gmail and other required credentials.
3. Verify inventory and sales data connections.
4. Check webhook URLs and approval integration settings.
5. Test with sample inventory records before activation.

**Note:** Procurement approval is designed to retain a human decision point. Review and approve replenishment actions before proceeding with procurement activities.
