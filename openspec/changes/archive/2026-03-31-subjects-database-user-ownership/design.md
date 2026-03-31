## Context

The system already has user authentication and account management. We need to extend it with academic subject management where each user can create and manage their own subjects within their account. This builds on the existing user (749189) and account (749190) tables.

## Goals / Non-Goals

**Goals:**
- Create subjects table with proper user ownership and account scoping
- Implement secure CRUD APIs for subject management
- Enable future automations by establishing data foundation

**Non-Goals:**
- Frontend UI implementation
- Advanced features like subject categories or hierarchies
- Integration with external educational systems

## Decisions

- **Database Schema**: Use XanoScript table with foreign keys to existing user and account tables for ownership validation
- **API Design**: RESTful CRUD endpoints under `/subjects` group with authentication required
- **Security Model**: All operations validate both user_id and account_id ownership
- **Indexing**: Primary key on id, btree indexes on created_at and user_id for performance

## Risks / Trade-offs

- **Data Integrity**: Foreign key constraints ensure referential integrity but require careful migration
- **Performance**: User-scoped queries may need optimization for large datasets
- **Security**: Account-level scoping prevents data leakage between accounts</content>
<parameter name="filePath">c:\Users\heloi\edutrack-ai-heloisa\openspec\changes\subjects-database-user-ownership\design.md