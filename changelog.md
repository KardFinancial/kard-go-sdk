## v29.2.0 - 2026-12-28
### Added
* **`AttributionMediumPreLogin`** — new `AttributionMedium` constant (`"PRE_LOGIN"`) in the `issuers` package, recognized by `NewAttributionMediumFromString()`.
* **`OfferMediumPreLogin`** — new `OfferMedium` constant (`"PRE_LOGIN"`) in the `users` package, recognized by `NewOfferMediumFromString()`.
* **`AttributionState.Source` and `AttributionState.Channel`** — two new optional `*string` fields for free-text attribution context; `Source` names where the event came from (e.g. a specific email or pre-login page) and `Channel` names where it took place (e.g. website or mobile app).
* **`GetSource()`, `GetChannel()`, `SetSource()`, and `SetChannel()`** — new accessor and mutator methods on `AttributionState` for the new `Source` and `Channel` fields.

## v29.1.0 - 2026-12-17
### Added
* **`OfferAttribution.DeactivationDate`** — new optional `*time.Time` field indicating when the user's attribution on an offer expires (UTC); access via `GetDeactivationDate()` and set explicitly via `SetDeactivationDate()`.

## v29.0.0 - 2026-12-17
### Breaking Changes
* **`RelationshipData`, `RelationshipMultiple`, `MongoId`, `Links`, `CategoryOption`, `PurchaseChannel`, `CommissionType`, and `OfferComponents`** — moved from the root `kardgosdk` package to the new `common` package; update all import paths from `kardgosdk.<Type>` to `common.<Type>`.
* **`Amount` and `AmountType`** — removed from the `users` package and relocated to `common/users`; replace `users.Amount` / `users.AmountType` with `common/users.Amount` / `common/users.AmountType` and use `common/users.NewAmountTypeFromString()` accordingly.
* **`TransactionIncludedResourceVisitor`** — a new `VisitCategory(*TransactionCategoryResource) error` method has been added to the interface; all existing implementations must add this method to remain compilable.
* **UI and utility types** (`ButtonStyle`, `CtaAction`, `CtaComponent`, `LogoFlare*`, `ProgressBar*`, `Job`, `JobResponse`, `JobStatus`, `ResourceType`) — removed from the root package and relocated to `common`; update import paths accordingly.
* **Multiple response and request types** (`GetFilesMetadataResponse`, `ListAttributionsResponse`, `ContentStrategyAttributes`, `EarnedRewardNotificationAttributes`, `UserReward`, and others) — field and method parameter types updated to reference `common` and `common/users` packages; update all call sites and import statements.
### Added
* **`common` package** — new shared package providing foundational types for offer rendering, job tracking, pagination (`Links`, `RelationshipData`, `RelationshipMultiple`), and merchant categorization.
* **`TransactionCategoryAttributes` and `TransactionCategoryResource`** — new structs representing an offer's category resource, returned when `offer.category` is passed to the `include` parameter.
* **`TransactionOfferAttributes`** — ten new optional fields (`Name`, `Terms`, `MaxRedemptions`, `StartDate`, `ExpirationDate`, `IsTargeted`, `MinTransactionAmount`, `MaxTransactionAmount`, `MinRewardAmount`, `MaxRewardAmount`) now surface offer details directly on the transaction response.
* **`GetEarnedRewardsRequest.Include`** — now accepts `offer.category` as a supported include value, linking each offer's category under `relationships`.
* **UI and progress types in `common`** (`CtaAction`, `CtaComponent`, `OfferComponents`, `ProgressBar*`, `LogoFlare*`, `ButtonStyle`) — new structs and enums for modeling call-to-action buttons, logo flare display, and offer redemption progress tracking.

## v28.2.0 - 2026-12-17
### Added
* **`OfferAttribution`** — new struct describing how an offer uses attribution events, with fields `IsRequired`, `ActivationType`, and `InvalidationInterval`.
* **`OfferActivationType`** — new enum (`ACTIVATE`, `IMPRESSION`, `CUSTOM`) representing the attribution event that activates an offer; construct values with `NewOfferActivationTypeFromString()`.
* **`OfferCommonFields.EffectiveStartDate`, `ActivatedDate`, `BoostedDate`, `DeactivationDate`, and `Attribution`** — new optional fields on every offer response carrying per-user attribution state and the effective start date after activation.
* **`GetOffersByUserRequest.FilterCanRedeem`** — new optional filter (set via `SetFilterCanRedeem`) that returns offers the user can redeem, including those that require no attribution; supersedes `FilterHasInteracted`, which is now deprecated.

## v28.1.1 - 2026-12-17
* SDK regeneration
* Unable to analyze changes with AI, incrementing PATCH version.

## v28.1.0 - 2026-12-16
### Added
* **`FileTypePayableStatementFile`** — new `FileType` enum value (`"payableStatementFile"`) representing the CSV sent with each payable, containing the transactions it pays plus open transactions through the end of the previous month. `NewFileTypeFromString()` now recognises this value, and `FileMetadataAttribute.FileName`, `PeriodStart`, and `PeriodEnd` are populated for this file type.

## v28.0.0 - 2026-12-16
### Breaking Changes
* **`UserTransferUpdateAttributes.FromOrganizationId`** has been renamed to **`OriginatingIssuerId`** (JSON field also changed from `fromOrganizationId` to `originatingIssuerId`). Update all references to use the new field name.
* **`UserTransferUpdateAttributes.ToOrganizationId`** has been renamed to **`DestinationIssuerId`** (JSON field also changed from `toOrganizationId` to `destinationIssuerId`). Update all references to use the new field name.
* **`GetFromOrganizationId()`** and **`SetFromOrganizationId()`** on `UserTransferUpdateAttributes` have been renamed to **`GetOriginatingIssuerId()`** and **`SetOriginatingIssuerId()`**. Update all call sites accordingly.
* **`GetToOrganizationId()`** and **`SetToOrganizationId()`** on `UserTransferUpdateAttributes` have been renamed to **`GetDestinationIssuerId()`** and **`SetDestinationIssuerId()`**. Update all call sites accordingly.

## v27.2.0 - 2026-12-15
### Added
* **`LocationAttributes.Distance`** — new optional `*float64` field (with **`GetDistance()`** and **`SetDistance()`**) exposing the distance in miles from the requested latitude/longitude point to the location; populated by Get Locations By User only when both coordinates are provided.

## v27.1.2 - 2026-12-10
* SDK regeneration
* Unable to analyze changes with AI, incrementing PATCH version.

## v27.1.1 - 2026-10-16
* chore: clarify DayOfMonth behavior for months with fewer days
* Update the godoc comment on the `Cadence.DayOfMonth` field to document
* that when a day value of 29–31 is specified and the target month does
* not have that many days, delivery falls on the last day of that month.
* Key changes:
* Extended the `DayOfMonth` field comment to note end-of-month fallback
* behavior for days 29–31 in shorter months
* 🌿 Generated with Fern

## v27.1.0 - 2026-10-16
### Added
* **`WeekOfMonth`** — new enum type (`"FIRST"` / `"LAST"`) representing which occurrence of a `dayOfWeek` in the month to deliver on; construct via `NewWeekOfMonthFromString` or the `WeekOfMonthFirst`/`WeekOfMonthLast` constants.
* **`Cadence.WeekOfMonth`** field with **`GetWeekOfMonth()`** and **`SetWeekOfMonth()`** — enables monthly cadence scheduling by the first or last occurrence of a given weekday, requires `frequency: MONTHLY` and `dayOfWeek`, and cannot be combined with `dayOfMonth`.
* **`EmailPlacementAttributes.CreatedAt`** (`time.Time`) field with **`GetCreatedAt()`** and **`SetCreatedAt()`** — exposes the timestamp at which an email placement was created, with full JSON marshal/unmarshal support.
* **`PushNotificationPlacementAttributes.CreatedAt`** (`time.Time`) field with **`GetCreatedAt()`** and **`SetCreatedAt()`** — exposes the timestamp at which a push notification placement was created, with full JSON marshal/unmarshal support.

## v27.0.1 - 2026-10-15
* chore: update PlacementContent doc to reflect email/push offer behavior
* The godoc comment for the `PlacementContent` method has been updated to
* reflect that email and push-notification placements now return
* `standardOffer` resources as a preview of a send (up to `availableSlots`
* offers for email and up to one offer for push), rather than responding
* with a `400`. This is a documentation-only change with no API surface
* modifications.
* Key changes:
* Removed the statement that email and push-notification placements
* respond with a `400` error
* Added clarification that email and push placements return
* `standardOffer` resources as a send preview
* Documented the slot limits: up to `availableSlots` offers for email
* and up to one offer for push
* 🌿 Generated with Fern

## v27.0.0 - 2026-10-15
### Breaking Changes
* **`NotificationDataUnionVisitor`** — a new required method `VisitPayoutReconciliationFile(*PayoutReconciliationFileData) error` has been added to the interface; all existing implementations must add this method to continue compiling.
### Added
* **`NotificationTypePayoutReconciliationFile`** — new `NotificationType` constant (`"payoutReconciliationFile"`) for payout reconciliation file notifications.
* **`PayoutReconciliationFileData`**, **`PayoutReconciliationFileAttributes`**, and **`PayoutReconciliationFileRelationships`** — new structs representing the payout reconciliation file notification payload, with full getter, setter, marshal, and unmarshal support.
* **`NotificationDataUnion.PayoutReconciliationFile`** field and **`GetPayoutReconciliationFile()`** accessor — allow reading the new union variant from a received notification.

## v26.3.0 - 2026-10-14
### Added
* **`FileMetadataAttribute.PeriodStart`** and **`FileMetadataAttribute.PeriodEnd`** — new optional `*string` fields representing the inclusive start and end of a reporting period (RFC 3339, UTC); present only when a period was supplied at file upload time.
* **`FileMetadataAttribute.GetPeriodStart()`** and **`FileMetadataAttribute.GetPeriodEnd()`** — new accessor methods for the reporting period fields.
* **`FileMetadataAttribute.SetPeriodStart()`** and **`FileMetadataAttribute.SetPeriodEnd()`** — new setter methods that mark the period fields as explicitly set, ensuring they are included during serialization even when empty or null.

## v26.2.0 - 2026-10-07
### Added
* **`PhoneNumber`** — new struct representing a phone number in E.164 format with an optional `PhoneNumberType` (`MOBILE`, `HOME`, `WORK`, `OTHER`); includes full getter, setter, marshal, and unmarshal support.
* **`PostalCode`** — new struct representing a 5-digit postal code with an optional `PostalCodeType` (`PHYSICAL`, `BILLING`, `OTHER`); includes full getter, setter, marshal, and unmarshal support.
* **`UserRequestAttributes.PhoneNumbers`** and **`UserRequestAttributes.PostalCodes`** — new optional list fields (up to 10 entries each) for supplying phone numbers and postal codes when creating a user; sending the list replaces all values on file.
* **`UpdateUserRequestAttributes.PhoneNumbers`** and **`UpdateUserRequestAttributes.PostalCodes`** — same optional list fields available on the update request attributes type.

## v26.1.1 - 2026-10-06
* chore: update child organization name validation docs
* Update the godoc comments and method documentation to reflect the
* revised name validation rules for child organizations: names now require
* at least two letters or numbers (previously at least one letter) and may
* contain letters, numbers, and spaces (previously letters and spaces only).
* Key changes:
* `ChildOrganizationAttributes.Name` field comment updated to reflect new validation rules
* `CreateChildAttributes.Name` field comment updated to reflect new validation rules
* `UpdateChildAttributes.Name` field comment updated to reflect new validation rules
* `Client.Create` method godoc updated to match new name requirements
* 🌿 Generated with Fern

## v26.1.0 - 2026-09-25
### Added
* **`RejectedReasonMaxRedemptionLimitReached`** — new `RejectedReason` constant (`"MAX_REDEMPTION_LIMIT_REACHED"`) added to represent cases where a user has reached the maximum redemption limit for a reward.

## v26.0.0 - 2026-09-21
### Breaking Changes
* **`RewardNotificationAttributes`** — the exported struct and all its associated methods (`GetMessage`, `GetName`, `GetAttributionUrl`, `GetSurveyUrl`, `GetCardProductId`, `GetTransactionTimestamp`, `GetTransactionId`, `GetTransactionAmountInCents`, and all `Set*` variants) have been removed. Remove any references to this type and its methods from your code.
* **`EarnedRewardNotificationAttributes.UserReward`** and **`EarnedRewardSettledAttributes.UserReward`** — the `UserReward` field JSON tag no longer uses `omitempty`; the field is now always included in serialized output even when `nil`. Update any JSON parsing or comparison logic that relied on this field being absent when nil.

## v25.1.0 - 2026-09-15
### Added
* **`DisplayName`** optional field added to `CreateStandardAttributes`, `PlacementAttributes`, and `UpdateStandardAttributes`; use `GetDisplayName()` to read and `SetDisplayName()` to write the cardholder-facing section title for a placement.

## v25.0.1 - 2026-09-10
* chore: update Sort field documentation in GetLocationsByUserRequest
* Improve the godoc comment on the `Sort` field of `GetLocationsByUserRequest`
* to clarify the default sort behavior and how it interacts with latitude/longitude
* filters. No functional or API surface changes are introduced.
* Key changes:
* Expanded the `Sort` field comment to document the default sort order (newest first, descending `createdDate`)
* Clarified that when `filter[latitude]`/`filter[longitude]` are provided, results are ordered by ascending distance first, then newest first
* 🌿 Generated with Fern

## v25.0.0 - 2026-08-31
### Breaking Changes
* **`LocationAttributes.PriceLevel`** — type changed from `*int` to `*string`; price range is now expressed as dollar-sign strings (`"$"` through `"$$$$"`) instead of integers 1–4. Update all reads, writes, and `SetPriceLevel` calls to use `*string` values.
* **`LocationAttributes.GetPriceLevel()`** — return type changed from `*int` to `*string`; update any code that dereferences or compares the returned value as an integer.
* **`LocationAttributes.SetPriceLevel()`** — parameter type changed from `*int` to `*string`; pass a string pointer instead of an integer pointer when setting the price level.

## v24.0.0 - 2026-08-31
### Breaking Changes
* **`users.Client.Uploads`** — the `Uploads` field has been removed from the `users.Client` struct; remove any references to `client.Users.Uploads` and migrate upload operations to the bulk upload flow.
* **`uploads.Client` / `uploads.RawClient`** — the entire `users/uploads` package has been deleted, including `NewClient()`, `NewRawClient()`, `Create()`, `CreatePart()`, and `Update()`; update import paths and migrate to the [Create Bulk Transactions Upload URL](/2024-10-01/api/transactions/create-bulk-transactions-upload-url) endpoint.
* **`UploadPartMultiStatus`** — the exported error type and its `UnmarshalJSON`, `MarshalJSON`, and `Unwrap` methods have been deleted; replace type-assertions on this error with handling of raw `APIError` responses.
* **`users.ErrorCodes`** — HTTP 207 and 409 error code handlers have been removed; callers that relied on typed error mappings must now handle raw `APIError` responses instead.
* **Upload request/response types** — `CreateUploadPartDataUnion`, `CreateUploadPartMultiStatusResponse`, `CreateUploadRequestObject`, `CreateUploadResponseData`, `UpdateUploadRequestObject`, `UpdateUploadResponseData`, `StartHistoricalUploadNoData`, `HistoricalTransactionCompleteNoData`, and all related union/visitor types have been removed from the `users` package; remove all references to these types.

## v23.0.0 - 2026-08-27
### Breaking Changes
* **`FileTypeValidatedTransactionDailyReconciliationFile`** — the exported `FileType` constant and its corresponding `"validatedTransactionDailyReconciliationFile"` case in `NewFileTypeFromString` have been removed; update any code that references this constant or handles this file type string.

## v22.0.0 - 2026-08-25
### Breaking Changes
* **`BatchActivationPlacementAttributes`** — `Status` field and `GetStatus()`/`SetStatus()` methods removed; callers that read or set placement status on this type must be updated.
* **`GroupPlacementAttributes`** and **`PlacementAttributes`** — `Status` field and `GetStatus()`/`SetStatus()` methods removed; update any code that accessed placement status through these response types.
* **`CreateBatchActivationAttributes`**, **`CreateGroupAttributes`**, and **`CreateStandardAttributes`** — optional `Status *PlacementStatus` field and its accessors removed; remove any `SetStatus` calls when constructing create requests.
* **`UpdateBatchActivationAttributes`**, **`UpdateGroupAttributes`**, and **`UpdateStandardAttributes`** — optional `Status *PlacementStatus` field and its accessors removed; remove any `SetStatus` calls when constructing update requests.
### Changed
* **`PlacementStatus`**, **`EmailPlacementAttributes.Status`**, and **`PushNotificationPlacementAttributes.Status`** — documentation updated to clarify that `INACTIVE` pauses scheduled deliveries only and has no effect on content serving.

## v21.2.0 - 2026-08-24
### Added
* **`PlacementStatus`** — new string enum type with constants `PlacementStatusActive` and `PlacementStatusInactive`, plus `NewPlacementStatusFromString()` constructor and `Ptr()` helper, representing whether a placement actively serves content.
* **`Status` field on response attribute types** — `BatchActivationPlacementAttributes`, `EmailPlacementAttributes`, `GroupPlacementAttributes`, `PlacementAttributes`, and `PushNotificationPlacementAttributes` now expose a required `Status PlacementStatus` field with `GetStatus()` and `SetStatus()` accessors.
* **`Status` field on create/update attribute types** — all `Create*Attributes` and `Update*Attributes` structs gain an optional `Status *PlacementStatus` field (omitted from the request when nil); defaults to `ACTIVE` on create and preserves the current value when omitted on update.

## v21.1.0 - 2026-08-18
### Added
* **`CuisineOption`** — new string enum type in the root package with 130+ constants covering food, beverage, and entertainment venue categories (e.g. `CuisineOptionPizza`, `CuisineOptionSushi`, `CuisineOptionBrewery`), plus `NewCuisineOptionFromString()` constructor and `Ptr()` helper.
* **`LocationRating`** — new struct in the `users` package representing a customer rating with a `Value float64` (1–5 scale) and optional `Count *int` (number of ratings), with full getter, setter, marshal, and unmarshal support.
* **`LocationAttributes.Cuisine`**, **`LocationAttributes.Rating`**, and **`LocationAttributes.PriceLevel`** — three new optional fields on `LocationAttributes` exposing venue category, customer rating, and price level (1–4) respectively, each with typed getters and setters.

## v21.0.1 - 2026-08-07
* chore: add godoc comments to GetLocationsByUserRequest filter fields
* Improve developer experience by documenting the filter fields on
* GetLocationsByUserRequest with precise behavioral descriptions. Also
* update the Locations method godoc to remove outdated guidance about
* field prioritization.
* Key changes:
* Add inline godoc comments to FilterCity, FilterZipCode, FilterState,
* FilterLongitude, FilterLatitude, and FilterRadius explaining exact-match
* vs. substring semantics and how radius search interacts with lat/long
* Remove stale comment stating longitude/latitude are prioritized over
* state, city, and zip code from the Locations client method
* 🌿 Generated with Fern

## v21.0.0 - 2026-08-05
### Breaking Changes
* **`ExternalOrganizationAttributes.CardNetworks`** — field type changed from `[]CardNetwork` to `[]OrganizationCardNetwork`; update all read and write sites to use the new type.
* **`ExternalOrganizationAttributes.GetCardNetworks()`** — return type changed from `[]CardNetwork` to `[]OrganizationCardNetwork`; update all callers.
* **`ExternalOrganizationAttributes.SetCardNetworks()`** — parameter type changed from `[]CardNetwork` to `[]OrganizationCardNetwork`; update all callers.
### Added
* **`OrganizationCardNetwork`** — new string enum type with constants `OrganizationCardNetworkVisa`, `OrganizationCardNetworkMastercard`, `OrganizationCardNetworkAmericanExpress`, and `OrganizationCardNetworkDiscover`, plus `NewOrganizationCardNetworkFromString()` constructor and `Ptr()` helper.

## v20.0.0 - 2026-08-05
### Breaking Changes
* **`OfferComponents`**, **`CtaAction`**, **`CtaComponent`**, **`ButtonStyle`** — removed from the `users` package; update all references to use the root `kardgosdk` package types (e.g. `*kardgosdk.OfferComponents`).
* **`LogoFlare`**, **`LogoFlareBadge`**, **`LogoFlareBadgePosition`**, **`LogoFlareBorderColor`** — removed from the `users` package; update all references to use the root `kardgosdk` package types.
* **`ProgressBar`** and all related progress bar types (`ProgressBarLabels`, `ProgressBarSegments`, etc.) — removed from the `users` package; update all references to use the root `kardgosdk` package types.
* **`PlacementContentResponse`** — removed from the `users` package entirely; remove all references and usages.
### Added
* **`OfferComponents`**, **`CtaAction`**, **`CtaComponent`**, and **`ButtonStyle`** — new root-package types for composing and styling offer UI components including CTA buttons and their actions.
* **`LogoFlare`**, **`LogoFlareBadge`**, **`LogoFlareBorderColor`**, and **`LogoFlareBadgePosition`** — new root-package types and enums for configuring logo border and badge decorations on offer cards.
* **`ProgressBar`** and related types — new root-package types for rendering and tracking segmented offer redemption progress bars.
* **`RewardedTransactionAttributes.Components`** — new optional `*OfferComponents` field (with getter and setter) carrying UI component data such as progress bars for progressive and punch-card offers.

## v19.0.0 - 2026-08-04
### Breaking Changes
* **`ClawbackData`** — type and all its getter/setter methods have been removed; remove all references and usages.
* **`FailedTransactionData`**, **`FailedTransactionAttributes`**, and **`FailedTransactionRelationships`** — types and all their getter/setter methods have been removed; remove all references and usages.
* **`ValidTransactionData`**, **`ValidTransactionAttributes`**, **`ValidTransactionCommissionEarned`**, and **`TransactionRelationships`** — types and all their getter/setter methods have been removed; remove all references and usages.
* **`NotificationDataUnion`** — the `ValidTransaction`, `FailedTransaction`, and `Clawback` fields and their corresponding `GetValidTransaction()`, `GetFailedTransaction()`, and `GetClawback()` methods have been removed; update any code reading or writing these fields.
* **`NotificationDataUnionVisitor`** — `VisitValidTransaction()`, `VisitFailedTransaction()`, and `VisitClawback()` have been removed from the interface; remove these methods from all implementations of the interface.

## v18.0.0 - 2026-08-04
### Breaking Changes
* **`MatchedTransactionsAttributes`** and **`MatchedTransactionsRequest`** — both types and all their getter/setter methods have been removed; migrate pre-matched transaction submissions to the `transaction` or `coreTransaction` variants of the `Transactions` union.
* **`Transactions.MatchedTransaction`** field and **`GetMatchedTransaction()`** method — removed from the `Transactions` struct; update any code reading or writing this field.
* **`TransactionsVisitor.VisitMatchedTransaction()`** — removed from the `TransactionsVisitor` interface; remove this method from all implementations of the interface.
* **`PaymentType`** — enum type and all constants (`PaymentTypeCard`, `PaymentTypeCash`, `PaymentTypeUnknown`) removed; remove all references and usages.
* **`ReceiptMediumType`** — enum type and all constants (`ReceiptMediumTypeElectronic`, `ReceiptMediumTypePhysical`) removed; remove all references and usages.

## v17.0.0 - 2026-08-03
### Breaking Changes
* **`NotificationTypeValidTransaction`**, **`NotificationTypeFailedTransaction`**, and **`NotificationTypeClawback`** — these three `NotificationType` enum constants have been removed; update any switch statements, comparisons, or assignments referencing these values, and remove handling for `"validTransaction"`, `"failedTransaction"`, and `"clawback"` strings passed to `NewNotificationTypeFromString`.
* **`TransactionsRequestBody`** — the `matchedTransaction` variant is no longer a supported discriminator value in the `Data` union; callers submitting pre-matched transactions should migrate to the `transaction` or `coreTransaction` types as appropriate.

## v16.1.0 - 2026-08-03
### Added
* **`NotificationMediumEmail`** — new `NotificationMedium` enum constant (`"EMAIL"`) representing email as a notification delivery channel; `NewNotificationMediumFromString` now recognizes `"EMAIL"` as a valid input.

## v16.0.0 - 2026-07-29
### Breaking Changes
* **`EarnedRewardRejectedAttributes.Reason`** — type changed from `string` to `RejectedReason`; update all assignments, comparisons, and variables typed as `string` to use `RejectedReason` (e.g. `RejectedReasonUserNotEnrolled`) or `NewRejectedReasonFromString`.
* **`EarnedRewardRejectedAttributes.GetReason()`** and **`SetReason()`** — return/parameter type updated to `RejectedReason`; callers must update their type assertions and assignments accordingly.
### Added
* **`RejectedReason`** — new string enum type representing the reason a matched transaction was rejected; includes constants `RejectedReasonAggregatorCardOverlap`, `RejectedReasonSettlementRejected`, `RejectedReasonUserNotEnrolled`, and `RejectedReasonUserNotInAudienceSegment`, plus a `NewRejectedReasonFromString` constructor and `Ptr()` helper.

## v15.2.0 - 2026-07-28
### Added
* **`EarnedRewardsRange`** — new string enum type representing the time window for earned rewards queries; includes constants `EarnedRewardsRangeLast12Months` (`"12M"`), `EarnedRewardsRangeLast6Months` (`"6M"`), `EarnedRewardsRangeLast3Months` (`"3M"`), and `EarnedRewardsRangeYearToDate` (`"YTD"`), plus a `NewEarnedRewardsRangeFromString` constructor and `Ptr()` helper.
* **`GetEarnedRewardsRequest.FilterRange`** — new optional `*EarnedRewardsRange` field (and corresponding `SetFilterRange()` method) that maps to the `filter[range]` query parameter, scoping both the returned transactions and `lifetimeRewardsInCents` to the chosen window.

## v15.1.0 - 2026-07-15
### Added
* **`ContentStrategyFilters`** — new struct consolidating offer-filtering options (`Categories`, `CategoryExclusions`, `MerchantExclusions`, `OfferFeatures`) for content strategies, with full getter, setter, and JSON marshal/unmarshal support.
* **`Filters`** field on `ContentStrategyAttributes`, `CreateContentStrategyAttributes`, and `UpdateContentStrategyAttributes` — exposes a `*ContentStrategyFilters` value with corresponding `GetFilters()` and `SetFilters()` methods.
* **`OfferFeatures`** — new string enum type representing offer features that can be used to filter offers in a content strategy; includes the `OfferFeaturesInteractive` constant and `NewOfferFeaturesFromString` constructor.

## v15.0.0 - 2026-07-15
### Breaking Changes
* **`EarnedRewardApprovedData.Attributes`** — type changed from `*RewardNotificationAttributes` to `*EarnedRewardNotificationAttributes`; update all type references and any variables typed as `*RewardNotificationAttributes` to use `*EarnedRewardNotificationAttributes` instead.
* **`EarnedRewardApprovedData.GetAttributes()`** and **`SetAttributes()`** — return/parameter type updated to `*EarnedRewardNotificationAttributes`; callers must update their type assertions and assignments.
### Added
* **`EarnedRewardNotificationAttributes`** — new struct replacing `RewardNotificationAttributes` for approved-reward notifications, carrying message, merchant name, attribution URL, transaction details, category, user reward, assets, and purchase channels.
* **`UserReward`** — new struct representing the commission type (`CommissionType`) and value (`float64`) for an offer reward, surfaced on both `EarnedRewardNotificationAttributes` and `EarnedRewardSettledAttributes`.
* **`EarnedRewardSettledAttributes`** — four new optional fields added: `CategoryName`, `UserReward`, `Assets`, and `PurchaseChannel`, with corresponding getters and setters.

## v14.0.0 - 2026-07-15
### Breaking Changes
* **`NotificationDataUnionVisitor`** — new required method `VisitEarnedRewardRejected(*EarnedRewardRejectedData) error` added to the interface; all existing implementations must add this method to continue compiling.
### Added
* **`NotificationTypeEarnedRewardRejected`** — new `NotificationType` enum constant (`"earnedRewardRejected"`) recognized by `NewNotificationTypeFromString`.
* **`EarnedRewardRejectedAttributes`** — new struct carrying the reason code, display message, transaction ID, amount, and optional timestamp for a rejected reward notification.
* **`EarnedRewardRejectedData`** — new struct wrapping `EarnedRewardRejectedAttributes` and `RejectedTransactionRelationships`, surfaced as the `EarnedRewardRejected` field on `NotificationDataUnion`.
* **`RejectedTransactionRelationships`** — new struct linking the user and transaction relationship references for a rejected-reward notification.

## v13.4.0 - 2026-07-10
### Added
* **`ContentStrategySortOffersNearYou`** — new `ContentStrategySort` enum value (`"OFFERS_NEAR_YOU"`) representing a location-based offers sort; recognized by `NewContentStrategySortFromString` for round-trip serialization.

## v13.3.0 - 2026-07-02
### Added
* **`ProgressBarSegmentProgress`** — new type representing the fill state of a single progress bar segment node, with `Completed` and `Total` integer fields and full JSON serialization support.
* **`ProgressBarSegments.Progress`** — new field (`[]*ProgressBarSegmentProgress`) exposing per-segment fill state, index-aligned with the segment nodes array; accessible via `GetProgress` and `SetProgress`.

## v13.2.1 - 2026-07-02
* chore: update User-Agent header placeholder and clarify FilterSearch doc
* Update the User-Agent header value to the Fern version placeholder and
* improve the godoc comment for the FilterSearch field on
* GetOffersByUserRequest to more accurately describe its matching behavior.
* Key changes:
* Replace versioned User-Agent string with "0.0.0-fern-placeholder" in request_option.go
* Clarify FilterSearch comment: now documents substring matching on offer name or category name, not just merchant name
* 🌿 Generated with Fern

## v13.2.0 - 2026-06-29
### Added
* **`OfferMediumPush`** — new `OfferMedium` enum value (`"PUSH"`) representing the push channel; recognized by `NewOfferMediumFromString` for round-trip serialization.

## v13.1.0 - 2026-06-23
### Added
* **`BatchesMeta`** — new type representing metadata about a batch placement, with `PlacementName` field and getter/setter methods.
* **`BatchesResponseObject.Meta`** — new optional field of type `BatchesMeta` providing placement metadata in batch responses.
* **`OffersMeta.PlacementName`** — new optional field exposing the display name of the placement resolved server-side; populated on the Get Placement Content endpoint.

## v13.0.0 - 2026-06-23
### Breaking Changes
* **`Client.PlacementOffers`** and **`Client.PlacementBatches`** methods (and their `RawClient` counterparts) have been removed; migrate to the unified **`Client.PlacementContent`** endpoint, which resolves the placement type server-side and returns either offers or batches automatically.
* **`GetOffersByPlacementRequest`** and **`GetBatchesByPlacementRequest`** types have been removed; use **`GetPlacementContentRequest`** with `PlacementContent` instead.
* **`PlacementContentData`** union type and **`PlacementContentDataVisitor`** interface have been removed and replaced by **`PlacementContentResponse`** (a union of `OffersResponseObject` / `BatchesResponseObject`) and **`PlacementContentResponseVisitor`** (with `VisitOffersResponseObject` / `VisitBatchesResponseObject` methods); update all type assertions, visitor implementations, and `Accept` call sites accordingly.

## v12.2.0 - 2026-06-22
### Added
* **`Client.PlacementContent`** — new method that retrieves placement content for a given organization, user, and placement ID; the server resolves the placement type automatically, returning `standardOffer` resources for standard placements and `placementBatch` slot resources for batch-activation or group placements.
* **`GetPlacementContentRequest`** — new request type with optional `Include` and `SupportedComponents` fields (and `SetInclude`/`SetSupportedComponents` setters) used to parameterize the `PlacementContent` call.
* **`PlacementContentData`** — new union type that wraps either an `OfferDataUnion` or a `PlacementBatchData` resource, with `GetOfferDataUnion()`, `GetPlacementBatchData()`, and `Accept(PlacementContentDataVisitor)` for exhaustive dispatch.
* **`PlacementContentResponse`** — new JSON:API response envelope with `Data`, `Links`, `Included`, and `Meta` fields, mirroring the shape of the existing offers and batches responses.

## v12.1.0 - 2026-06-17
### Added
* **`TransactionsAttributes.AccountId`** — new optional `*string` field representing an account identifier associated with a transaction, accessible via `GetAccountId()` and settable via `SetAccountId()`.

## v12.0.0 - 2026-06-11
* feat!: rename MainPage/BatchActivationRelationships types and add email/group placement support
* This release introduces two new placement types (email and group), renames
* the `placementMainPage` discriminant to `placement` across all union types,
* and replaces several `MainPage`-prefixed types with more generic equivalents.
* Existing implementations of `CreatePlacementDataUnionVisitor`,
* `UpdatePlacementDataUnionVisitor`, `PlacementFormatUnionVisitor`, and
* `IncludedResourceVisitor` must be updated to satisfy the revised interfaces.
* Key changes:
* Removed `BatchActivationPlacementRelationships`; replaced by new `SlottedPlacementRelationships` (used by both batch-activation and group placements)
* Renamed `MainPagePlacementAttributes` → `PlacementAttributes`, `MainPagePlacementData` → `PlacementData`, `CreateMainPageAttributes` → `CreateStandardAttributes`, `CreateMainPagePlacementData` → `CreateStandardPlacementData`, `UpdateMainPageAttributes` → `UpdateStandardAttributes`, `UpdateMainPagePlacementData` → `UpdateStandardPlacementData`
* Renamed visitor methods `VisitPlacementMainPage` → `VisitPlacement` and union fields `PlacementMainPage` → `Placement` across `CreatePlacementDataUnion`, `UpdatePlacementDataUnion`, `PlacementFormatUnion`, and `IncludedResource`
* Added new `placementEmail` and `placementGroup` placement types with full create/update/read type families (`CreateEmailAttributes`, `CreateEmailPlacementData`, `EmailPlacementAttributes`, `EmailPlacementData`, `UpdateEmailAttributes`, `UpdateEmailPlacementData`, `CreateGroupAttributes`, `CreateGroupPlacementData`, `GroupPlacementAttributes`, `GroupPlacementData`, `UpdateGroupAttributes`, `UpdateGroupPlacementData`)
* Added `PlacementTypeFilterPlacementEmail` and `PlacementTypeFilterPlacementGroup` constants; renamed `PlacementTypeFilterPlacementMainPage` → `PlacementTypeFilterPlacement`
* 🌿 Generated with Fern

## v11.0.0 - 2026-06-10
### Breaking Changes
* **`NotificationDataUnionVisitor`** — two new required methods `VisitPushNotificationPlacementFile(*PushNotificationPlacementFileData) error` and `VisitEmailNotificationPlacementFile(*EmailNotificationPlacementFileData) error` have been added to the interface; all existing implementations must add these methods to continue compiling.
### Added
* **`NotificationTypePushNotificationPlacementFile`** and **`NotificationTypeEmailNotificationPlacementFile`** — new `NotificationType` constants for placement file webhook notifications.
* **`PushNotificationPlacementFileData`**, **`PushNotificationPlacementFileAttributes`**, and **`PushNotificationPlacementFileRelationships`** — new types representing a push-notification placement file notification payload, including presigned download URL, cadence, and available slot count.
* **`EmailNotificationPlacementFileData`**, **`EmailNotificationPlacementFileAttributes`**, and **`EmailNotificationPlacementFileRelationships`** — new types representing an email placement file notification payload, including organization ID, presigned download URL, cadence, and available slot count.
* **`NotificationDataUnion.PushNotificationPlacementFile`** and **`NotificationDataUnion.EmailNotificationPlacementFile`** — new union fields with corresponding `GetPushNotificationPlacementFile()` and `GetEmailNotificationPlacementFile()` accessors.

## v10.1.0 - 2026-06-10
### Added
* **`UpdateUserRequestAttributes.HistoricalTransactionsSent`** — new optional `*bool` field that confirms historical transactions have been sent for a user; once set to `true` it cannot be reverted, accessible via `GetHistoricalTransactionsSent` and `SetHistoricalTransactionsSent`.

## v10.0.0 - 2026-06-01
### Breaking Changes
* **`PlacementBatchAttributes.ShortDescription`** — field and its `GetShortDescription`/`SetShortDescription` methods are removed; migrate by reading `shortDescription` from the `Components` (`*OfferComponents`) field instead.
* **`PlacementBatchAttributes.LongDescription`** — field and its `GetLongDescription`/`SetLongDescription` methods are removed; migrate by reading `longDescription` from the `Components` (`*OfferComponents`) field instead.

## v9.1.0 - 2026-06-01
### Added
* **`PlacementBatchAttributes.ShortDescription`** — new string field with a brief, human-readable label describing how long a slot stays activated after a user taps activate (e.g. `"Activated for 24 hours"`), accessible via `GetShortDescription` and `SetShortDescription`.
* **`PlacementBatchAttributes.LongDescription`** — new string field with a fuller description of the slot's activation behavior, clarifying which offers are activated and for how long, accessible via `GetLongDescription` and `SetLongDescription`.

## v9.0.0 - 2026-06-01
### Breaking Changes
* **`BatchSlotData`** struct is removed; migrate by using the new `PlacementBatchData` (which exposes `Id` and `Attributes`) and `PlacementBatchAttributes` (which carries `Name`, `IsActive`, `LastActivatedAt`, `ExpiresAt`, `Components`, `Assets`, and `Offers`) instead.
* **`BatchesResponseObject.Data`** type changed from `[]*BatchSlotData` to `[]*PlacementBatchData`; update all call sites that read or write this field, including `GetData()` and `SetData()`.
### Added
* **`PlacementBatchData`** — new JSON:API resource struct representing a batch-activation slot, with `Id` (stable slot identifier), a `type` literal of `"placementBatch"`, and an `Attributes` field pointing to `PlacementBatchAttributes`.
* **`PlacementBatchAttributes`** — new struct holding slot-level detail: `Name`, `IsActive`, `LastActivatedAt`, `ExpiresAt`, `Components`, `Assets`, and `Offers`, with corresponding getters and setters.

## v8.0.0 - 2026-06-01
* feat!: replace BatchActivationSlot with JSON:API relationship model
* Refactor the batch-activation placement API surface to align with the
* JSON:API specification. Slots are no longer embedded directly inside
* `BatchActivationPlacementAttributes`; instead they are exposed via a
* `relationships.slots` to-many relationship on `BatchActivationPlacementData`
* and returned as `batchActivationSlot` entries in the `included` array.
* The `included` field on `PlacementListResponse` and `PlacementResource`
* changes from `[]*ContentStrategyResponse` to `[]*IncludedResource`, a
* new discriminated union that can carry content strategies, batch-activation
* slots, and referenced placements. Slot creation/update fields rename
* `ContentStrategyId` → `PlacementId` throughout.
* Key changes:
* `BatchActivationPlacementAttributes.Slots` field and `GetSlots`/`SetSlots` methods removed; slot detail now lives in `BatchActivationPlacementData.Relationships` (`*BatchActivationPlacementRelationships`)
* `BatchActivationSlot` struct renamed/replaced by `BatchActivationSlotInclusion` (with `BatchActivationSlotAttributes` and `BatchActivationSlotRelationships`); old `SlotId`/`ContentStrategyId` fields removed
* `CreateBatchActivationSlot.ContentStrategyId` renamed to `PlacementId`; `UpdateBatchActivationSlot.ContentStrategyId` renamed to `PlacementId`
* `PlacementListResponse.Included` and `PlacementResource.Included` type changed from `[]*ContentStrategyResponse` to `[]*IncludedResource`
* New exported types added: `BatchActivationPlacementRelationships`, `BatchActivationSlotAttributes`, `BatchActivationSlotInclusion`, `BatchActivationSlotRelationships`, `ContentStrategyInclusion`, `IncludedResource`, `IncludedResourceVisitor`, `PlacementRelationships`, `ResourceIdentifier`, `ToManyRelationship`, `ToOneRelationship`
* 🌿 Generated with Fern

## v7.3.0 - 2026-05-28
### Added
* **`BatchSlotData.Components`** — new optional `*OfferComponents` field exposing slot-level UI components (a `cta` when the slot has no active activation, or a `logoFlare` decoration when it does), accessible via `GetComponents` and `SetComponents`.
* **`BatchSlotData.Assets`** — new optional `[]*Asset` field exposing slot-level visual assets (currently a single `IMG_VIEW` SVG icon), accessible via `GetAssets` and `SetAssets`.

## v7.2.0 - 2026-05-28
### Added
* **`GetEarnedRewardsRequest.FilterPaidInFullOnly`** — new optional `*bool` field (and `SetFilterPaidInFullOnly` setter) that, when `true`, restricts the earned rewards response to transactions paid in full to the issuer (`paidToIssuer` is `PAID_IN_FULL`) and limits `lifetimeRewardsInCents` to those transactions only.

## v7.1.1 - 2026-05-28
* chore: update child organization name validation doc comments
* Update godoc comments across `ChildOrganizationAttributes`,
* `CreateChildAttributes`, `UpdateChildAttributes`, and the `Client.Create`
* method to reflect the revised name validation rule: names must contain at
* least one letter and may include letters and spaces, replacing the previous
* "uppercase, no spaces" constraint.
* Key changes:
* `ChildOrganizationAttributes.Name` doc: "at least one letter; letters and spaces only"
* `CreateChildAttributes.Name` doc: "at least one letter; letters and spaces only"
* `UpdateChildAttributes.Name` doc: "at least one letter; letters and spaces only"
* `Client.Create` godoc: updated inline description to match new name rule
* 🌿 Generated with Fern

## v7.1.0 - 2026-05-27
### Added
* **`EarnedRewardRelationships.Offer`** — new optional `*RelationshipSingle` field representing the offer relationship on an earned reward, accessible via the new `GetOffer` and `SetOffer` methods.

## v7.0.1 - 2026-05-27
* chore: update doc comment links in uploads client
* Update stale relative API documentation links in the `Create` and
* `CreatePart` method godoc comments to use fully-qualified versioned
* paths. No exported signatures, types, or behavior were changed.
* Key changes:
* `Client.Create` godoc: link to Add Upload Part updated from `/api/uploads/create-upload-part` to `/2024-10-01/api/transactions/uploads/create-part`
* `Client.CreatePart` godoc: link to Create Upload updated from `/api/uploads/create-upload` to `/2024-10-01/api/transactions/uploads/create`
* 🌿 Generated with Fern

## v7.0.0 - 2026-05-26
### Breaking Changes
* **`CreateAttributionRequestUnionVisitor`** — a new `VisitPlacementSlotAttribution(*PlacementSlotAttributionRequest) error` method has been added to the interface; all existing implementations must add this method to continue compiling.
### Added
* **`Client.ActivatePlacementSlot`** and **`RawClient.ActivatePlacementSlot`** — new methods that call `POST /v2/issuers/{organizationId}/users/{userId}/placements/{placementId}/slot/{slotId}/activate` to record a slot-level activation event and fan out per-offer ACTIVATE events, returning the event ID and resolved offer IDs.
* **`ActivatePlacementSlotResponse`**, **`ActivatePlacementSlotResponseData`**, and **`ActivatePlacementSlotResponseAttributes`** — new response structs for the slot activation endpoint, exposing `PlacementId`, `SlotId`, `EventCode`, `Medium`, `EventDate`, and `OfferIds`.
* **`PlacementSlotAttributionRequest`**, **`PlacementSlotAttributionAttributes`**, and **`PlacementSlotMedium`** — new types supporting the `placementSlotAttribution` discriminant in `CreateAttributionRequestUnion`, with `PlacementSlotMediumCta` constant and `NewPlacementSlotMediumFromString` constructor.
* **`AttributionState.PlacementId`** and **`AttributionState.SlotId`** — new optional fields (with `GetPlacementId`, `GetSlotId`, `SetPlacementId`, `SetSlotId` methods) to carry placement context on attribution state.

## v6.3.0 - 2026-05-26
### Added
* **`GetBatchesByPlacementRequest`** — new request struct with an optional `SupportedComponents` query parameter for the batch-activation placement endpoint.
* **`BatchSlotData`** — new struct representing a single slot in a batch-activation placement, exposing `SlotId`, `Alias`, `IsActive`, `LastActivatedAt`, `ExpiresAt`, and `Offers` fields with full JSON serialization support.
* **`BatchesResponseObject`** — new response struct wrapping an ordered list of `BatchSlotData` entries returned by the batches endpoint.
* **`Client.PlacementBatches`** and **`RawClient.PlacementBatches`** — new methods that call `GET /v2/issuers/{organizationId}/users/{userId}/placements/{placementId}/batches` to retrieve per-slot offer sets and freshness data for a batch-activation placement.

## v6.2.0 - 2026-05-26
### Added
* **`BatchActivationPlacementAttributes`**, **`BatchActivationPlacementData`**, and **`BatchActivationSlot`** — new structs representing a batch-activation placement and its slots as returned by the API.
* **`CreateBatchActivationAttributes`**, **`CreateBatchActivationPlacementData`**, and **`CreateBatchActivationSlot`** — new structs for supplying batch-activation placement data on create requests.
* **`UpdateBatchActivationAttributes`**, **`UpdateBatchActivationPlacementData`**, and **`UpdateBatchActivationSlot`** — new structs for supplying batch-activation placement data on update requests.
* **`PlacementBatchActivation`** field and **`VisitPlacementBatchActivation`** visitor method on `CreatePlacementDataUnion`, `PlacementFormatUnion`, and `UpdatePlacementDataUnion` — enables handling the new `placementBatchActivation` discriminant in all placement union types.
* **`PlacementTypeFilterPlacementBatchActivation`** — new `PlacementTypeFilter` constant for filtering placements by the batch-activation type.

## v6.1.0 - 2026-05-22
### Added
* **`ProgressBarSegment.Separator`** — new optional field (`*ProgressBarSegmentSeparator`) to control the separator style rendered between segment nodes, with `GetSeparator` and `SetSeparator` methods.
* **`ProgressBarSegment.Labels`** — new optional field (`[]*ProgressBarSegmentLabel`) to supply title/description text for each node in the segment, with `GetLabels` and `SetLabels` methods.
* **`ProgressBarSegment.Selection`** — new optional field (`*ProgressBarSegmentSelection`) to specify which nodes the UI renders as selected, with `GetSelection` and `SetSelection` methods.
* **`ProgressBarSegmentLabel`** — new struct with `Title` and `Description` string fields, full JSON serialization support, and `GetTitle`, `GetDescription`, `SetTitle`, `SetDescription` methods.
* **`ProgressBarSegmentSeparator`** and **`ProgressBarSegmentSelection`** — new string enum types with constants (`LINE`; `CURRENT`, `CURRENT_AND_BELOW`), `NewFrom*` constructors, and `Ptr()` helpers.

## v6.0.0 - 2026-05-21
### Breaking Changes
* **`ContentStrategyAttributes.Filter`**, **`CreateContentStrategyAttributes.Filter`**, and **`UpdateContentStrategyAttributes.Filter`** — the `Filter *ContentStrategyFilter` field has been renamed to `Sort *ContentStrategySort` on all three types. Update direct field access and replace `SetFilter(...)` with `SetSort(...)` and `GetFilter()` with `GetSort()`.
* **`ContentStrategyFilter`** type and its constants (`ContentStrategyFilterNewlyLive`, `ContentStrategyFilterExpiringSoon`, `ContentStrategyFilterHighestCashback`, `ContentStrategyFilterPersonalized`) have been removed. Replace with the equivalent `ContentStrategySort` constants (e.g. `ContentStrategySortNewlyLive`).
* **`NewContentStrategyFilterFromString`** has been removed. Use `NewContentStrategySortFromString` instead.

## v5.0.0 - 2026-05-20
### Breaking Changes
* **`ContentStrategyAttributes.CreatedAt`** and **`ContentStrategyAttributes.LastModified`** — exported fields and their `GetCreatedAt()`, `GetLastModified()`, `SetCreatedAt()`, and `SetLastModified()` methods have been removed. Remove any references to these fields or methods from your code.
* **`MainPagePlacementAttributes.CreatedAt`** and **`MainPagePlacementAttributes.LastModified`** — exported fields and their `GetCreatedAt()`, `GetLastModified()`, `SetCreatedAt()`, and `SetLastModified()` methods have been removed. Remove any references to these fields or methods from your code.
* **`PushNotificationPlacementAttributes.CreatedAt`** and **`PushNotificationPlacementAttributes.LastModified`** — exported fields and their `GetCreatedAt()`, `GetLastModified()`, `SetCreatedAt()`, and `SetLastModified()` methods have been removed. Remove any references to these fields or methods from your code.

## v4.0.0 - 2026-05-20
### Breaking Changes
* **`placements.Client.Get`** now requires a new `*organizations.GetPlacementRequest` parameter and returns `*organizations.PlacementResource` instead of `*organizations.PlacementFormatUnion`. Add `nil` (or a populated `GetPlacementRequest`) as the third argument and update any code that reads the return value directly as a `PlacementFormatUnion` to use `result.GetData()` instead.
* **`placements.RawClient.Get`** now requires a new `*organizations.GetPlacementRequest` parameter and returns `*core.Response[*organizations.PlacementResource]` instead of `*core.Response[*organizations.PlacementFormatUnion]`. Apply the same migration as above.
### Added
* **`GetPlacementRequest`** — new request struct with an optional `Include` field (and `SetInclude` setter) to request sideloaded related resources (e.g. `contentStrategy`) when fetching a single placement.
* **`PlacementResource`** — new response struct wrapping `Data *PlacementFormatUnion` and `Included []*ContentStrategyResponse`, returned by `placements.Client.Get` and `placements.RawClient.Get`.
* **`ListPlacementsRequest.Include`** and **`PlacementListResponse.Included`** — new optional field (with getter/setter) to request and receive sideloaded content strategy resources when listing placements.

## v3.0.0 - 2026-05-20
### Breaking Changes
* **`ContentStrategyAttributes.Filters`**, **`CreateContentStrategyAttributes.Filters`**, and **`UpdateContentStrategyAttributes.Filters`** — the `Filters []ContentStrategyFilter` field has been replaced by `Filter *ContentStrategyFilter` (singular, optional pointer). Update direct field access and replace `SetFilters([]ContentStrategyFilter{...})` with `SetFilter(&value)`.
* **`GetFilters()`** on `ContentStrategyAttributes`, `CreateContentStrategyAttributes`, and `UpdateContentStrategyAttributes` — renamed to **`GetFilter()`** and now returns `*ContentStrategyFilter` instead of `[]ContentStrategyFilter`. Update all call sites accordingly.
* **`SetFilters()`** on `ContentStrategyAttributes`, `CreateContentStrategyAttributes`, and `UpdateContentStrategyAttributes` — renamed to **`SetFilter()`` and now accepts `*ContentStrategyFilter` instead of `[]ContentStrategyFilter`. Update all call sites accordingly.

## v2.2.0 - 2026-05-19
### Added
* **`ListPlacementsRequest.FilterContentStrategyId`** — new optional filter field (with `SetFilterContentStrategyId` setter) to narrow placement listings by the ID of a linked content strategy.
* **`CreateMainPageAttributes.ContentStrategyId`** and **`CreatePushNotificationAttributes.ContentStrategyId`** — new optional field (with getter/setter) to link a content strategy to a placement at creation time.
* **`UpdateMainPageAttributes.ContentStrategyId`** and **`UpdatePushNotificationAttributes.ContentStrategyId`** — new optional field (with getter/setter) to link or unlink a content strategy when updating a placement.
* **`MainPagePlacementAttributes.ContentStrategyId`** and **`PushNotificationPlacementAttributes.ContentStrategyId`** — new optional response field (with getter/setter) exposing the ID of the content strategy linked to a placement.

## v2.1.0 - 2026-05-19
### Added
* **`contentstrategies.Client`** — new sub-client on the organizations `Client` with `Create`, `List`, `Get`, `Update`, and `Delete` methods for managing content strategies scoped to an organization.
* **`contentstrategies.RawClient`** — companion raw client returning full HTTP response metadata alongside typed response bodies for all content strategy operations.
* **`ContentStrategyAttributes`**, **`ContentStrategyResponse`**, and **`ContentStrategyListResponse`** — new structs representing content strategy resources with full getter/setter and JSON serialization support.
* **`CreateContentStrategyRequestBody`**, **`UpdateContentStrategyRequestBody`**, and **`ListContentStrategiesRequest`** — new request types for creating, updating, and paginated listing of content strategies.
* **`ContentStrategyFilter`** — new string enum type with constants for `NewlyLive`, `ExpiringSoon`, `HighestCashback`, and `Personalized` filters, plus a `NewContentStrategyFilterFromString` constructor.

## v2.0.1 - 2026-05-14
* chore: update LocationAttributes.PartnerIds comment and omitempty tag
* Refine the `PartnerIds` field on `LocationAttributes` by updating its
* godoc comment from "Only included on LOCAL locations" to "Only applicable
* for LOCAL locations" and removing the `omitempty` JSON/URL tag so the
* field is always serialized when present.
* Key changes:
* Update `PartnerIds` godoc comment for clarity ("Only applicable for LOCAL locations")
* Remove `omitempty` from `json` and `url` struct tags on `PartnerIds`
* 🌿 Generated with Fern

## v2.0.0 - 2026-05-14
### Breaking Changes
* **`EarnedRewardAttributes`** — struct and all associated getter/setter methods have been removed; migrate by replacing any usage with `RewardNotificationAttributes`.
* **`EarnedRewardApprovedData.Attributes`** — field type changed from `*EarnedRewardAttributes` to `*RewardNotificationAttributes`; update all call sites to use `RewardNotificationAttributes`.
### Added
* **`RewardNotificationAttributes.TransactionId`**, **`TransactionAmountInCents`**, and **`TransactionTimestamp`** — new fields (with corresponding getters and setters) exposing originating transaction details on reward notification attributes.
* **`EarnedRewardSettledAttributes.TransactionId`** and **`TransactionAmountInCents`** — new fields providing transaction ID and amount in cents for settled reward events.
* **`ValidTransactionAttributes.TransactionId`**, **`TransactionAmountInCents`**, and **`TransactionTimestamp`** — new fields providing originating transaction details for valid transaction notification attributes.

## v1.1.0 - 2026-05-12
### Added
* **`LocationPartnerId`** — new struct representing a third-party partner ID (e.g. a Google place ID) associated with a location.
* **`LocationPartnerIdType`** — new string enum type with the `LocationPartnerIdTypeGoogle` constant and a `NewLocationPartnerIdTypeFromString` constructor.
* **`LocationAttributes.PartnerIds`** — new optional field (`[]*LocationPartnerId`) exposing partner IDs for LOCAL locations, accessible via `GetPartnerIds` and `SetPartnerIds`.

## v1.0.1 - 2026-05-07
* fix: correct required scope in CreateBulkTransactionsUploadUrl doc
* Update the documented required OAuth scope for the
* `CreateBulkTransactionsUploadUrl` method from `transaction:write` to
* `files:write`, reflecting the actual permission required by the API.
* Key changes:
* Fix godoc comment on `CreateBulkTransactionsUploadUrl` to reference
* the correct required scope (`files:write` instead of `transaction:write`)
* 🌿 Generated with Fern

## 1.0.0 - 2026-05-05
* Initial release of the Go SDK.
* Provides core client functionality, authentication support, and documented usage examples to help you get started quickly.
