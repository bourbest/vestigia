# Canadian pay-per-use cloud providers

Resolves [#2](https://github.com/bourbest/vestigia/issues/2). Question: which providers can host Vestigia in Canada, billed per use, within **10 CAD/month before taxes** for < 500 GB?

All prices were read on **2026-11-28** from the primary sources linked below. They are in USD unless marked CA$. The AWS figures come from the AWS Price List offer file for `ca-central-1` (publication date 2026-11-27). The Azure figures come from the Azure Retail Prices API for `canadacentral`.

**Exchange rate assumption:** 1 USD = 1.40 CAD, so the budget is about **7.14 USD**. Check the current rate before you rely on the CAD totals.

## TL;DR

- **AWS `ca-central-1` is the only provider where storage, database, functions and Google sign-in all run in a Canadian region.** Projected cost: **about CA$3.40/month** with Originals in Glacier Deep Archive, or **about CA$5.30/month** with Glacier Instant Retrieval.
- **Azure Canada Central** costs about the same (about CA$3.30/month with Archive). However, Entra External ID stores identities in the "North America" geography, not in Canada.
- **Google Cloud Montréal/Toronto** comes to about CA$8.10/month, which is close to the limit. It has no free internet egress outside US regions (0.12 USD/GiB), Archive has a **365-day** minimum storage duration, and **Firebase Authentication runs only in US data centres**.
- **OVHcloud BHS, Backblaze B2 CA East and Wasabi Toronto are storage only.** They have no pay-per-use functions, database or auth. Wasabi bills a **1 TB minimum** (about CA$11.20), which is over budget by itself.

## Workload assumptions (steady state, per month)

| Item | Value |
| --- | --- |
| Originals (cold) | 450 GB |
| Sprites + Previews (standard) | 50 GB |
| New Media | 2,000 (2,000 Original PUTs + 6,000 Sprite/Preview PUTs) |
| Sprite/Preview GETs | 200,000 (most are cached on the device) |
| Egress, browsing | 20 GB |
| Egress, Original downloads | 5 GB (about 500 objects restored/read from cold storage) |
| Users | 10–20 MAU; DB and functions stay within free tiers |

The one-time bulk import is excluded. Assuming 100k Originals, it costs about 5–6 USD in PUT requests into a cold class on GCS or AWS GDA, and about 2 USD on AWS GIR.

## Comparison

| Provider / region | Cold class: price/GB-mo, min. duration, retrieval/GB | Standard: price/GB-mo | Internet egress | Functions + DB in Canada (free tier) | Google sign-in, and where auth data lives | Projected total/month |
| --- | --- | --- | --- | --- | --- | --- |
| **AWS** `ca-central-1` (`ca-west-1` also has Cognito) | Deep Archive **0.0018\***, 180 d, 0.022 (standard, ≤12 h) or 0.005 (bulk, ≤48 h). Glacier Instant Retrieval **0.005**, 90 d, 0.03. Glacier Flexible 0.00405, 90 d. | 0.025 | **First 100 GB/month free (global)**, then 0.09 | Lambda: 1M req + 400k GB-s/month. DynamoDB: 25 GB + 25 WCU/RCU, monthly. Both run in region. | Cognito user pools in `ca-central-1` and `ca-west-1`, Google as social IdP, **10,000 MAU free, no expiry** | **2.44 USD ≈ CA$3.40** (GDA) / **3.81 USD ≈ CA$5.35** (GIR) |
| **Azure** Canada Central | Archive **0.0018**, 180 d, 0.022 (+ 5.50 USD/10k reads, rehydration up to hours). Cold **0.0045**, 90 d, 0.03. Cool 0.011, 30 d, 0.01. | Hot 0.02 | **First 100 GB/month free**, then 0.087 | Functions: Consumption 1M exec + 400k GB-s; Flex 250k exec + 100k GB-s (Flex availability in Canada not verified). Cosmos DB lifetime free tier: 1000 RU/s + 25 GB (provisioned only, not serverless). | Entra External ID, 50,000 MAU free. Data goes to the **North America** geography; a Canada-only option does not exist (Go-Local covers Australia and Japan only) | **2.34 USD ≈ CA$3.30** (Archive) / **3.33 USD ≈ CA$4.65** (Cold) |
| **Google Cloud** Montréal `northamerica-northeast1` / Toronto `-northeast2` | Archive **0.0025**/GiB, **365 d**, 0.05. Coldline 0.007, 90 d, 0.02. Nearline 0.013, 30 d, 0.01. | 0.023/GiB | **0.12/GiB, with no free tier here** (Always Free applies only to us-west1, us-central1, us-east1) | Cloud Run/Functions free tier, applied as a spending discount at Tier 1 prices (Montréal and Toronto are not Tier 1). Firestore: 1 free DB, 1 GiB, 50k reads + 20k writes/day. Both run in region. | **Firebase Auth "is run only from US data centers"** | **5.79 USD ≈ CA$8.10** |
| **OVHcloud** BHS (Beauharnois) / TOR | One Zone Infrequent Access **CA$0.00584**/GiB, 30 d, CA$0.00584. Active and Cold Archive are not offered in Canada. | One Zone Standard CA$0.009636/GiB | **Free**, and API requests are free | No serverless functions. Managed databases are monthly instances (not pay-per-use). | None | **≈ CA$3.15, storage only** |
| **Backblaze B2** CA East (Toronto) | Single hot class, no minimum duration | 6.95 USD/TB (first 10 GB free) | Free up to 3× average stored data, then 0.01 | None | None | **3.41 USD ≈ CA$4.80, storage only** |
| **Wasabi** `ca-central-1` (Toronto) | Single hot class, **90-day minimum** | 7.99 USD/TB, **1 TB minimum billed** | Free (no egress or API fees) | None | None | **7.99 USD ≈ CA$11.20, storage only: over budget** |
| Cloudflare R2 | Not applicable: no Canadian location or jurisdiction (location hints are best effort only; jurisdictions are EU, US and FedRAMP) | | | | | Excluded |
| Supabase | Free projects pause after 1 week of inactivity. Pro costs from 25 USD/month. | | | | | Excluded |

\* The `ca-central-1` offer file has no SKU for the Glacier Deep Archive storage price. 0.0018 is the price of the Intelligent-Tiering *Deep Archive Access* tier in the same file, which AWS normally prices the same as GDA. Confirm it in the AWS Pricing Calculator.

### Cost breakdowns (USD/month)

**AWS `ca-central-1`, Originals in Deep Archive.**

| Item | Calculation | Cost |
| --- | --- | --- |
| Deep Archive storage | 450 × 0.0018 | 0.81 |
| Standard storage | 50 × 0.025 | 1.25 |
| Egress | 25 GB, within the 100 GB free tier | 0 |
| GDA retrieval | 5 × 0.022 | 0.11 |
| PUTs | 6k × 0.0055/1k + 2k × 0.06/1k (GDA PUT price assumed equal to the lifecycle transition price) | 0.15 |
| GETs | 200k × 0.00044/1k | 0.09 |
| Per-object metadata overhead | 40 KB per archived object, billed partly at the Standard rate | ~0.03 |
| Lambda, DynamoDB, Cognito | Within free tiers | 0 |
| **Total** | | **≈ 2.44** |

**AWS with Glacier Instant Retrieval instead.** Storage is 2.25, retrieval 0.15 and PUTs 0.04, for a total of **≈ 3.81**. GIR also bills small objects at a minimum of 128 KB each.

**Azure Canada Central, Archive.**

| Item | Calculation | Cost |
| --- | --- | --- |
| Archive storage | 450 × 0.0018 | 0.81 |
| Hot storage | 50 × 0.02 | 1.00 |
| Egress | Within the 100 GB free tier | 0 |
| Rehydration | 5 × 0.022 + 500 reads × 5.50/10k | 0.39 |
| Writes | 2k × 0.11/10k + 6k × 0.055/10k | 0.06 |
| Hot reads | 200k × 0.0044/10k | 0.09 |
| Functions, Cosmos DB | Within free tiers | 0 |
| **Total** | | **≈ 2.34** |

**Google Cloud Montréal.**

| Item | Calculation | Cost |
| --- | --- | --- |
| Archive storage | 450 × 0.0025 | 1.13 |
| Standard storage | 50 × 0.023 | 1.15 |
| Egress | 25 × 0.12 | **3.00** |
| Archive retrieval | 5 × 0.05 | 0.25 |
| Operations | Class A: 6k × 0.005/1k + 2k × 0.05/1k; Class B: 200k × 0.0004/1k + 1k × 0.05/1k | 0.26 |
| Firestore, Cloud Run | Within free quota | 0 |
| **Total** | | **≈ 5.79** |

Egress is the swing factor: each extra 10 GB of browsing adds 1.20 USD. Only AWS and Azure absorb it with 100 GB of free egress.

## Gotchas

- **Minimum storage durations conflict with the domain rules.** Contributors may remove their own Media within 24 h, and the Trash keeps Media for 30 days. An Original deleted early from a cold class is billed for the rest of its minimum duration: GCS Archive 365 d, AWS GDA and Azure Archive 180 d, AWS GIR and Azure Cold 90 d, OVH Infrequent Access 30 d.
  - Mitigation: upload Originals to Standard, then move them to cold storage with a lifecycle rule once the 24 h window and the Trash risk have passed (for example after 30 days).
  - Cost of the mitigation: about 20 GB/month held in Standard, roughly +0.50 USD.
- **Deep Archive and Azure Archive are offline storage.** Downloading an Original requires a restore: up to 12 h on GDA standard (48 h bulk), and up to hours on Azure Archive. The restored copy is billed at the Standard rate while it exists. If "browse & download Originals" (MVP) means an immediate download, use **AWS Glacier Instant Retrieval** (about CA$5.35) or **Azure Cold** (about CA$4.65) instead.
- **Retrieval fees are small at family scale.** At 5 GB/month they cost 0.11–0.25 USD. A whole-Album zip download (not yet specified) of 50 GB would cost about 1.10 USD on GDA and 2.50 USD on GCS Archive, plus 6 USD of egress on GCS.
- **Minimum billable volume.** Wasabi bills 1 TB minimum and 90 days per object. AWS GIR, S3 Standard-IA and similar classes bill each object at 128 KB minimum, which matters for tiny Sprites: keep those in Standard.
- **Free-tier fine print.**
  - GCS Always Free is limited to US regions.
  - Firestore gives exactly one free database per project.
  - Cosmos DB's free tier excludes serverless accounts and must be enabled when the account is created.
  - New AWS accounts start on a 6-month "Free plan" with credits. The always-free limits (Lambda, DynamoDB, Cognito 10k MAU) apply on the Paid plan too, so you need to upgrade to the Paid plan.
- **Where auth actually runs.** Google sign-in always involves Google's own servers. The question is where *your* identity store sits:
  - AWS: Cognito in Canada (yes).
  - Azure: Entra External ID in the North America geography (not Canada-only).
  - Google Cloud: Firebase Auth runs only in the US. Google Cloud Identity Platform's data location was not verified (its docs page returned 404) and is likely the same.
- **Single datacentre.** OVH One Zone and B2 keep data in one region and one site. That is weak for the medium-term goal of making Vestigia the primary backup of the Originals.
- **Taxes** (GST/QST/HST) are excluded, as specified.

## Recommendation shortlist

1. **AWS `ca-central-1`, all in.** Use S3 Standard for Sprites/Previews, Glacier Deep Archive or Instant Retrieval for Originals, Lambda, DynamoDB and Cognito with Google as IdP.
   - It is the only stack where every component runs in Canada, all with non-expiring free tiers.
   - 100 GB of free egress covers family browsing.
   - Cost: CA$3.40 (GDA) to CA$5.35 (GIR), leaving headroom under CA$10.
   - `ca-west-1` (Calgary) is a ready second Canadian region for the durability question.
2. **Azure Canada Central.** It costs about the same (CA$3.30–4.65) and also has 100 GB of free egress. Pick it only if storing identities in the North America geography is acceptable, and after confirming Flex Consumption is available in Canada Central.
3. **Google Cloud Montréal/Toronto.** Not recommended under the current constraints. Auth runs in the US, Archive has a 365-day minimum, and egress is paid from the first GB, which leaves little headroom (about CA$8.10).

OVHcloud and Backblaze B2 are only worth considering as a secondary copy of the Originals in Canada, behind AWS compute. Wasabi is out because of its 1 TB minimum.

## Sources

- Google Cloud Storage pricing (regional prices, minimum durations, retrieval, operations, Always Free): https://cloud.google.com/storage/pricing
- Cloud Run pricing (free tier, regional tiers): https://cloud.google.com/run/pricing
- Firestore free quota: https://firebase.google.com/docs/firestore/pricing
- Firebase data locations ("Firebase Authentication is run only from US data centers"): https://firebase.google.com/support/privacy
- AWS Price List, S3 `ca-central-1`: https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/current/ca-central-1/index.json
- AWS Price List, data transfer `ca-central-1` (100 GB free, 0.09/GB): https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSDataTransfer/current/ca-central-1/index.json
- S3 pricing page (minimum durations, 128 KB minimum): https://aws.amazon.com/s3/pricing/
- Lambda pricing: https://aws.amazon.com/lambda/pricing/
- DynamoDB pricing: https://aws.amazon.com/dynamodb/pricing/on-demand/
- Cognito pricing (10,000 MAU free, no expiry): https://aws.amazon.com/cognito/pricing/
- Cognito regions: https://docs.aws.amazon.com/general/latest/gr/cognito_identity.html
- Cognito social IdPs (Google): https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-social-idp.html
- AWS Free Tier (Free and Paid plans): https://aws.amazon.com/free/
- Azure Retail Prices API, Canada Central block blob: https://prices.azure.com/api/retail/prices?$filter=serviceName%20eq%20'Storage'%20and%20armRegionName%20eq%20'canadacentral'%20and%20productName%20eq%20'General%20Block%20Blob%20v2'
- Azure Blob early deletion periods: https://azure.microsoft.com/en-us/pricing/details/storage/blobs/
- Azure bandwidth: https://azure.microsoft.com/en-us/pricing/details/bandwidth/
- Azure Functions pricing: https://azure.microsoft.com/en-us/pricing/details/functions/
- Cosmos DB free tier: https://learn.microsoft.com/en-us/azure/cosmos-db/free-tier
- Entra data residency (External ID geographies, Go-Local): https://learn.microsoft.com/en-us/entra/fundamentals/data-residency
- Entra External ID pricing: https://www.microsoft.com/en-us/security/pricing/microsoft-entra-external-id
- OVHcloud Public Cloud prices (CA$): https://www.ovhcloud.com/en-ca/public-cloud/prices/
- OVHcloud availability by region: https://www.ovhcloud.com/en-ca/public-cloud/regions-availability/
- Backblaze B2 pricing: https://www.backblaze.com/cloud-storage/pricing
- Backblaze data regions (CA East, Toronto): https://www.backblaze.com/docs/cloud-storage-data-regions
- Wasabi pricing: https://www.wasabi.com/pricing
- Wasabi regions (`ca-central-1`, Toronto): https://docs.wasabi.com/docs/what-are-the-service-urls-for-wasabi-s-different-storage-regions
- Cloudflare R2 data location: https://developers.cloudflare.com/r2/reference/data-location/
- Supabase pricing: https://supabase.com/pricing
