# Data model — detail

## Keys

- **Partition key `ownerId`** — the Cognito `sub` claim. Every read and write is scoped to
  one owner, so this keeps a technician's whole asset list in one partition and makes the
  most common query a single `Query` call.
- **Sort key `assetId`** — a UUID created by the create function. It gives each record a
  stable identity that is independent of any attribute the user can change, and it allows
  a direct `GetItem` without a scan.

## Why not a serial number as the key

Serial numbers are unique in theory but are re-typed by hand, sometimes duplicated across
vendors, and occasionally unknown for accessories. Using one as a key would make a typo
create a second record instead of an error. It is stored as a normal attribute and can be
searched through the index instead.

## Index

`status-index` — partition key `ownerId`, sort key `status`. It answers "show me everything
that is under repair" for the signed-in technician without scanning the table, and it
projects only the fields a list view needs (`name`, `type`, `serialNumber`, `assignedTo`),
which keeps the index small.

## Item size

An asset item is well under 1 KB, so one write consumes one write capacity unit and a
strongly consistent read of one item consumes one read capacity unit.
