# Security Specification – Quản lý Thủ Kho ARTEX Đồng Tháp (ADT)

## 1. Authentication & Authorization Model
- Users sign in with verified Google accounts via Firebase Authentication (`request.auth.token.email_verified == true`).
- Bootstrap Admin (`kehoach2@artexdongthap.vn`) is auto-registered in `/admins/{uid}` and `/users/{uid}` (`role: 'admin'`).
- Admins (`role: 'admin'`) and Delegates (`role: 'delegate'`) form the Boss tier (`isBoss()`), with full operational privileges across modules, release/unrelease, user permissions, and monthly unlocks.
- Clerks (`role: 'clerk'`) receive granular permissions via the `features` map (`receipt`, `qc`, `frame`, `npl`, `temp`, `fix`, `fixPrice`, `supply`, `release`, `catalog`, `history`, `viewDeleted`, `backup`).

## 2. Collection Access Controls
- **`/users/{userId}`**: Contains PII (`email`). `get` allowed for owner or boss; `list` allowed strictly for bosses (`isBoss()`); `update` restricted so clerks cannot self-escalate `role`, `features`, or `active`.
- **`/admins/{userId}`**: Admin privilege markers; writable only by existing admins or bootstrap admin.
- **`/catalogs/{catId}`**: Readable by active staff with orgId `'adt'` (client hides unit prices unless `fixPrice` is enabled); writable only with `catalog` permission (`fixPrice` required for `fixers`/`fixPrices`).
- **`/artexDocs/{docId}`**:
  - `get`/`list`: Active staff scoped to `orgId == 'adt'` with permission for `doc.type` (or warehouse clerks reading `supply` schedules for the dispatch queue; QC staff reading `receipt`/`frame` sources).
  - `create`: Requires `hasFeature(incoming().type)`.
  - `update`: Enforces `hasFeature(existing().type)` (with narrow exception for warehouse clerks updating `claims` on `supply`), locks edits once `released != null` (allowing only `prints`, boss unrelease, or post-release `frame` scale/time additions), and requires `release` to release, `isBoss()` to unrelease, and `viewDeleted` to restore.
  - `delete`: Restricted strictly to `isBoss()`.
- **`/fixJobs/{jobId}`**: Requires `fix` feature; setting/updating `price` requires `fixPrice`; reopening a `'sent'` job back to `'draft'` requires `isBoss()`.
- **`/media/{mediaId}`**: Compressed scale photos and digital signatures (<= 265,000 chars); readable/creatable by active staff (`orgId == 'adt'`).
- **`/settledMonths/{monthId}`**: Readable with `fix`; writable with `fixPrice`; deletable only by `isBoss()`.
- **`/counters/{counterId}`**: Atomic continuous numbering counters (`BKN`, `BKX`, `QC`, `KSN`, `KSX`, `NPN`, `NPX`, `XTA`, `XTC`, `LX`, `SK`) for verified active staff (`orgId == 'adt'`).
- **`/auditLogs/{logId}`**: Immutable (`update, delete: if false`); creatable by active staff; readable by `history` or `isBoss()`.
