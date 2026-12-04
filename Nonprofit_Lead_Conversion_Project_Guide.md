# Nonprofit lead conversion analysis: project guide

## Business scenario

The same fictional nonprofit featured in the seasonal campaign performance
project wants to understand how many contacted prospective donors make their
first gift, and whether first-gift rates vary across outreach campaigns and
lead sources.

**Business question:** Among people with no previous donations contacted for
the nonprofit's 2025 seasonal campaigns, which groups are most likely to make
a first gift during their campaign?

All records are synthetic classroom data. They are Salesforce-style records,
not actual Salesforce exports or import-ready templates; they do not represent
real individuals or outcomes.

## Data and scope

`Nonprofit_Lead_Conversion_2025.csv` contains one row per campaign member
with **no prior donations** at outreach. It is a subset of
`Nonprofit_Seasonal_Campaign_Members_2025.csv`, linked by `Campaign_Member_ID`
and `Contact_ID`. `Campaign_ID` links to
`Nonprofit_Seasonal_Campaign_Performance_2025.csv`. Each contact appears once
in this synthetic sample.

For this project, a *lead* means a previously non-donating contact selected
for campaign outreach. **Conversion means the person makes a first donation
between outreach and the campaign end, inclusive.** It is a fundraising
outcome, not Salesforce's standard process of converting a Lead record to a
Contact or Account. Existing `Contact_ID` values are synthetic links to the
campaign sample and do not imply an actual Salesforce lead conversion.

Campaigns have different durations, so conversion windows vary. Only contacted
prospects are included: results do not represent every person the nonprofit
could reach, nor donations after the campaign ends. Every campaign is complete
in the underlying sample.

## Fields

| Field | Meaning |
|---|---|
| `Lead_ID` | Fictional project-specific lead identifier. |
| `Contact_ID`, `Campaign_Member_ID` | Links to the existing synthetic campaign member. |
| `Campaign_ID`, `Campaign_Name`, `Season`, `Campaign_Type` | Campaign identifiers and characteristics. |
| `Lead_Source` | Fictional acquisition source assigned for this exercise. It is generated separately from the original sample, varies by campaign type, and is not evidence of real acquisition channels. |
| `Outreach_Date`, `Campaign_End_Date` | Start and end of the observed conversion window. |
| `Contact_Tenure_Months` | Time since the fictional person joined the contact list at outreach; it is not time since first gift. |
| `Responded` | 1 if the member responded during the campaign, otherwise 0; a response does not necessarily mean a gift. |
| `Converted` | 1 if a first donation occurred during the campaign, otherwise 0. |
| `Conversion_Date` | First gift date for converted leads; blank for others. |
| `First_Donation_Amount_USD` | First gift in dollars; 0 for leads who did not convert during the campaign. |

The `generate_nonprofit_lead_conversion_data.py` script reproduces the file
from the existing campaign and member files; it refuses to overwrite output.

## Student project ideas

1. Calculate the overall first-gift conversion rate: converted leads divided
   by all contacted leads. Report the total counts and rate.
2. Compare lead sources, campaigns, seasons, and campaign types using counts
   and conversion rates. Make clearly labeled charts and consider both
   conversion rate and number of new donors.
3. Use logistic regression to predict `Converted` using information available
   at outreach, such as lead source, contact tenure, campaign type, and
   season. Compare with a baseline and report a confusion matrix, precision,
   recall, and class balance; conversion is relatively uncommon.
4. As an optional linear regression exercise, model
   `First_Donation_Amount_USD` among converted donors using outreach-time
   information. Explain that this estimates gift size *conditional on a gift*,
   not whether an unconverted lead will donate.
5. Recommend what the nonprofit should investigate before reallocating its
   outreach budget. Discuss sample size, uncertainty, costs, and limitations.

## Avoid leakage and overclaiming

For a prediction at outreach, never use `Responded`, `Converted` itself,
`Conversion_Date`, or `First_Donation_Amount_USD` as predictors. Avoid final
campaign response counts and dollars from the summary: they are known only
after the campaign. IDs are join keys, not meaningful numeric predictors.

For a later-campaign test, train only on campaigns that ended before the
earliest test outreach date. Split by campaign or time rather than randomly
placing members from the same campaign in both sets. Fit imputation, scaling,
and category encoding on the training data only and handle unseen categories.
There are just 12 campaigns, so results can vary substantially by split.

Campaign type and timing are linked in this sample (one campaign per month),
and lead source is simulated to vary with campaign type. Comparisons are
therefore observational and confounded; neither a high conversion rate nor
a model coefficient proves that a source or campaign caused a gift. Since
source labels were generated separately from donation outcomes, apparent
source differences are not evidence of real source effectiveness.
