# Portable Bundle Plan

## Scope

`glitter-reservation` is finalized as a portable reusable Gnuboard 7 reservation bundle target.

The portable target keeps the reservation core and moves host-specific exposure, host-specific integrations, and historical project migrations outside the portable install contract.

## Final Portable Core

The portable bundle includes:

- `module.php`
- `module.json`
- `composer.json`
- `package.json`
- `vitest.config.ts`
- `config/reservation.php`
- `routes/admin.php`
- `routes/web.php`
- `src/Actions/*`
- `src/Contracts/*`
- `src/Data/*`
- `src/Enums/BookingStatus.php`
- `src/Enums/NotificationChannel.php`
- `src/Http/Controllers/*`
- `src/Http/Middleware/*`
- `src/Http/Requests/*`
- `src/Http/Resources/*`
- `src/Models/*`
- `src/Notifications/*`
- `src/Providers/ReservationServiceProvider.php`
- `src/Repositories/*`
- `src/Services/*`
- `src/lang/*`
- default layouts under `resources/layouts/*`
- portable migrations under `database/migrations/*`

## Host Integration Boundary

The host project owns:

- public page exposure paths
- admin page exposure paths
- template `routes.json` entries
- final layout exposure decisions
- initial reservation services and schedules
- optional notification bindings
- host cache regeneration flow

## Removed From Portable Target

The portable target no longer includes:

- academy-specific `student_grade` handling in core request validation, service payloads, API resource output, and default layouts
- dead listener and dead request or enum files
- excluded historical migrations from the portable migration set

## Excluded Migration Boundary

The portable bundle excludes these files from portable installs:

- `database/migrations_excluded/2026_04_06_000006_drop_legacy_reservations_table_if_exists.php`
- `database/migrations_excluded/2026_04_06_000009_add_student_grade_to_reservation_bookings_table.php`
- `database/migrations_excluded/2026_04_07_000012_backfill_weekday_reservation_schedules.php`

## Translation And Build Readiness

The module now includes:

- `src/lang/en/messages.php`
- `src/lang/en/validation.php`
- `src/lang/ko/messages.php`
- `src/lang/ko/validation.php`
- `package.json`
- `vitest.config.ts`

## Finalization Status

Completed:

- dangerous migration exclusion
- route exposure decoupling
- translation scaffold alignment
- build-readiness scaffold alignment
- dead code cleanup
- academy-specific portable target cleanup
- install contract documentation
