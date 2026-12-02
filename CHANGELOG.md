# Osysharp.S3 — changes

## 2.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `SigV4Authorization(…)` → `S3Store.SigV4Authorization(…)`
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.S3@2;`, then the calls above.
