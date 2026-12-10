# Database schema
Run `setupDatabase()` once. It creates/checks 19 worksheets: Settings, Users, Students, Companies, Supervisors, Faculty, StudentAdvisers, PreOJTQuestionnaire, ICTSkillsAssessment, WorkReadiness, PrivacyConsent, StudentDocuments, DocumentVerification, Attendance, WeeklyReports, MonitoringVisits, Evaluations, AuditLogs.

Roles: SYSTEM_ADMIN, DEAN, BSIT_COORDINATOR, BSCS_COORDINATOR, FACULTY_ADVISER, STUDENT.

- Users is the authentication allowlist. Roles/status are always read server-side.
- Students holds one row per student. The email must match the student's Google account and Users email.
- Faculty advisers need both a Faculty record and an active Users row with FACULTY_ADVISER role.
- Coordinator program_id must match their role (BSIT or BSCS).
- StudentAdvisers records active adviser assignments.
- StudentDocuments stores private Drive file IDs and metadata, not public links.

See `Code.gs` DB object for exact column headers. Do not rename headers without a code migration.
