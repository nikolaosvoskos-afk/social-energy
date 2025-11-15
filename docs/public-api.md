# Public API, Function, and Component Reference

This document captures every public entry point exposed by the Cyprus Electricity Cost application: HTTP APIs, web controllers, console commands, domain services, Eloquent models, Blade components, and Filament admin resources. Each section lists the callable surface area, expected inputs, outputs, and includes usage examples you can copy-paste or adapt.

---

## 1. HTTP & Web Endpoints

| Endpoint | Method(s) | Controller / Handler | Middleware | Purpose |
| --- | --- | --- | --- | --- |
| `/api/getCurrentRate` | GET | `App\Http\Controllers\GetCurrentRate@index` | `api` | Returns current electricity cost per kWh for supported tariffs as JSON. |
| `/api/user` | GET | Closure in `routes/api.php` | `auth:sanctum` | Returns the authenticated API user (Sanctum token required). |
| `/{lang?}` | GET | `CalculatorController@index` | `web` | Renders the interactive calculator (defaults to locale inferred from `{lang}`). |
| `/{lang?}` | POST | `CalculatorController@calculate` | `web` + CSRF | Calculates a bill breakdown for the submitted tariff and usage period. |
| `/api` | GET | Static file response | `web` | Serves the bundled API playground (`public/api/index.html`). |
| `/profile` | GET / PATCH / DELETE | `ProfileController` | `auth` | Manage the currently logged-in user profile. |
| `/login`, `/logout`, `/forgot-password`, `/reset-password`, `/verify-email`, `/confirm-password`, `/password` | GET/POST/PUT | Controllers under `App\Http\Controllers\Auth\*` | `guest` or `auth` | First-party authentication flow (see §1.3). |

### 1.1 `GET /api/getCurrentRate`

- **Query parameters**
  - `tariffCode` (`01` \| `02` \| `08`, default `01`): selects the tariff matrix.
  - `creditUnits` (`true`/`false`, default `false`): whether net-metering credit applies.
  - `unitsConsumed` (number, optional): currently accepted but ignored; 1 kWh is used internally so output is €/kWh.
- **Success response**: HTTP 200, JSON body with `measurement`, `total` (6-decimal precision), and `breakdown` map.
- **Failure response**: HTTP 400 with `{ "error": "<validation message>" }`.

Example request:

```bash
curl "https://electricity-calculator.cy/api/getCurrentRate?tariffCode=02&creditUnits=false"
```

Example response (abridged):

```json
{
  "measurement": "€/kWh",
  "total": 0.333658,
  "breakdown": {
    "electricityGeneration": 0.1035,
    "networkUsage": 0.0302,
    "ancillaryServices": 0.0065,
    "fuelAdjustment": 0.137878,
    "publicServiceObligation": 0.00058,
    "resEsFund": 0.005,
    "vat": 0.052945
  }
}
```

### 1.2 Calculator endpoints (`/{lang?}`)

- `GET /` or `GET /el`: renders `resources/views/calculator/page.blade.php` with tariff periods sourced from `EACTrait::getValidPeriods()`.
- `POST /{lang?}` expects form data:

| Field | Description |
| --- | --- |
| `tariff` (required) | `01`, `02`, or `08`. |
| `consumption` | Total kWh (tariff `01` & `08`). |
| `consumption-standard` / `consumption-economy` | Day / night kWh inputs for tariff `02`. |
| `credit-amount` | Net meter credit in kWh (tariffs `01`, `08`). |
| `period` (required) | Billing period in `YYYY-MM`. Must exist in the synchronized data window. |
| `include-fixed` | Checkbox (boolean) to include meter/supply fixed charges. |

Successful posts re-render the calculator with:

- `cost`: formatted items from `EACTrait::formatCostsCalculator()`.
- `sources`: superscripted bibliography derived from `EacCosts::getSourceList()`.
- `vat_rate`: localized VAT percentage string.
- `periods`: drop-down options to re-run the calculator.

You can simulate a request with:

```bash
curl -X POST \
  -F "tariff=01" \
  -F "consumption=850" \
  -F "credit-amount=120" \
  -F "period=2024-11" \
  -F "include-fixed=1" \
  https://electricity-calculator.cy/
```

### 1.3 Authentication & profile routes

All auth URLs are defined in `routes/auth.php` and mirror Laravel Breeze defaults. Highlights:

| Path | Method | Controller | Notes |
| --- | --- | --- | --- |
| `/login` | GET / POST | `AuthenticatedSessionController` | Presents login form; POST delegates to `LoginRequest::authenticate()`. |
| `/logout` | POST | `AuthenticatedSessionController@destroy` | Invalidates the session, CSRF protected. |
| `/forgot-password` | GET / POST | `PasswordResetLinkController` | Starts password reset email flow. |
| `/reset-password/{token}` | GET | `NewPasswordController@create` | Serves reset UI. |
| `/reset-password` | POST | `NewPasswordController@store` | Applies new password via token. |
| `/verify-email` | GET | `EmailVerificationPromptController` | Shows "check your email" panel. |
| `/verify-email/{id}/{hash}` | GET | `VerifyEmailController` | Confirms email with signed & throttled link. |
| `/email/verification-notification` | POST | `EmailVerificationNotificationController@store` | Resends verification email (throttled). |
| `/confirm-password` | GET / POST | `ConfirmablePasswordController` | Re-validates credentials for sensitive actions. |
| `/password` | PUT | `PasswordController@update` | Authenticated password change. |

### 1.4 Profile REST-style endpoints (`/profile`)

- `GET /profile`: renders the editable profile page.
- `PATCH /profile`: accepts `name` and `email` (validated by `ProfileUpdateRequest`) and resets `email_verified_at` if needed.
- `DELETE /profile`: requires `password` confirmation in a named error bag, logs the user out, deletes the account, and redirects home.

## 2. Controllers & Their Public Methods

| Controller | Key Actions | Notes |
| --- | --- | --- |
| `CalculatorController` | `index()`, `calculate(Request)` | Wraps the public calculator UI; delegates every calculation to `EACTrait`. |
| `GetCurrentRate` | `index(Request)` | Validates API query params, ensures the latest valid data window, and returns JSON. |
| `AdjustmentController`, `CostController`, `TariffController` | CRUD actions (`index`, `create`, `store`, `edit`, `update`, `destroy`) | Provide classic resource management pages; authorization enforced via policies. |
| `ProfileController` | `edit`, `update`, `destroy` | Already covered in §1.4. |
| `App\Http\Controllers\Auth\*` | Each handles a single auth concern | The Breeze defaults remain intact for consistency. |

Refer to `CalculatorController::calculate()` for how incoming form fields are validated, normalized, and passed into the trait:

```28:121:app/Http/Controllers/CalculatorController.php
public function calculate(Request $request): View
{
    $validated = $request->validate([
        'tariff' => 'required|in:01,02,08',
        'consumption' => 'nullable|numeric|gte:0',
        'credit-amount' => 'nullable|numeric|gte:0',
        'consumption-standard' => 'nullable|numeric|gte:0',
        'consumption-economy' => 'nullable|numeric|gte:0',
        'period' => 'required|date_format:Y-m',
        'include-fixed' => 'nullable|boolean',
    ]);
    // ...
    return view('calculator.page', [...]);
}
```

`GetCurrentRate@index` shows the minimal JSON-facing surface area, which you can reuse if you need to expose additional API versions:

```22:109:app/Http/Controllers/GetCurrentRate.php
public function index(Request $request)
{
    $request->validate([
        'tariffCode' => [Rule::in(['01', '02', '08'])],
        'unitsConsumed' => 'numeric|gte:0',
        'creditUnits' => 'boolean',
    ]);
    $latestDataDate = $this->getCurrentValidPeriod();
    // ...
    return response()->json($json, 200);
}
```

## 3. Domain Services & Helper Functions

### 3.1 `App\Traits\EACTrait`

This trait centralizes every tariff calculation and is mixed into controllers (and can be reused elsewhere). Public methods:

| Method | Returns | Description / Notes |
| --- | --- | --- |
| `calculateEACCost01(float $consumption, float $creditUnits, bool $includeFixed, DateTime $periodStart, DateTime $periodEnd)` | `EacCosts` | Handles tariff 01 logic (net metering, optional fixed fees, RES/ES contributions). Adds source metadata for each component. |
| `calculateEACCost02(float $consumptionNormal, float $consumptionReduced, bool $includeFixed, DateTime $periodStart, DateTime $periodEnd)` | `EacCosts` | Handles day/night split. |
| `calculateEACCost08(float $consumption, float $creditUnits, bool $includeFixed, DateTime $periodStart, DateTime $periodEnd)` | `EacCosts` | Implements subsidy tiers for vulnerable customers (tiered per 1,000 kWh). |
| `getTariff(string $code, DateTime $start, DateTime $end)` | `Tariff` | Finds the tariff row active for the given period (end-date aware). |
| `getAdjustment(DateTime $start, DateTime $end)` | `Adjustment` | Fetches the fuel adjustment entry covering the period. |
| `getVatRate(DateTime $start, DateTime $end, ?string $tariffCode)` | `Cost` | Retrieves the VAT rate row; can fall back to code-agnostic entries. |
| `getPublicServiceObligation(DateTime $start, DateTime $end)` | `Cost` | Returns PSO cost. |
| `getResEsFund(DateTime $start, DateTime $end)` | `Cost` | Returns RES & ES levy. |
| `formatCostsCalculator(EacCosts $costs)` | `array<object>` | Shapes data for Blade, with localized labels, colors, and source footnotes. |
| `formatCostsAPI(EacCosts $costs)` | `array<float>` | Produces API-friendly numeric breakdown with VAT and totals rounded to 6 decimals. |
| `getValidPeriods()` | `array<string,string>` | Intersects tariff, adjustment, and cost periods, localizes labels (supports Greek custom month names). |
| `getCurrentValidPeriod()` | `string` | Returns the most recent `YYYY-MM` key from `getValidPeriods()`. |
| `getMonthsBetweenDates(string $start, ?string $end)` | `string[]` | Utility to expand DB ranges into discrete months. |
| `localizeDates(array $dates)` | `array<string,string>` | Applies locale-specific formatting or custom Greek month names. |

Example: running a tariff `02` projection from a job or tinker session:

```php
use App\Traits\EACTrait;
use Illuminate\Support\Carbon;

class ExampleService {
    use EACTrait;

    public function project(): array {
        $periodStart = Carbon::createFromFormat('Y-m', '2024-09');
        $costs = $this->calculateEACCost02(450, 220, true, $periodStart, $periodStart);
        return $this->formatCostsAPI($costs);
    }
}
```

### 3.2 `App\Classes\EacCosts`

Structure backing every calculation:

- **Properties**: `electricityGeneration`, `networkUsage`, `ancillaryServices`, `meterReading`, `electricitySupply`, `fuelAdjustment`, `publicServiceObligation`, `resEsFund`, and `vatRate`. All floats default to `0.0`.
- **Methods**:
  - `calculateVat(int $decimals = 2)`: multiplies VAT rate by all taxable components.
  - `calculateTotal(int $decimals = 2)`: sums every component plus VAT (rounded).
  - `addSource(string $cost, string $description, string $link, string $superscript)`: attaches traceable provenance to each cost line.
  - `getSource(string $cost)` / `getSourceList()`: retrieve per-line or aggregated source metadata for UI footnotes.

Usage reminder: call `addSource()` immediately after you know a datapoint’s origin so the calculator UI can display clickable references.

### 3.3 `App\Classes\EacImporter`

Provides HTML scraping and persistence of fresh adjustment data from the official EAC site (URL configured via `config/app.php`):

| Method | Returns | Description |
| --- | --- | --- |
| `importAdjustmentData(): array` | An array of associative arrays keyed by `date`, `consumer`, `voltage`, etc. | Downloads the EAC table, parses rows with `DOMDocument`, normalizes European decimal separators, and yields structured rows. |
| `saveAdjustmentData(array $adjustments): int` | Number of records created | Upserts adjustments by period and voltage, storing provenance and tracking how many new rows were inserted. |

Both methods are orchestrated by the `app:import-eac-data` console command (§5).

## 4. Data Models & Policies

| Model | Fillable Attributes | Relationships |
| --- | --- | --- |
| `Adjustment` | `start_date`, `end_date`, `consumer_type`, `weighted_average_fuel_price`, `fuel_adjustment_coefficient`, `voltage_type`, `total`, `fuel`, `co2_emissions`, `cosmos`, `revised_fuel_adjustment_price`, `source`, `source_name`, `user_id` | `belongsTo(User)` |
| `Cost` | `start_date`, `end_date`, `name`, `code`, `prefix`, `suffix`, `value`, `source`, `source_name`, `user_id` | `belongsTo(User)` |
| `Tariff` | `start_date`, `end_date`, `code`, `recurring_supply_charge`, `recurring_meter_reading`, `energy_charge_*`, `network_charge_*`, `ancillary_services_*`, `energy_charge_subsidy_*`, `supply_subsidy_*`, `source`, `source_name`, `user_id` | `belongsTo(User)` |
| `Parserlog` | `type`, `status`, `message` | Standalone (system logs). |
| `User` | `name`, `email`, `password` | `hasMany` `Adjustment`, `Tariff`, `Cost`; implements `FilamentUser`. |

Policies (`AdjustmentPolicy`, `CostPolicy`, `TariffPolicy`) gate CRUD so only authenticated users can mutate pricing data. Extend these policies if you need fine-grained roles.

## 5. Console Command

`php artisan app:import-eac-data`

- **Imports**: pulls HTML via `EacImporter::importAdjustmentData()`.
- **Persists**: upserts rows with `saveAdjustmentData()` and reports how many were new.
- **Logging**: creates `Parserlog` entries for parse and import phases, including errors.
- **Usage**:

```bash
php artisan app:import-eac-data
```

Schedule this command (e.g., hourly) after setting `APP_EAC_ADJUSTMENT_URL` so your calculator always references the latest official data.

## 6. Filament Admin Resources

| Resource | Navigation | Form Highlights | Table Highlights |
| --- | --- | --- | --- |
| `Tariffs\TariffResource` | Icon `document-text`, nav sort 1 | Date pickers for start/end, tariff code select, grouped sections for recurring, normal, reduced, and subsidized charges, source fields, user selector. | Columns for period, code, source name; bulk delete; default sort `start_date DESC`. |
| `Adjustments\AdjustmentResource` | Similar layout | Inputs for every fuel adjustment dimension plus provenance. | Paginated list with voltage/period context. |
| `Costs\CostResource` | Admins PSO/VAT items | Date range, name/code, value, source metadata. | Searchable by name and code. |
| `Parserlogs\ParserlogResource` | Read-only log view | (Creation via UI optional) | Displays system ingestion history. |

Each resource registers list/create/edit Filament pages (see `app/Filament/Resources/*/Pages`). Users must be authenticated and authorized to access the panel. Because `User::canAccessPanel()` returns `true`, any valid login gains admin UI access—tighten this if needed.

## 7. Blade Layout Components

Two reusable layout wrappers live in `app/View/Components`:

| Component | Wraps | Usage |
| --- | --- | --- |
| `<x-app-layout>` | `resources/views/layouts/app.blade.php` | Wraps authenticated pages (profile, calculator when using Jetstream scaffolding). |
| `<x-guest-layout>` | `resources/views/layouts/guest.blade.php` | Wraps guest-accessible auth pages. |

Use them in Blade views:

```blade
<x-app-layout>
    <x-slot name="header">
        <h2>{{ __('Dashboard') }}</h2>
    </x-slot>
    <livewire:calculator />
</x-app-layout>
```

## 8. Putting It Together – Common Flows

1. **Expose the public JSON API**: Deploy the app with `APP_URL` set. Consumers hit `GET /api/getCurrentRate` with their tariff and `creditUnits` flag to receive €/kWh pricing.
2. **Embed the calculator**: Link users to `/` or `/el` (Greek) and POST form data (see §1.2) to compute bespoke invoices. Use the returned source footnotes to keep calculations transparent.
3. **Refresh pricing inputs**:
   - Run `php artisan app:import-eac-data`.
   - Review new adjustments via Filament (`/admin/adjustments` if you registered the panel route).
   - Update tariffs or auxiliary costs through Filament forms or via the respective controllers.
4. **Consume calculations programmatically**: Import `EACTrait` in any service, feed it consumption data, and reuse `formatCostsAPI()` to build custom exports or dashboards.

---

Need more details? Each section above references the exact PHP layer responsible for that part of the system, so you can deep-dive by following the file paths noted in the tables. Feel free to extend this document as new endpoints, services, or UI components become public.
