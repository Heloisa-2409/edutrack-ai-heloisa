## ADDED Requirements

### Requirement: Store subjects
The system SHALL store academic subjects with the following properties:
- id: unique identifier
- name: subject name (required)
- description: optional description
- user_id: reference to owning user
- account_id: reference to owning account
- created_at: timestamp

#### Scenario: Subject creation stores all required data
- **WHEN** a user creates a subject with name and description
- **THEN** the system stores the subject with all properties including automatic timestamps

### Requirement: Associate subjects with users
The system SHALL associate each subject with exactly one user and one account for ownership.

#### Scenario: Subject belongs to creating user
- **WHEN** user A creates a subject
- **THEN** the subject is associated with user A's id and account id

#### Scenario: Users can only access their own subjects
- **WHEN** user A attempts to access user B's subject
- **THEN** the system denies access with appropriate error

### Requirement: Create subject
The system SHALL allow authenticated users to create new subjects.

#### Scenario: Successful subject creation
- **WHEN** authenticated user sends POST /subjects with valid name
- **THEN** system creates subject associated with user and returns subject data

#### Scenario: Subject creation requires authentication
- **WHEN** unauthenticated user attempts to create subject
- **THEN** system returns authentication error

### Requirement: List subjects
The system SHALL allow users to list their subjects within their account.

#### Scenario: User sees only their subjects
- **WHEN** authenticated user requests GET /subjects
- **THEN** system returns only subjects owned by that user in their account

### Requirement: Read subject
The system SHALL allow users to read individual subjects they own.

#### Scenario: Owner can read subject
- **WHEN** subject owner requests GET /subjects/{id}
- **THEN** system returns the subject data

#### Scenario: Non-owner cannot read subject
- **WHEN** non-owner requests GET /subjects/{id}
- **THEN** system returns access denied error

### Requirement: Update subject
The system SHALL allow users to update subjects they own.

#### Scenario: Owner can update subject
- **WHEN** subject owner sends PATCH /subjects/{id} with valid data
- **THEN** system updates the subject and returns updated data

#### Scenario: Non-owner cannot update subject
- **WHEN** non-owner attempts to update subject
- **THEN** system returns access denied error

### Requirement: Delete subject
The system SHALL allow users to delete subjects they own.

#### Scenario: Owner can delete subject
- **WHEN** subject owner sends DELETE /subjects/{id}
- **THEN** system deletes the subject and returns success

#### Scenario: Non-owner cannot delete subject
- **WHEN** non-owner attempts to delete subject
- **THEN** system returns access denied error</content>
<parameter name="filePath">c:\Users\heloi\edutrack-ai-heloisa\openspec\changes\subjects-database-user-ownership\specs\subjects-management\spec.md