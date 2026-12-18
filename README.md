# SAMS — Student & Academic Management System

SAMS is a mobile application developed as a university group project using Flutter and Firebase. It brings student attendance, subject registration, student fees and co-curriculum management into one application.

## App screenshots

<table>
  <tr>
    <th>Login</th>
    <th>Student Dashboard</th>
    <th>Pusat ADAB Dashboard</th>
  </tr>
  <tr>
    <td><img src="screenshots/login.webp" alt="SAMS login screen" width="220"></td>
    <td><img src="screenshots/student-dashboard.webp" alt="Student dashboard with the co-curriculum menu" width="220"></td>
    <td><img src="screenshots/adab-dashboard.webp" alt="Pusat ADAB dashboard with Verify Claims and Add Module" width="220"></td>
  </tr>
</table>

These screens show the shared app and the entry points to my co-curriculum module.

## My contribution — Manage Co-curriculum

I was responsible for the Manage Co-curriculum module, which allows students to register for co-curriculum activities, track their completed modules and submit a credit claim for Pusat ADAB to verify.

**Student features**
- Register for available co-curriculum modules and track completion.
- Check eligibility after completing at least four modules.
- Submit a claim, with validation to prevent another claim if one is pending or approved.
- View claim status and awarded credits.

**Pusat ADAB features**
- Add new co-curriculum modules.
- Review claim details and the student's completed module records.
- Approve or reject claims and record rejection reasons.
- Award two co-curriculum credits when a claim is approved.

The claim starts as **Pending Verification** and changes to **Approved** or **Rejected** after review.

## Tech stack

- Flutter and Dart
- Firebase Authentication
- Cloud Firestore
- Provider

## Module files

- [Models](lib/domain/co_curriculum)
- [Controller](lib/provider/co_curriculum)
- [Screens](lib/view/co_curriculum)

## Run locally

The project requires Flutter, an Android emulator or a device, and access to a configured Firebase project.

```bash
flutter pub get
flutter run
```

This is a group project. The contribution described above is specific to my assigned module.
