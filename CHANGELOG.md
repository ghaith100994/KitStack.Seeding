# Changelog

## Unreleased

### Changed

- Multi-targets `net10.0` and `net11.0`. First-party Microsoft packages follow the target framework: 10.0.16 on
  `net10.0` and 11.0.1 on `net11.0`.
- The sample app now runs on `net11.0` only.
- Test dependencies updated (`Microsoft.NET.Test.Sdk` 18.13.0, `xunit.runner.visualstudio` 4.0.2, `coverlet.collector` 10.1.1).

## 0.1.0

First release.

### Added

- `KitStack.Seeding.Abstractions`: `ISeeder<TContext>`, `ISeederRunner<TContext>`, `ISeedFileSource` /
  `ISeedFileSource<TContext>`, `ISeedActivatable`, `SeedFailurePolicy`, `SeedingResult`, `SeedingException`,
  `SeedFileNotFoundException`.
- `KitStack.Seeding`: `SeederRunner<TContext>` (ordered by `Order` then `Name`, failure policies, disabled seeders),
  `ContentFolderSeedFileSource`, `EmbeddedResourceSeedFileSource`, `InMemorySeedFileSource`,
  `CompositeSeedFileSource`, `SeedJson`, `SeedDates`, `AddSeeding<TContext>()` with `AddSeeder`,
  `AddSeedersFromAssembly` and `RunSeedersAsync<TContext>()`.
- `KitStack.Seeding.EntityFrameworkCore`: `SeederBase`, `JsonSeeder` (insert while empty), `LookupSeeder`
  (additive by natural key, soft-delete aware, `ConflictsWith`, `OnRow`, `OnInsertedAsync`, `ISeedActivatable`),
  `ResolvingSeeder` (references by natural key, `IsReadyAsync`, cached `FindAsync`), `DatabaseInitializer`,
  `InitializeDatabaseAsync<TContext>()` and `UseKitStackSeeding<TContext>()`.
