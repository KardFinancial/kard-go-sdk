# Reference
## Auth
<details><summary><code>client.Auth.GetToken(request) -> *kard.TokenResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &kard.GetTokenRequest{
        ClientId: "client_id",
        ClientSecret: "client_secret",
    }
client.Auth.GetToken(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**kardTargetIssuer:** `*string` — (Beta) Target issuer ID for partners managing multiple issuers on the Kard platform. When set, the auth token will be scoped to this specific issuer. Required if you manage more than one issuer; omit if you operate a single issuer integration.
    
</dd>
</dl>

<dl>
<dd>

**clientId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**clientSecret:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Files
<details><summary><code>client.Files.GetMetadata(OrganizationId) -> *kard.GetFilesMetadataResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves metadata for files associated with a specific issuer/organization.
This endpoint supports pagination and sorting options to efficiently navigate
through potentially large sets of file metadata.
<b>Required scopes:</b> `files.read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &kard.GetFilesMetadataRequest{
        PageSize: kard.Int(
            5,
        ),
        FilterDateFrom: kard.String(
            "2026-08-01T00:00:00Z",
        ),
        FilterDateTo: kard.String(
            "2026-08-31T23:59:59Z",
        ),
        FilterFileType: kard.FileTypePayoutReconciliationFile.Ptr(),
        Sort: []*kard.FilesMetadataSortOptions{
            kard.FilesMetadataSortOptionsSentDateDesc.Ptr(),
        },
    }
client.Files.GetMetadata(
        context.TODO(),
        "organization-123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**filterDateFrom:** `*string` — Start of the range, applied to the file's original send date (`sentAt`), which a regenerated file keeps (format ISO8601). If not provided, defaults to current date minus 1 month.
    
</dd>
</dl>

<dl>
<dd>

**filterDateTo:** `*string` — End of the range, applied to the file's original send date (`sentAt`), which a regenerated file keeps (format ISO8601). If not provided, defaults to current date.
    
</dd>
</dl>

<dl>
<dd>

**filterFileType:** `*kard.FileType` — File type to return. `payoutReconciliationFile` and its deprecated alias `monthlyReconciliationFile` return the same files; `type` on each record echoes the name used in the filter.
    
</dd>
</dl>

<dl>
<dd>

**pageSize:** `*int` — Number of items per page. Defaults to 10 if not specified and maximum value allowed 100 items per page.
    
</dd>
</dl>

<dl>
<dd>

**pageAfter:** `*string` — Cursor for forward pagination (next page).
    
</dd>
</dl>

<dl>
<dd>

**pageBefore:** `*string` — Cursor for backward pagination (previous page).
    
</dd>
</dl>

<dl>
<dd>

**sort:** `*kard.FilesMetadataSortOptions` — If provided, response will be sorted by the specified fields. Defaults to descending sentDate, equivalent to "-sentDate"
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organizations
<details><summary><code>client.Organizations.Get() -> *kard.ExternalOrganizationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve organization details for the authenticated issuer
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organizations.Get(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ping
<details><summary><code>client.Ping.Ping() -> *kard.PingResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to verify network connectivity and service availability.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Ping.Ping(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Transactions
<details><summary><code>client.Transactions.Create(OrganizationId, request) -> *kard.TransactionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to send all transactions made by all your enrolled users in your rewards program. The request body will depend on the transaction type.<br/>
Please use the correct type when calling the endpoint:
- `transaction`: These incoming transactions will be processed and matched by the Kard system. Learn more about the [Transaction CLO Matching](https://github.com/kard-financial/kard-postman#c-transaction-clo-matching) flow here.
- `coreTransaction`: For transactions from core banking systems with limited card-level data.<br/>

<b>Required scopes:</b> `transaction:write`<br/>
<b>Note:</b> `Maximum of 500 transactions can be created per request`.<br/>
<b>Partial acceptance:</b> when ingestion is over capacity, the transactions that could not be queued come back as `429` items in a `207` response, and the rest of the batch is queued. Send only those again, with the same `id`, after the `Retry-After` header. If none of the batch could be queued, the whole response is a `429` that lists each transaction. See [Rate Limits](/2024-10-01/api/integration-guides/rate-limits#partially-accepted-batches).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &kard.TransactionsRequestBody{
        Data: []*kard.Transactions{
            &kard.Transactions{
                Transaction: &kard.TransactionsRequest{
                    Id: "309rjfoincor3icno3rind093cdow3jciwjdwcm",
                    Attributes: &kard.TransactionsAttributes{
                        UserId: "6FHt5b6Fnp0qdomMEy5AN6PXcSJIeX69",
                        Status: kard.TransactionStatusApproved,
                        Amount: 1000,
                        Subtotal: kard.Int(
                            800,
                        ),
                        Currency: "USD",
                        Direction: kard.DirectionTypeDebit,
                        Classification: kard.TransactionClassificationPurchase.Ptr(),
                        PaymentType: kard.TransactionPaymentTypeCard,
                        Description: "ADVANCEAUTO",
                        Description2: kard.String(
                            "ADVANCEAUTO",
                        ),
                        Mcc: kard.String(
                            "1234",
                        ),
                        CardBin: "123456",
                        CardLastFour: "4321",
                        AuthorizationDate: kard.Time(
                            kard.MustParseDateTime(
                                "2021-07-02T17:47:06Z",
                            ),
                        ),
                        Merchant: &kard.Merchant{
                            Id: kard.String(
                                "12345678901234567",
                            ),
                            Name: "ADVANCEAUTO",
                            AddrStreet: kard.String(
                                "125 Main St",
                            ),
                            AddrCity: kard.String(
                                "Philadelphia",
                            ),
                            AddrState: kard.StatesPa.Ptr(),
                            AddrZipcode: kard.String(
                                "19147",
                            ),
                            AddrCountry: kard.String(
                                "United States",
                            ),
                            Latitude: kard.String(
                                "37.9419429",
                            ),
                            Longitude: kard.String(
                                "-73.1446869",
                            ),
                            StoreId: kard.String(
                                "12345",
                            ),
                        },
                        AuthorizationCode: kard.String(
                            "123456",
                        ),
                        RetrievalReferenceNumber: kard.String(
                            "100804333919",
                        ),
                        AcquirerReferenceNumber: kard.String(
                            "1234567890123456789012345678",
                        ),
                        SystemTraceAuditNumber: kard.String(
                            "333828",
                        ),
                        TransactionId: "2467de37-cbdc-416d-a359-75de87bfffb0",
                        CardProductId: kard.String(
                            "1234567890123456789012345678",
                        ),
                        ProcessorMids: &kard.ProcessorMid{
                            Visa: &kard.VisaMid{
                                Mids: &kard.VisaMidDetails{
                                    Vmid: "12345678901",
                                    Vsid: "12345678",
                                },
                            },
                        },
                    },
                },
            },
        },
    }
client.Transactions.Create(
        context.TODO(),
        "organization-123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `[]*kard.Transactions` 

Discriminated union representing the request body for submitting a transaction.
Use `type` to distinguish between the two:
- `transaction`: For transactions requiring processing and matching by the Kard system.
- `coreTransaction`: For transactions from core banking systems with limited card-level data.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Transactions.CreateFraudMarkers(OrganizationId, request) -> *kard.FraudulentTransactionObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to flag a submitted transaction as fraudulent. This will prevent it from being rewarded.<br/>

<b>Required scopes:</b>&nbsp;&nbsp;`transaction:write`<br/>
<b>Note:</b> `Maximum of 500 fraudulent transactions can be created per request`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &kard.FraudulentTransactionRequestBody{
        Data: []*kard.FraudulentTransactionData{
            &kard.FraudulentTransactionData{
                Id: "myTxnId12345",
                Type: "fraudulentTransaction",
                Attributes: &kard.FraudulentTransactionAttributes{
                    UserId: "userId123",
                },
            },
        },
    }
client.Transactions.CreateFraudMarkers(
        context.TODO(),
        "organization-123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `[]*kard.FraudulentTransactionData` — List of fraudulent transactions to report
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Transactions.CreateAudits(OrganizationId, UserId, request) -> *kard.CreateAuditResponseBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to request that a particular transaction be audited further by the Kard system, in the event of a missing cashback claim, incorrect cashback amount claim or other mis-match claims.<br/>
<b>Required scopes:</b> `audit:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &kard.CreateAuditRequestBody{
        Data: []*kard.CreateAuditRequestDataUnion{
            &kard.CreateAuditRequestDataUnion{
                Audit: &kard.AuditRequestData{
                    Attributes: &kard.AuditAttributes{
                        AuditCode: 8001,
                        MerchantName: "Caribbean Goodness",
                        AuditDescription: "duplicate transaction",
                        TransactionId: "issuerTransaction123",
                    },
                },
            },
        },
    }
client.Transactions.CreateAudits(
        context.TODO(),
        "organization-123",
        "user-123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `string` — The ID of the user as defined on the issuers system
    
</dd>
</dl>

<dl>
<dd>

**data:** `[]*kard.CreateAuditRequestDataUnion` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Transactions.CreateBulkTransactionsUploadUrl(OrganizationId, request) -> *kard.CreateFileUploadUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generates up to 10 presigned PUT URLs for uploading JSONL transaction files (up to 5GB each) directly
to storage. Each URL is valid for 15 minutes. Use the returned URL to upload the file via an HTTP PUT request with the
binary file content as the body. If a URL expires before the upload completes, you must request a new one.
Files can be uploaded as plain JSONL or as a gzip-compressed file.
Supports both `incomingTransactionsFile` for daily transaction ingestion and `historicalTransactionsFile` for historical transaction ingestion. See the [Historical Transaction Uploads](/2024-10-01/api/integration-guides/historical-transaction-uploads) integration guide for details on the historical flow.
<b>Required scopes:</b> `files:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &kard.CreateFileUploadRequestBody{
        Data: []*kard.CreateFileUploadData{
            &kard.CreateFileUploadData{
                Type: kard.FileUploadTypeIncomingTransactionsFile,
                Attributes: &kard.CreateFileUploadAttributes{
                    Filename: "transaction_12345.jsonl",
                },
            },
            &kard.CreateFileUploadData{
                Type: kard.FileUploadTypeIncomingTransactionsFile,
                Attributes: &kard.CreateFileUploadAttributes{
                    Filename: "transaction_67890.jsonl",
                },
            },
        },
    }
client.Transactions.CreateBulkTransactionsUploadUrl(
        context.TODO(),
        "organization-123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `[]*kard.CreateFileUploadData` — List of file upload requests (1–10 items per request).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Transactions.GetEarnedRewards(OrganizationId, UserId) -> *kard.GetEarnedRewardsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve rewarded transaction history for a specific user. By default this returns only SETTLED transactions within the last 12 months regardless of payment status. Pass `filter[range]` to narrow the window to the last 6 months (`6M`), last 3 months (`3M`), or year to date (`YTD`). Pass `filter[paidInFullOnly]=true` to restrict the response to matched transactions that have been paid in full to the issuer (`paidToIssuer` is `PAID_IN_FULL`).
<br/>
<b>Required scopes:</b> `transaction:read`
<br/>
<b>Query Limit:</b> Maximum of 12 months of transaction data can be queried.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &kard.GetEarnedRewardsRequest{
        PageSize: kard.Int(
            10,
        ),
        FilterStatus: kard.RewardedTransactionStatusApproved.Ptr(),
        Include: kard.String(
            "merchant,offer.category",
        ),
    }
client.Transactions.GetEarnedRewards(
        context.TODO(),
        "org-123",
        "user-456",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `string` — The ID of the user as defined on the issuers system
    
</dd>
</dl>

<dl>
<dd>

**pageAfter:** `*string` — Cursor for next page (base64-encoded timestamp + transaction ID)
    
</dd>
</dl>

<dl>
<dd>

**pageBefore:** `*string` — Cursor for previous page (base64-encoded timestamp + transaction ID)
    
</dd>
</dl>

<dl>
<dd>

**pageSize:** `*int` — Number of results per page
    
</dd>
</dl>

<dl>
<dd>

**filterStatus:** `*kard.RewardedTransactionStatus` — Filter by transaction status. Supported values are `APPROVED` and `SETTLED`. Defaults to `SETTLED` when omitted. When `APPROVED` is specified, only approved transactions that do not yet have a corresponding settled transaction are returned.
    
</dd>
</dl>

<dl>
<dd>

**filterPaidInFullOnly:** `*bool` — When `true`, only return transactions that have been paid in full to the issuer (`paidToIssuer` is `PAID_IN_FULL`). By default (`false`), any matched transaction is returned regardless of payment status. This also controls whether unpaid transactions contribute to `lifetimeRewardsInCents`. Has no effect on `APPROVED` transactions, which are always returned when requested.
    
</dd>
</dl>

<dl>
<dd>

**filterRange:** `*kard.EarnedRewardsRange` — Time window for the returned transactions, ending now. Supported values are `12M`, `6M`, `3M`, and `YTD` (since January 1 of the current year). Defaults to `12M` when omitted. Also scopes `lifetimeRewardsInCents`, so the meta total always matches the returned rows.
    
</dd>
</dl>

<dl>
<dd>

**include:** `*string` — Comma-separated list of related resources to include in the response. Supported values are `merchant`, `offer` and `offer.category`. `offer.category` is a relationship path: it includes each offer's category, and the offers themselves, which then link to their category under `relationships`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users
<details><summary><code>client.Users.Create(OrganizationId, request) -> *kard.CreateUsersObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to enroll a specified user into your rewards program.<br/>

<b>Required scopes:</b>&nbsp;&nbsp;`user:write`<br/>
<b>Note:</b> `Maximum of 100 users can be created per request`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &kard.CreateUsersObject{
        Data: []*kard.UserRequestDataUnion{
            &kard.UserRequestDataUnion{
                User: &kard.UserRequestData{
                    Id: "1234567890",
                    Attributes: &kard.UserRequestAttributes{
                        EnrolledRewards: []kard.EnrolledRewardsType{
                            kard.EnrolledRewardsTypeCardlinked,
                        },
                        Email: kard.String(
                            "user@example.com",
                        ),
                        HashedEmail: kard.String(
                            "a94a8fe5ccb19ba61c4c0873d391e987982fbbd3e2d8a5b76e45a1d4c4e2e3a1",
                        ),
                        BirthYear: kard.String(
                            "1990",
                        ),
                        HistoricalTransactionsSent: kard.Bool(
                            true,
                        ),
                        PhoneNumbers: []*kard.PhoneNumber{
                            &kard.PhoneNumber{
                                Number: "+14155552671",
                                Type: kard.PhoneNumberTypeMobile.Ptr(),
                            },
                            &kard.PhoneNumber{
                                Number: "+12125550188",
                                Type: kard.PhoneNumberTypeHome.Ptr(),
                            },
                        },
                        PostalCodes: []*kard.PostalCode{
                            &kard.PostalCode{
                                Code: "11238",
                                Type: kard.PostalCodeTypePhysical.Ptr(),
                            },
                            &kard.PostalCode{
                                Code: "10028",
                                Type: kard.PostalCodeTypeBilling.Ptr(),
                            },
                        },
                        FederatedUserId: kard.String(
                            "9876543210",
                        ),
                    },
                },
            },
        },
    }
client.Users.Create(
        context.TODO(),
        "organization-123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `*kard.CreateUsersObject` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Users.Get(OrganizationId, UserId) -> *kard.UserResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to fetch the details on a specified user.<br/>
<br/>
<b>Required scopes:</b>&nbsp;&nbsp;`user:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Users.Get(
        context.TODO(),
        "organization-123",
        "user-123",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `kard.UserId` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Users.Update(OrganizationId, UserId, request) -> *kard.UserResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to update the details on a specified user.<br/>

<b>Required scopes:</b> `user:update`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &kard.UpdateUserObject{
        Data: &kard.UpdateUserRequestDataUnion{
            User: &kard.UpdateUserRequestData{
                Id: "1234567890",
                Attributes: &kard.UpdateUserRequestAttributes{
                    EnrolledRewards: []kard.EnrolledRewardsType{
                        kard.EnrolledRewardsTypeCardlinked,
                    },
                    Email: kard.String(
                        "user@example.com",
                    ),
                    HashedEmail: kard.String(
                        "a94a8fe5ccb19ba61c4c0873d391e987982fbbd3e2d8a5b76e45a1d4c4e2e3a1",
                    ),
                    BirthYear: kard.String(
                        "1990",
                    ),
                    PhoneNumbers: []*kard.PhoneNumber{
                        &kard.PhoneNumber{
                            Number: "+14155552671",
                            Type: kard.PhoneNumberTypeMobile.Ptr(),
                        },
                        &kard.PhoneNumber{
                            Number: "+12125550188",
                            Type: kard.PhoneNumberTypeHome.Ptr(),
                        },
                    },
                    PostalCodes: []*kard.PostalCode{
                        &kard.PostalCode{
                            Code: "11238",
                            Type: kard.PostalCodeTypePhysical.Ptr(),
                        },
                        &kard.PostalCode{
                            Code: "10028",
                            Type: kard.PostalCodeTypeBilling.Ptr(),
                        },
                    },
                    FederatedUserId: kard.String(
                        "9876543210",
                    ),
                },
            },
        },
    }
client.Users.Update(
        context.TODO(),
        "organization-123",
        "user-123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `kard.UserId` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `*kard.UpdateUserRequestDataUnion` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Users.Delete(OrganizationId, UserId) -> *kard.DeleteUserResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to delete a specified enrolled user from the rewards program and Kard's system. Users can be re-enrolled into rewards by calling the [Create User](/2024-10-01/api/users/create) endpoint using the same `id` from before.<br/>

<b>Required scopes:</b> `user:delete`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Users.Delete(
        context.TODO(),
        "organization-123",
        "user-123",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `kard.UserId` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Issuers Attributions
<details><summary><code>client.Issuers.Attributions.ListAttributions(OrganizationId) -> *issuers.ListAttributionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the attribution events Kard stores for transaction matching, newest `eventDate` first.
These are the activations and impressions that count toward matching, plus every activate and boost
sent through the CTA endpoints. It is not a log of every impression, view or click.

`filter[startDate]` and `filter[endDate]` are required when `filter[userId]` is not provided, with a window of 31 days at most.

<b>Required scopes:</b> `rewards/attributions.read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &issuers.ListAttributionsRequest{
        FilterUserId: kard.String(
            "user-123",
        ),
        FilterType: issuers.AttributionTypeOfferAttribution.Ptr(),
        FilterEntityId: kard.String(
            "offer-456",
        ),
        FilterEventCode: []*users.EventCode{
            users.EventCodeActivate.Ptr(),
        },
    }
client.Issuers.Attributions.ListAttributions(
        context.TODO(),
        "organization-123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**filterUserId:** `*kard.UserId` — Return events for this user only
    
</dd>
</dl>

<dl>
<dd>

**filterType:** `*issuers.AttributionType` — Return events of this attribution type only
    
</dd>
</dl>

<dl>
<dd>

**filterEntityId:** `*string` — The offer, notification or slot ID, depending on `filter[type]`. To look up an offer, use it with `filter[type]=offerAttribution`.
    
</dd>
</dl>

<dl>
<dd>

**filterEventCode:** `*users.EventCode` — Return events with any of these event codes
    
</dd>
</dl>

<dl>
<dd>

**filterMedium:** `*issuers.AttributionMedium` — Return events with any of these mediums
    
</dd>
</dl>

<dl>
<dd>

**filterRank:** `*int` — Match `state.rank`, the offer's position in the list when the event happened. Only events recorded after this endpoint launched carry `state`.
    
</dd>
</dl>

<dl>
<dd>

**filterPlacementId:** `*string` — Match `state.placementId`. Only events recorded after this endpoint launched carry `state`.
    
</dd>
</dl>

<dl>
<dd>

**filterStartDate:** `*time.Time` — Return events with `eventDate` at or after this time (ISO 8601, inclusive)
    
</dd>
</dl>

<dl>
<dd>

**filterEndDate:** `*time.Time` — Return events with `eventDate` before this time (ISO 8601, exclusive)
    
</dd>
</dl>

<dl>
<dd>

**pageAfter:** `*string` — Cursor for forward pagination (next page), taken from `links.next`.
    
</dd>
</dl>

<dl>
<dd>

**pageBefore:** `*string` — Cursor for backward pagination (previous page), taken from `links.prev`.
    
</dd>
</dl>

<dl>
<dd>

**pageSize:** `*int` — Number of items per page. Defaults to 10 if not specified and maximum value allowed 100 items per page.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Notifications Subscriptions
<details><summary><code>client.Notifications.Subscriptions.Get(OrganizationId) -> *notifications.SubscriptionsResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to fetch the subscriptions of the provided issuer.<br/>
<b>Required scopes:</b> `notifications:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &notifications.GetSubscriptionsRequest{}
client.Notifications.Subscriptions.Get(
        context.TODO(),
        "organization-123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**filterEventName:** `*kard.NotificationType` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Notifications.Subscriptions.Create(OrganizationId, request) -> *notifications.CreateSubscriptionsResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to subscribe to notification events.<br/>
<b>Required scopes:</b> `notifications:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &notifications.SubscriptionRequestBody{
        Data: []*notifications.SubscriptionRequestUnion{
            &notifications.SubscriptionRequestUnion{
                Subscription: &notifications.SubscriptionRequest{
                    Attributes: &notifications.SubscriptionRequestAttributes{
                        EventName: kard.NotificationTypeEarnedRewardApproved,
                        WebhookUrl: "https://webhookUrl.com/post",
                        Enabled: true,
                    },
                },
            },
        },
    }
client.Notifications.Subscriptions.Create(
        context.TODO(),
        "organization-123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `[]*notifications.SubscriptionRequestUnion` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Notifications.Subscriptions.Update(OrganizationId, SubscriptionId, request) -> *notifications.UpdateSubscriptionsResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to update existing notification subscriptions.<br/>
<b>Required scopes:</b> `notifications:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &notifications.UpdateSubscriptionRequestBody{
        Data: &notifications.UpdateSubscriptionRequestUnion{
            Subscription: &notifications.UpdateSubscriptionRequest{
                Attributes: &notifications.UpdateSubscriptionRequestAttributes{
                    EventName: kard.NotificationTypeEarnedRewardApproved.Ptr(),
                    WebhookUrl: kard.String(
                        "https://webhookUrl.com/post",
                    ),
                    Enabled: kard.Bool(
                        true,
                    ),
                },
            },
        },
    }
client.Notifications.Subscriptions.Update(
        context.TODO(),
        "organization-123",
        "subscription-123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**subscriptionId:** `kard.SubscriptionId` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `*notifications.UpdateSubscriptionRequestUnion` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organizations Children
<details><summary><code>client.Organizations.Children.List(OrganizationId) -> *organizations.ChildOrganizationListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List child organizations belonging to the authenticated issuer
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &organizations.ListChildrenRequest{}
client.Organizations.Children.List(
        context.TODO(),
        "organizationId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `string` — Unique identifier of the parent organization
    
</dd>
</dl>

<dl>
<dd>

**pageAfter:** `*string` — Cursor value for the next page of results
    
</dd>
</dl>

<dl>
<dd>

**pageSize:** `*int` — Maximum number of records to return [1 - 200] (default = 200)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.Children.Create(OrganizationId, request) -> *organizations.ChildOrganizationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a child organization by cloning the parent and overriding specified fields. An 8-digit numeric ID is generated automatically. The name is required, must contain at least two letters or numbers, and may contain only letters, numbers, and spaces.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &organizations.CreateChildRequestBody{
        Data: &organizations.CreateChildRequestData{
            Attributes: &organizations.CreateChildAttributes{
                Name: "name",
            },
        },
    }
client.Organizations.Children.Create(
        context.TODO(),
        "organizationId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `string` — Unique identifier of the parent organization
    
</dd>
</dl>

<dl>
<dd>

**data:** `*organizations.CreateChildRequestData` — Child organization data for creation
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.Children.Get(OrganizationId, ChildId) -> *organizations.ChildOrganizationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a specific child organization
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organizations.Children.Get(
        context.TODO(),
        "organizationId",
        "childId",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `string` — Unique identifier of the parent organization
    
</dd>
</dl>

<dl>
<dd>

**childId:** `string` — Unique identifier of the child organization
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.Children.Delete(OrganizationId, ChildId) -> *kard.DeleteResourceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a child organization
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organizations.Children.Delete(
        context.TODO(),
        "organizationId",
        "childId",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `string` — Unique identifier of the parent organization
    
</dd>
</dl>

<dl>
<dd>

**childId:** `string` — Unique identifier of the child organization
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.Children.Update(OrganizationId, ChildId, request) -> *organizations.ChildOrganizationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a child organization. Only the name can be changed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &organizations.UpdateChildRequestBody{
        Data: &organizations.UpdateChildRequestData{
            Attributes: &organizations.UpdateChildAttributes{},
        },
    }
client.Organizations.Children.Update(
        context.TODO(),
        "organizationId",
        "childId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `string` — Unique identifier of the parent organization
    
</dd>
</dl>

<dl>
<dd>

**childId:** `string` — Unique identifier of the child organization
    
</dd>
</dl>

<dl>
<dd>

**data:** `*organizations.UpdateChildRequestData` — Child organization data for update
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organizations ContentStrategies
<details><summary><code>client.Organizations.ContentStrategies.List(OrganizationId) -> *organizations.ContentStrategyListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List content strategies belonging to the authenticated organization
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &organizations.ListContentStrategiesRequest{}
client.Organizations.ContentStrategies.List(
        context.TODO(),
        "organizationId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `string` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**filterName:** `*string` — Filter by exact content strategy name (unique within an organization)
    
</dd>
</dl>

<dl>
<dd>

**pageAfter:** `*string` — Cursor value for the next page of results
    
</dd>
</dl>

<dl>
<dd>

**pageSize:** `*int` — Maximum number of records to return [1 - 200] (default = 200)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.ContentStrategies.Create(OrganizationId, request) -> *organizations.ContentStrategyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a content strategy for the organization. The strategy name must be unique within the organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &organizations.CreateContentStrategyRequestBody{
        Data: &organizations.CreateContentStrategyRequestData{
            Attributes: &organizations.CreateContentStrategyAttributes{
                Name: "Featured Travel",
                Sort: organizations.ContentStrategySortHighestCashback.Ptr(),
                Filters: &organizations.ContentStrategyFilters{
                    Merchants: []string{
                        "merchant-123",
                    },
                    OfferFeatures: []organizations.OfferFeatures{
                        organizations.OfferFeaturesInteractive,
                    },
                },
                Categories: []kard.CategoryOption{
                    kard.CategoryOptionTravel,
                },
                CategoryExclusions: []kard.CategoryOption{
                    kard.CategoryOptionGas,
                },
                MerchantExclusions: []string{
                    "merchant-abc",
                },
            },
        },
    }
client.Organizations.ContentStrategies.Create(
        context.TODO(),
        "org-123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `string` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**data:** `*organizations.CreateContentStrategyRequestData` — Content strategy data for creation
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.ContentStrategies.Get(OrganizationId, ContentStrategyId) -> *organizations.ContentStrategyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a specific content strategy
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organizations.ContentStrategies.Get(
        context.TODO(),
        "organizationId",
        "contentStrategyId",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `string` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**contentStrategyId:** `string` — Unique identifier of the content strategy (UUID v7)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.ContentStrategies.Update(OrganizationId, ContentStrategyId, request) -> *organizations.ContentStrategyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replace a content strategy. All fields must be provided; any omitted attribute is treated as cleared.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &organizations.UpdateContentStrategyRequestBody{
        Data: &organizations.UpdateContentStrategyRequestData{
            Attributes: &organizations.UpdateContentStrategyAttributes{
                Name: "name",
                Filters: &organizations.ContentStrategyFilters{},
                Categories: []kard.CategoryOption{
                    kard.CategoryOptionArtsEntertainment,
                },
                CategoryExclusions: []kard.CategoryOption{
                    kard.CategoryOptionArtsEntertainment,
                },
                MerchantExclusions: []string{
                    "merchantExclusions",
                },
            },
        },
    }
client.Organizations.ContentStrategies.Update(
        context.TODO(),
        "organizationId",
        "contentStrategyId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `string` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**contentStrategyId:** `string` — Unique identifier of the content strategy (UUID v7)
    
</dd>
</dl>

<dl>
<dd>

**data:** `*organizations.UpdateContentStrategyRequestData` — Content strategy data for update
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.ContentStrategies.Delete(OrganizationId, ContentStrategyId) -> *kard.DeleteResourceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a content strategy. Returns 409 if the strategy is still referenced by another resource.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organizations.ContentStrategies.Delete(
        context.TODO(),
        "organizationId",
        "contentStrategyId",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `string` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**contentStrategyId:** `string` — Unique identifier of the content strategy (UUID v7)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organizations Placements
<details><summary><code>client.Organizations.Placements.List(OrganizationId) -> *organizations.PlacementListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List placements belonging to the authenticated organization
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &organizations.ListPlacementsRequest{}
client.Organizations.Placements.List(
        context.TODO(),
        "organizationId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `string` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**filterType:** `*organizations.PlacementTypeFilter` — Filter by placement type (placement, placementPushNotification, placementEmail, placementBatchActivation, or placementGroup)
    
</dd>
</dl>

<dl>
<dd>

**filterName:** `*string` — Filter by exact placement name (unique within an organization per type)
    
</dd>
</dl>

<dl>
<dd>

**filterContentStrategyId:** `*string` — Filter by the ID of the content strategy linked to the placement
    
</dd>
</dl>

<dl>
<dd>

**include:** `*string` — CSV list of related resources to embed in the `included` array. Supported paths: `contentStrategy` (the direct content strategy of a non-batch placement), `slots` (the slot resources of a batch-activation or group placement), `slots.placement` (and the placement each slot references), and `slots.placement.contentStrategy` (and the content strategy of each referenced placement). Dotted paths implicitly include all intermediate resources.
    
</dd>
</dl>

<dl>
<dd>

**pageAfter:** `*string` — Cursor value for the next page of results
    
</dd>
</dl>

<dl>
<dd>

**pageSize:** `*int` — Maximum number of records to return [1 - 200] (default = 200)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.Placements.Create(OrganizationId, request) -> *organizations.PlacementFormatUnion</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a placement for the organization. Use type "placement" for standard placements (requires name and availableSlots), "placementPushNotification" for push-notification placements (requires name and cadence; availableSlots is automatically set to 1), "placementEmail" for email placements (requires name, cadence, and availableSlots), "placementBatchActivation" for batch-activation placements (requires name, refreshInterval, and slots), or "placementGroup" for group placements (requires name and slots).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &organizations.CreatePlacementRequestBody{
        Data: &organizations.CreatePlacementDataUnion{
            Placement: &organizations.CreateStandardPlacementData{
                Attributes: &organizations.CreateStandardAttributes{
                    Name: "Homepage Banner",
                    AvailableSlots: 5,
                },
            },
        },
    }
client.Organizations.Placements.Create(
        context.TODO(),
        "org-123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `string` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**data:** `*organizations.CreatePlacementDataUnion` — Placement data for creation
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.Placements.Get(OrganizationId, PlacementId) -> *organizations.PlacementResource</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a specific placement
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &organizations.GetPlacementRequest{}
client.Organizations.Placements.Get(
        context.TODO(),
        "organizationId",
        "placementId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `string` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**placementId:** `string` — Unique identifier of the placement (UUID v7)
    
</dd>
</dl>

<dl>
<dd>

**include:** `*string` — CSV list of related resources to embed in the `included` array. Supported paths: `contentStrategy` (the direct content strategy of a non-batch placement), `slots` (the slot resources of a batch-activation or group placement), `slots.placement` (and the placement each slot references), and `slots.placement.contentStrategy` (and the content strategy of each referenced placement). Dotted paths implicitly include all intermediate resources.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.Placements.Update(OrganizationId, PlacementId, request) -> *organizations.PlacementFormatUnion</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replace a placement. All fields must be provided. Use type "placement", "placementPushNotification", "placementEmail", "placementBatchActivation", or "placementGroup" to set the placement kind. If the type is "placementPushNotification", availableSlots is automatically set to 1.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &organizations.UpdatePlacementRequestBody{
        Data: &organizations.UpdatePlacementDataUnion{
            Placement: &organizations.UpdateStandardPlacementData{
                Attributes: &organizations.UpdateStandardAttributes{
                    Name: "name",
                    AvailableSlots: 1,
                },
            },
        },
    }
client.Organizations.Placements.Update(
        context.TODO(),
        "organizationId",
        "placementId",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `string` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**placementId:** `string` — Unique identifier of the placement (UUID v7)
    
</dd>
</dl>

<dl>
<dd>

**data:** `*organizations.UpdatePlacementDataUnion` — Placement data for update
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.Placements.Delete(OrganizationId, PlacementId) -> *kard.DeleteResourceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a placement
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organizations.Placements.Delete(
        context.TODO(),
        "organizationId",
        "placementId",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `string` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**placementId:** `string` — Unique identifier of the placement (UUID v7)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.Placements.CreateOnDemand(OrganizationId, request) -> *organizations.OnDemandPlacementResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fire a one-off ad-hoc push or email notification batch for the organization without a persistent placement. Pin the audience with exactly one of `placementId` or `offerIds` (supplying both or neither is rejected). Rate limited to once per 24 hours per issuer: a request inside the window returns 429 with a `Retry-After` header indicating how many seconds to wait. On success the workflow is triggered and a 202 is returned with the recorded request id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &organizations.CreateOnDemandPlacementRequestBody{
        Data: &organizations.CreateOnDemandPlacementData{
            Type: "placementOnDemand",
            Attributes: &organizations.CreateOnDemandPlacementAttributes{
                Medium: organizations.OnDemandMediumPush,
                PlacementId: kard.String(
                    "01961e5a-b74c-7d42-8456-d3a1f2c90e71",
                ),
            },
        },
    }
client.Organizations.Placements.CreateOnDemand(
        context.TODO(),
        "org-123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `string` — Unique identifier of the organization
    
</dd>
</dl>

<dl>
<dd>

**data:** `*organizations.CreateOnDemandPlacementData` — On-demand placement fire parameters
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users Attributions
<details><summary><code>client.Users.Attributions.Create(OrganizationId, UserId, request) -> *users.CreateAttributionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Call this endpoint to send attribution events made by a single enrolled user for processing. A maximum of 100 events can be included in a single request.

<b>Required scopes:</b> `attributions:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &users.CreateAttributionRequestObject{
        Data: []*users.CreateAttributionRequestUnion{
            &users.CreateAttributionRequestUnion{
                OfferAttribution: &users.OfferAttributionRequest{
                    Attributes: &users.OfferAttributionAttributes{
                        EntityId: "60e4ba1da31c5a22a144c075",
                        EventCode: users.EventCodeView,
                        Medium: users.OfferMediumSearch,
                        EventDate: kard.MustParseDateTime(
                            "2025-01-01T00:00:00Z",
                        ),
                    },
                },
            },
            &users.CreateAttributionRequestUnion{
                OfferAttribution: &users.OfferAttributionRequest{
                    Attributes: &users.OfferAttributionAttributes{
                        EntityId: "60e4ba1da31c5a22a144c077",
                        EventCode: users.EventCodeImpression,
                        Medium: users.OfferMediumEmail,
                        EventDate: kard.MustParseDateTime(
                            "2025-01-01T00:00:00Z",
                        ),
                    },
                },
            },
            &users.CreateAttributionRequestUnion{
                OfferAttribution: &users.OfferAttributionRequest{
                    Attributes: &users.OfferAttributionAttributes{
                        EntityId: "60e4ba1da31c5a22a144c078",
                        EventCode: users.EventCodeImpression,
                        Medium: users.OfferMediumPreLogin,
                        EventDate: kard.MustParseDateTime(
                            "2025-01-01T00:00:00Z",
                        ),
                        State: &users.AttributionState{
                            Source: kard.String(
                                "rewards-landing-page",
                            ),
                            Channel: kard.String(
                                "mobile-app",
                            ),
                        },
                    },
                },
            },
            &users.CreateAttributionRequestUnion{
                NotificationAttribution: &users.NotificationAttributionRequest{
                    Attributes: &users.NotificationAttributionAttributes{
                        EntityId: "60e4ba1da31c5a22a144c076",
                        EventCode: users.EventCodeImpression,
                        Medium: users.NotificationMediumPush,
                        EventDate: kard.MustParseDateTime(
                            "2025-01-01T00:00:00Z",
                        ),
                    },
                },
            },
        },
    }
client.Users.Attributions.Create(
        context.TODO(),
        "organization-123",
        "user-123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `kard.UserId` 
    
</dd>
</dl>

<dl>
<dd>

**data:** `[]*users.CreateAttributionRequestUnion` 

Discriminated union representing the request body for submitting attribution events.
Use `type` to distinguish between the two:
- `offerAttribution`: Events related to viewing or interacting with an offer.
- `notificationAttribution`: Events related to viewing or interacting with a notification.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Users.Attributions.Activate(OrganizationId, UserId, OfferId) -> *users.ActivateOfferResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Record when a user activates an offer. Creates an attribution event with eventCode=ACTIVATE and medium=CTA.
Optionally include the offer data by passing `include=offer`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &users.ActivateOfferRequest{}
client.Users.Attributions.Activate(
        context.TODO(),
        "organization-123",
        "user-123",
        "offer-456",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `kard.UserId` 
    
</dd>
</dl>

<dl>
<dd>

**offerId:** `string` — The unique identifier of the offer being activated
    
</dd>
</dl>

<dl>
<dd>

**supportedComponents:** `*users.ComponentType` — UI component types to include in the offer response (when include=offer).
    
</dd>
</dl>

<dl>
<dd>

**include:** `*users.ActivateOfferIncludeOption` — Related resources to include in the response. Allowed value is `offer`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Users.Attributions.Boost(OrganizationId, UserId, OfferId) -> *users.BoostOfferResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Record when a user boosts an offer. Creates an attribution event with eventCode=BOOST and medium=CTA.
Optionally include the offer data by passing `include=offer`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &users.BoostOfferRequest{}
client.Users.Attributions.Boost(
        context.TODO(),
        "organization-123",
        "user-123",
        "offer-456",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `kard.UserId` 
    
</dd>
</dl>

<dl>
<dd>

**offerId:** `string` — The unique identifier of the offer being boosted
    
</dd>
</dl>

<dl>
<dd>

**supportedComponents:** `*users.ComponentType` — UI component types to include in the offer response (when include=offer).
    
</dd>
</dl>

<dl>
<dd>

**include:** `*users.BoostOfferIncludeOption` — Related resources to include in the response. Allowed value is `offer`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Users.Attributions.ActivatePlacementSlot(OrganizationId, UserId, PlacementId, SlotId) -> *users.ActivatePlacementSlotResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Record when a user activates a batch-activation placement slot. Writes a slot-level
`placementSlotAttribution` ACTIVATE event and fans out a per-offer
`offerAttribution` ACTIVATE event for every offer resolved by the slot's content
strategy. The slot-level event id and the resolved `offerIds` are returned so the
partner can render the batch immediately without an extra round-trip to re-fetch
the placement content.

<b>Required scopes:</b> `attributions:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Users.Attributions.ActivatePlacementSlot(
        context.TODO(),
        "organization-123",
        "user-123",
        "018f8d6b-1abc-7def-9012-345678901234",
        "slot-a",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `kard.UserId` 
    
</dd>
</dl>

<dl>
<dd>

**placementId:** `string` — Unique identifier of the placement (UUID v7)
    
</dd>
</dl>

<dl>
<dd>

**slotId:** `string` — Stable identifier for the slot within the placement
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users Auth
<details><summary><code>client.Users.Auth.GetWebViewToken(OrganizationId, UserId) -> *users.WebViewTokenResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves an OAuth token for webview authentication.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Users.Auth.GetWebViewToken(
        context.TODO(),
        "organization-123",
        "user-123",
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `kard.UserId` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users Rewards
<details><summary><code>client.Users.Rewards.Offers(OrganizationId, UserId) -> *users.OffersResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve national brand offers that a specified user is eligible for. Call this endpoint to build out your
[targeted offers UX experience](/2024-10-01/api/getting-started#b-discover-a-lapsed-customer-clo). Local offers details
can be found by calling the [Get Eligible Locations](/2024-10-01/api/rewards/locations).<br/>
<b>Required scopes:</b> `rewards:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &users.GetOffersByUserRequest{
        PageSize: kard.Int(
            1,
        ),
        FilterIsTargeted: kard.Bool(
            true,
        ),
        Sort: []*users.OfferSortOptions{
            users.OfferSortOptionsStartDateDesc.Ptr(),
        },
    }
client.Users.Rewards.Offers(
        context.TODO(),
        "organization-123",
        "user-123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `kard.UserId` 
    
</dd>
</dl>

<dl>
<dd>

**pageSize:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**pageAfter:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**pageBefore:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**filterSearch:** `*string` — Case-insensitive substring search. Returns offers whose offer name or category name contains the search string.
    
</dd>
</dl>

<dl>
<dd>

**filterPurchaseChannel:** `*kard.PurchaseChannel` 
    
</dd>
</dl>

<dl>
<dd>

**filterCategory:** `*kard.CategoryOption` 
    
</dd>
</dl>

<dl>
<dd>

**filterIsTargeted:** `*bool` 
    
</dd>
</dl>

<dl>
<dd>

**filterHasInteracted:** `*bool` 

Deprecated: use `filter[canRedeem]`, which also returns offers that do not require attribution and gives display-always offers no priority. This filter keeps working.
When `true`, returns only offers the user has interacted with. First come offers that require an `ACTIVATE` attribution event and that the user has activated. Then come offers that require attribution with only an `IMPRESSION` event: viewing them through this endpoint logs that impression, so they need no prior event. When `false` or omitted, no interaction filter applies.
    
</dd>
</dl>

<dl>
<dd>

**filterCanRedeem:** `*bool` — When `true`, returns the kinds of offers `filter[hasInteracted]=true` returns, plus offers that do not require attribution, including offers that only use optional events such as `BOOST`. Offers that require an `ACTIVATE` event the user has activated come first. Unlike `filter[hasInteracted]`, display-always offers get no priority, so one can be left out when another offer takes its merchant channel slot. When both filters are `true`, `filter[hasInteracted]` applies. When `false` or omitted, no redeemability filter applies.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `*users.OfferSortOptions` — If provided, response will be sorted by the specified fields
    
</dd>
</dl>

<dl>
<dd>

**include:** `*string` — CSV list of included resources in the response (e.g "categories"). Allowed value is `categories`.
    
</dd>
</dl>

<dl>
<dd>

**supportedComponents:** `*users.ComponentType` — UI component types to include in the response.
    
</dd>
</dl>

<dl>
<dd>

**includeWebViewLinks:** `*bool` — When `true`, each `standardOffer` resource carries a `links.details` URL that opens that offer's details page in the Kard WebView, already authenticated for the user. Append `&source=EMAIL` (or another channel) to attribute the visit. The URL embeds a long-lived user token, so treat it as a credential: place it only in messages sent to that user.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Users.Rewards.PlacementContent(OrganizationId, UserId, PlacementId) -> *users.PlacementContentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the content for a placement. The placement type is resolved
server-side so callers no longer pick an endpoint by placement type.
Returns a JSON:API document whose `data` resources are self-describing
by `type`: a standard placement returns `standardOffer` resources (with
`links`, optional `included` categories, and `meta`); a batch-activation
or group placement returns `placementBatch` slot resources. Distinguish
the two by each resource's `type`. Email and push-notification
placements also return `standardOffer` resources, as a preview of a
send: up to `availableSlots` offers for email and up to one offer for push.<br/>
<b>Required scopes:</b> `rewards:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &users.GetPlacementContentRequest{
        Include: []*string{
            kard.String(
                "categories",
            ),
        },
    }
client.Users.Rewards.PlacementContent(
        context.TODO(),
        "organization-123",
        "user-123",
        "placement-homepage-banner",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `kard.UserId` 
    
</dd>
</dl>

<dl>
<dd>

**placementId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**include:** `*string` — CSV list of included resources in the response (e.g "categories"). Allowed value is `categories`. Only applies to standard placements (those returning `standardOffer` resources).
    
</dd>
</dl>

<dl>
<dd>

**supportedComponents:** `*users.ComponentType` — UI component types to include in the response.
    
</dd>
</dl>

<dl>
<dd>

**includeWebViewLinks:** `*bool` — When `true`, each `standardOffer` resource carries a `links.details` URL that opens that offer's details page in the Kard WebView, already authenticated for the user. This covers offers in `data` for standard, email, and push placements, and offers inside each `placementBatch` slot. Append `&source=EMAIL` (or another channel) to attribute the visit. The URL embeds a long-lived user token, so treat it as a credential: place it only in messages sent to that user.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Users.Rewards.Locations(OrganizationId, UserId) -> *users.LocationsResponseObject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve national and local geographic locations that a specified user has eligible in-store offers at. Use this endpoint to build
out your [map-specific UX experiences](/2024-10-01/api/getting-started#c-discover-clos-near-you-map-view).<br/>
<br/>
<b>Required scopes:</b> `rewards:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &users.GetLocationsByUserRequest{
        PageSize: kard.Int(
            1,
        ),
        FilterLatitude: kard.Float64(
            39.9419429,
        ),
        FilterLongitude: kard.Float64(
            -75.1446869,
        ),
        FilterRadius: kard.Int(
            10,
        ),
        Include: []*string{
            kard.String(
                "offers,categories",
            ),
        },
    }
client.Users.Rewards.Locations(
        context.TODO(),
        "organization-123",
        "user-123",
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `kard.OrganizationId` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `kard.UserId` 
    
</dd>
</dl>

<dl>
<dd>

**pageSize:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**pageAfter:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**pageBefore:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**filterName:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**filterCity:** `*string` — Case-insensitive substring match on the location's city. Never defines the search area; applied as an additional constraint alongside a radius search when `filter[latitude]`/`filter[longitude]`/`filter[radius]` are also provided.
    
</dd>
</dl>

<dl>
<dd>

**filterZipCode:** `*string` — Exact-match filter on the location's zip code. Never defines the search area; applied as an additional constraint alongside a radius search when `filter[latitude]`/`filter[longitude]`/`filter[radius]` are also provided.
    
</dd>
</dl>

<dl>
<dd>

**filterState:** `*kard.State` — Exact-match filter on the location's state. Never defines the search area; applied as an additional constraint alongside a radius search when `filter[latitude]`/`filter[longitude]`/`filter[radius]` are also provided.
    
</dd>
</dl>

<dl>
<dd>

**filterCategory:** `*kard.CategoryOption` 
    
</dd>
</dl>

<dl>
<dd>

**filterLongitude:** `*float64` — Longitude of the point to search around. Must be provided together with `filter[latitude]`; combine with `filter[radius]` to run a radius search.
    
</dd>
</dl>

<dl>
<dd>

**filterLatitude:** `*float64` — Latitude of the point to search around. Must be provided together with `filter[longitude]`; combine with `filter[radius]` to run a radius search.
    
</dd>
</dl>

<dl>
<dd>

**filterRadius:** `*int` — Radius in miles to search around the point given by `filter[latitude]`/`filter[longitude]` (default 10, minimum 1). Has no effect unless both latitude and longitude are also provided — it is ignored when only `filter[zipCode]`, `filter[city]`, or `filter[state]` is used, without lat/long.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `*users.LocationSortOptions` — If provided, response will be sorted by the specified fields. Defaults to newest first, equivalent to descending `createdDate`; when `filter[latitude]`/`filter[longitude]` are provided, locations are ordered by ascending distance from that point first, then newest first.
    
</dd>
</dl>

<dl>
<dd>

**include:** `*string` — CSV list of included resources in the response (e.g "offers,categories"). Allowed values are `offers` and `categories`.
    
</dd>
</dl>

<dl>
<dd>

**supportedComponents:** `*users.ComponentType` — UI component types to include in included offers.
    
</dd>
</dl>

<dl>
<dd>

**includeWebViewLinks:** `*bool` — When `true`, each included `standardOffer` resource carries a `links.details` URL that opens that offer's details page in the Kard WebView, already authenticated for the user. Requires `include=offers`. Append `&source=EMAIL` (or another channel) to attribute the visit. The URL embeds a long-lived user token, so treat it as a credential: place it only in messages sent to that user.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

