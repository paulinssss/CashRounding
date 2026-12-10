# CashRounding — SyrveFront POS Plugin (API V8)

Plugin for **SyrveFront POS (API V8 / .NET Framework 4.7.2)** that rounds the order total **down in favor of the customer** to the nearest **0.05** multiple (eliminating 1-cent and 2-cent coins) using a **flexible-sum discount** configured in Syrve BackOffice.

Supported languages: **English** and **Italian** (automatically synchronized with SyrveFront's active culture).

---

## Rounding Examples
- `0.17` → discount `0.02` → final total `0.15`
- `0.24` → discount `0.04` → final total `0.20`
- `1.01` → discount `0.01` → final total `1.00`
- `1.05` → discount `0.00` → final total `1.05`

---

## Technical Requirements
- Target Framework: `.NET Framework 4.7.2` (`net472`)
- SyrveFront API: `Resto.Front.Api.V8` (`8.7.6032`)
- `System.Reactive`: `4.2.0`
- `LicenseModuleId`: `21150218`

---

## BackOffice Setup
1. In **Syrve Office**, go to **Discounts and Surcharges**.
2. Create an active discount (e.g., `Rounding` / `Arrotondamento`).
3. Enable **Flexible sum** (`DiscountByFlexibleSum = true`) and manual application.
4. Save and wait for synchronization with SyrveFront.

---

## POS Workflow
1. **Dedicated Payment Screen Button** (`AddButtonToPaymentScreen`):
   - Dynamically displays the applicable rounding discount (e.g., `Round (-0.02)`).
   - With **1 tap**, applies or removes the flexible-sum discount on the order before entering the cash payment (checked state: `Rounded (-0.02)`).
   - If the order already has a printed bill (`OrderStatus.Bill`), prompts for confirmation before cancelling the bill and applying rounding.
   - If the operator had already entered one or more unprocessed payments before tapping the rounding button, those payments are **automatically cleared** so that the operator can re-enter the payment for the new rounded total.
   - If the total is already a `0.05` multiple, the button displays `Already rounded` (disabled).
2. **Optional Auto-Apply on Entering Payment Screen** (`AutoApplyOnEnterPaymentScreen`):
   - Default is `false` (card payments remain untouched; for cash payments, use the dedicated button).
   - When set to `true` (also toggleable from the POS Plugins menu), automatically applies rounding on `NavigatingToPaymentScreen`, while keeping the payment screen button available to remove it with 1 tap if paying by card.

---

## Build & Installation
1. Build in Release mode:
   ```powershell
   dotnet build CashRounding.csproj -c Release
   ```
2. Copy `bin\Release\Resto.Front.Api.CashRounding.V8\` into SyrveFront's `Plugins` directory.
3. Start SyrveFront and open **Plugins** → **Cash Rounding** → **Select rounding discount**.
   - The list shows **only** active discounts with **Flexible sum** (`DiscountByFlexibleSum == true`) enabled.
   - The selection is saved automatically to `CashRounding.dll.config` without restarting the POS.

---

## Configuration (`CashRounding.dll.config`)
- `Enabled`: `true` / `false` (enables or disables the plugin).
- `AutoApplyOnEnterPaymentScreen`: `false` / `true` (when `true`, automatically applies rounding on `NavigatingToPaymentScreen`).
- `DiscountTypeId`: GUID of the flexible-sum discount (automatically set from the Plugins menu; takes priority over name).
- `DiscountTypeName`: name of the flexible-sum discount in Syrve BackOffice (fallback when `DiscountTypeId` is empty).
- `RoundingStep`: rounding step (default `0.05`).
- `ShowNotification`: `true` / `false` (displays a non-blocking toast notification when rounding is applied or removed).
