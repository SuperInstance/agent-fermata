# Changelog

## 0.2.0

- `OnInput`, `WhenConditionMet` and `OnDependencyReady` now hold until reported with the new `Fermata::signal`; before, they ended after the minimum hold.
- A `max_hold` shorter than `min_hold` now ends the pause.
- `performance_score` stays within 0.0 to 2.0.
- Licence is MIT.
