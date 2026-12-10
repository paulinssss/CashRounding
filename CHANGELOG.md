# Changelog

## [1.2.0] - 2026-11-27
### Added
- Automatic reset of any unprocessed payment items (`PaymentStatus.New`, excluding prepayments and externally processed/fiscalized payments) when applying or removing rounding via the payment screen button, preventing overpaid amounts and prompting the operator to re-enter the payment on the new total.
- Dedicated localized notifications (EN/IT) when entered payments are cleared.

## [1.1.0] - 2026-11-27
### Added
- Dedicated toggle button on the payment screen (`AddButtonToPaymentScreen`) with dynamic state (`Round (-0.02)` / `Rounded (-0.02)` / `Already rounded`) to apply or remove rounding with 1 tap before entering payment.
- `AutoApplyOnEnterPaymentScreen` setting (default `false`, also toggleable from the Plugins menu) to automatically apply rounding on `NavigatingToPaymentScreen`.
- Explicit handling of orders with a printed bill (`OrderStatus.Bill`) with operator confirmation to cancel the bill if needed.

### Fixed
- Resolved `ConstraintViolationException` on `OrderStatus.Bill` by moving order modification out of `BeforeDoCheque` (where Syrve has already transitioned the order to `Bill`) into `AddButtonToPaymentScreen` and `NavigatingToPaymentScreen`.

## [1.0.1] - 2026-11-27
### Fixed
- Resolved `EntityAlreadyInUseException` when applying the discount on the payment screen.

### Added
- Explicit assembly versioning in `.csproj` and startup version logging.

## [1.0.0] - 2026-11-27
### Added
- Initial release of the `CashRounding` plugin (API V8 / `.NET Framework 4.7.2`) for downward rounding to `0.05` multiples.
- Touchscreen Plugins menu button to select exclusively active discounts with `DiscountByFlexibleSum == true`.
- Bilingual English / Italian support with dynamic updates on `CurrentCultureChanged`.
