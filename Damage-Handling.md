# Damage Handling

`HealthComponent` processes incoming damage, prioritizing armor reduction before reducing health.

## Applying Damage
- Use `Damage(float AfflictedDamage)` to apply damage.
- Health is reduced only after armor is depleted.

## Function Details
- `Damage(float AfflictedDamage)`: Reduces armor first, then health.
