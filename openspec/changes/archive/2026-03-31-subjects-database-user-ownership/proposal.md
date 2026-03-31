## Why

The system needs to allow users to register and manage their academic disciplines (subjects) with proper ownership controls. This enables personalized academic tracking and sets up the foundation for future automations related to study planning, progress tracking, and educational analytics.

## What Changes

- Create a new `subjects` database table with user ownership and account-level access controls
- Implement full CRUD API endpoints for subject management
- Ensure all operations are scoped to authenticated users within their accounts

## Capabilities

### New Capabilities
- `subjects-management`: Allow users to create, read, update, and delete their academic subjects with proper ownership validation

### Modified Capabilities
<!-- No existing capabilities are being modified -->

## Impact

- Database: New `subjects` table with foreign keys to users and accounts
- APIs: New `/subjects` endpoint group with 5 CRUD operations
- Security: Authentication and ownership validation on all subject operations</content>
<parameter name="filePath">c:\Users\heloi\edutrack-ai-heloisa\openspec\changes\subjects-database-user-ownership\proposal.md