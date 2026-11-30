---
icon: lucide/user-round
---

# Doctors

Register the doctor once, then link [sessions](embedded-page.md) and [visits](visit.md) to them. Linking encounters to a doctor lets you track usage per clinician and view per-doctor analytics in the admin panel.

A doctor is referenced by `id`, passed as `doctor_id`. You can choose the `id` yourself, e.g. the doctor's identifier in your MIS, so you don't need to store ours. If you don't, we generate one.

## Create a doctor

```
POST /doctors
Authorization: <api_key>
```

```json
{
  "id":         "mis-doctor-1042",
  "last_name":  "Smith",
  "first_name": "Jane",
  "patronymic": null
}
```

**201 Created**

```json
{
  "id":         "mis-doctor-1042",
  "last_name":  "Smith",
  "first_name": "Jane",
  "patronymic": null
}
```

| Field | Requirement |
|---|---|
| `id` | Optional. Your identifier for the doctor, e.g. from your MIS, 1–255 characters, unique within the clinic. Without it we generate one (a UUID) and return it in the response. |
| `last_name` | **Required.** |
| `first_name` | **Required.** |
| `patronymic` | Optional. |

Without `id`, every call creates a new doctor.

| Status | When |
|---|---|
| `409` | The clinic already has a doctor with this `id`. To change that doctor, use [Update a doctor](#update-a-doctor). |

## Update a doctor

```
PATCH /doctors/{id}
Authorization: <api_key>
```

```json
{
  "id": "mis-doctor-1042"
}
```

**200 OK** — the updated doctor, in the same format as on creation.

Only the fields you send are changed. Use it to correct a name or to change the doctor's `id`, e.g. to replace a generated one with your MIS identifier. After that, use the new `id` everywhere. URL-encode an `id` with special characters in the path.

| Field | Requirement |
|---|---|
| `id` | Optional. 1–255 characters. Cannot be `null`. |
| `last_name` | Optional. Cannot be `null`. |
| `first_name` | Optional. Cannot be `null`. |
| `patronymic` | Optional. |

| Status | When |
|---|---|
| `404` | The doctor does not exist in your clinic. |
| `409` | Another doctor of the clinic already has this `id`. |
| `422` | A field that cannot be `null` was sent as `null`. |

## Link a session or visit to a doctor

`POST /sessions`, `POST /visits` and `POST /visits/custom` accept the doctor's `id`:

```json
{ "doctor_id": "mis-doctor-1042" }
```

| Case | Result |
|---|---|
| `doctor_id` | The encounter is linked to that doctor. |
| Unknown doctor | `404` |
| No `doctor_id` | The encounter is not linked to a specific doctor and is not included in per-doctor analytics. |
