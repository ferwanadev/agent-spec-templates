# ARCHITECTURE: <Product Name>
> How the system is built. Stack, folders, data shape, and API list.
> Must match 3_SRS.md. If they disagree, fix one of them before coding.

## Stack
- Language + version: <...>
- Framework: <...>
- Database: <...>
- Auth: <...>
- Hosting: <...>

## Folders
<root>/
  <folder>/   <what lives here>

## Data Model
| Entity | Key fields | Relations |
|--------|------------|-----------|
| <User> | <id, email> | <has many Bookings> |

## API List
| Method | Path | Purpose | Auth |
|--------|------|---------|------|
| POST | <path> | <what it does> | <yes/no> |

## Decisions
- <decision>: <reason>
