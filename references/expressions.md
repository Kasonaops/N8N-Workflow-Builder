# Expressions

## Quick Reference

- **Webhook body (CRITICAL - data is under .body!)**: `{{ $json.body.fieldName }}`
- **Other node reference**: `{{ $('Node Name').item.json.field }}`
- **Default value**: `{{ $json.field ?? 'default' }}`
- **Safe access**: `{{ $json.obj?.nested?.field }}`
- **Current date**: `{{ $now.toFormat('yyyy-MM-dd') }}`

**NOTE:** In Code nodes, use plain JavaScript - NOT `{{ }}`.
