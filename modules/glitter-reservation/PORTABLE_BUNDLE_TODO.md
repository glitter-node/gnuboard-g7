# Portable Bundle Todo

## Completed

- excluded dangerous migrations from the portable migration set
- excluded the academy-specific migration from the portable migration set
- decoupled route exposure from hardcoded public and admin page paths
- prepared `src/lang/*` translation structure
- added `package.json`
- added `vitest.config.ts`
- removed dead listener, dead request, and dead enum files
- removed `student_grade` from the portable bundle target
- completed the portable install and host integration contract

## Remaining Host-Side Work

- map default bundle layouts into host template `routes.json`
- provide initial reservation services and schedules
- bind an optional notification dispatcher when delivery behavior is required
- validate the chosen public and admin page paths in the host project
- add module-local layout rendering tests when the host test path is available

## Validation Checklist

- verify public booking flow still works in the host project
- verify admin booking flow still works in the host project
- verify email verification flow still works in the host project
- verify notification fallback still works without a dispatcher binding
- verify host layout exposure works through template routing
- verify excluded migrations are not required by the portable runtime

## Portable Bundle Exit Result

- route exposure is host-owned
- admin exposure is host-owned
- `student_grade` is removed from the portable target
- dead code cleanup is completed
- translation scaffold is prepared
- build-readiness scaffold is prepared
- portable install contract is completed
