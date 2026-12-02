# Telemedicine backend architecture review

# Review outcome

The scope is suitable for a modular NestJS monolith backed by PostgreSQL. That is a better MVP starting point than microservices: consultations, patient records, subscriptions and payments need consistent ownership and transactional updates, while one deployable service is easier to operate and hand over.


# MVP implementation sequence

1. Confirm patient/clinician workflows, patient-visible records, consent, retention, consultation price, plan benefits and billing rules.
2. Build authentication, access control, patient profiles and consultation requests.
3. Add clinicianowned notes, diagnoses, investigations, treatment plans and followup with access auditing.
4. Add onetime payments and subscription activation using signed, idempotent provider webhooks.
5. Add bilingual content publishing and a lightweight product/request catalogue.
6. Add automated tests, migrations, deployment pipeline, backups and operational runbooks.

# Decisions needed before production

- Which payment provider account is approved, and what are the actual consultation and plan prices?
- Who may act as clinician or administrator, and how will staff access be approved and revoked?
- What may a patient see in their timeline, and what is the retention/deletion policy?
- Which recurring-payment methods and failure, cancellation, refund and expiry rules are in scope?
- What is the approved data-storage region, backup policy and document/file-storage approach?

## Repository pipeline status

GitHub Actions CI installs dependencies and runs Prisma validation, build and tests once the backend source is restored. Until then, it reports that source verification is deferred. CD is intentionally deferred until a hosting provider is selected.


