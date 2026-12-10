# Airbnb Analysis Dashboard --- DAX Measures

This document records the DAX measures and calculated columns used in
the Airbnb Power BI dashboard. It includes each measure's purpose and
notes on formulas that should be checked before publishing.

> **Model assumptions:** The formulas below use the table and column
> names supplied for this project: `Listings` and `Reviews`. Measures
> referenced by other measures (such as `[Total listing]` and
> `[Host total]`) must also exist in the Power BI model.

------------------------------------------------------------------------

## 1. Listing and pricing analysis

### Average Price

``` dax
Avg price =
AVERAGE(Listings[price])
```

**Purpose:** Calculates the average listing price in the current filter
context.

### Hotel Room

``` dax
Hotel Room =
CALCULATE(
    COUNT(Listings[listing_id]),
    Listings[room_type] = "Hotel Room"
)
```

**Purpose:** Counts listing records whose room type is Hotel Room.

### Superhost Listing

``` dax
Superhost Listing =
CALCULATE(
    COUNT(Listings[listing_id]),
    Listings[host_is_superhost] = "t"
)
```

**Purpose:** Counts listings hosted by superhosts.

### No Superhost Listing

``` dax
No Superhost Listing =
CALCULATE(
    COUNT(Listings[listing_id]),
    Listings[host_is_superhost] = "f"
)
```

**Purpose:** Counts listings that are not hosted by superhosts.

------------------------------------------------------------------------

## 2. City ranking and cumulative listing analysis

### City Rank

``` dax
City Rank =
RANKX(
    ALL(Listings[city]),
    [Total listing],
    ,
    DESC
)
```

**Purpose:** Ranks cities by total listings, from highest to lowest.

**Dependency:** Requires a `[Total listing]` measure.

### Cumulative Listing

``` dax
Cumulative Listing =
VAR CurrentRank =
    MAXX(
        VALUES(Listings[city]),
        [City Rank]
    )
RETURN
    CALCULATE(
        [Total listing],
        FILTER(
            ALL(Listings[city]),
            [City Rank] <= CurrentRank
        )
    )
```

**Purpose:** Adds the listing counts for cities up to the current city's
rank. This is useful for a Pareto-style city analysis when cities are
ranked in descending order.

**Dependency:** Requires `[Total listing]` and `[City Rank]`.

### Cumulative %

``` dax
Cumulative % =
DIVIDE(
    [Cumulative Listing],
    CALCULATE(
        [Total listing],
        ALL(Listings[city])
    )
)
```

**Purpose:** Calculates cumulative listings as a proportion of all
listings across cities.

**Formatting:** Set the measure's format to Percentage in Power BI.

------------------------------------------------------------------------

## 3. Review rating analysis

These measures calculate average review scores in the current filter
context.

### Accuracy

``` dax
Accuracy =
AVERAGE(Listings[review_scores_accuracy])
```

### Cleanliness

``` dax
Cleanliness =
AVERAGE(Listings[review_scores_cleanliness])
```

### Communication

``` dax
Communication =
AVERAGE(Listings[review_scores_communication])
```

### Location

``` dax
Location =
AVERAGE(Listings[review_scores_location])
```

**Purpose:** These measures show average scores for the respective
review categories. The original name supplied was `Cleaniness`; the
spelling is standardized to `Cleanliness` here. Keep the original name
if visuals already depend on it, or rename the measure and update those
visuals.

------------------------------------------------------------------------

## 4. Host profile and verification analysis

### NotVerified No profile

``` dax
NotVerified No profile =
CALCULATE(
    [Host total],
    Listings[host_identity_verified] = "f",
    Listings[host_has_profile_pic] = "f"
)
```

**Purpose:** Counts the host total for records where identity is not
verified and no profile picture is present.

### NotVerified_Profile

``` dax
NotVerified_Profile =
CALCULATE(
    [Host total],
    Listings[host_identity_verified] = "f",
    Listings[host_has_profile_pic] = "t"
)
```

**Purpose:** Counts the host total for records where identity is not
verified but a profile picture is present.

**Dependency:** Both measures require a `[Host total]` measure.

------------------------------------------------------------------------

## 5. Reviewer analysis

### Total reviewer

``` dax
Total reviewer =
DISTINCTCOUNT(Reviews[reviewer_id])
```

**Purpose:** Counts unique reviewers. Use this only if this is the
intended definition of `[Total reviewer]` in the dashboard.

### Reviews per reviewer --- calculated column

**Original formula supplied:**

``` dax
Reviews per reviewer =
CALCULATE(
    COUNT(Reviews[review_id]),
    ALLEXCEPT(
        Reviews,
        Reviews[review_id]
    )
)
```

**Important validation note:** The formula above preserves the supplied
expression, but `review_id` is usually unique per review. If the
intention is to count how many reviews each reviewer submitted, the
`ALLEXCEPT` grouping column should normally be `reviewer_id`, not
`review_id`.

**Suggested calculated-column formula for reviews per reviewer:**

``` dax
Reviews per reviewer =
CALCULATE(
    COUNT(Reviews[review_id]),
    ALLEXCEPT(
        Reviews,
        Reviews[reviewer_id]
    )
)
```

Create this as a **New column**, not a measure, if you want a
reviewer-level count repeated on each review row.

### Cumulative Reviewers

**Formula supplied:**

``` dax
Cumulative Reviewers =
VAR CurrentReviewers =
    MAX(Reviews[Reviews per reviewer])
RETURN
    CALCULATE(
        DISTINCTCOUNT(Reviews[reviewer_id]),
        FILTER(
            ALL(Reviews[Reviews per reviewer]),
            Reviews[Reviews per reviewer] <= CurrentReviewers
        )
    )
```

**Purpose:** Counts distinct reviewers whose review frequency is less
than or equal to the current review-frequency value.

**Validation note:** This formula assumes
`Reviews[Reviews per reviewer]` is a calculated column. Check the
visual's sort order and intended cumulative direction. The `<=`
condition accumulates from lower review-frequency values upward; use
`>=` if the intended chart should accumulate from higher frequencies
downward.

### Cumulative % reviewer frequency

``` dax
Cumulative % reviewer frequency =
DIVIDE(
    [Cumulative Reviewers],
    [Total reviewer]
)
```

**Purpose:** Expresses cumulative reviewers as a proportion of all
unique reviewers.

**Formatting:** Set the measure's format to Percentage.

### Show in review frequency chart --- calculated column

``` dax
Show in review frequency chart =
IF(
    Reviews[Reviews per reviewer] <= 6
        || Reviews[Reviews per reviewer] > 85,
    1,
    0
)
```

**Purpose:** Flags review-frequency values of 6 or fewer, or greater
than 85, with `1`; all other values receive `0`. Use this flag as a
visual-level filter if that is how the chart is configured.

------------------------------------------------------------------------

## 6. Checks before publishing

-   Confirm `[Total listing]` exists and returns the intended listing
    count.
-   Confirm `[Host total]` exists and counts hosts in the intended way.
-   Confirm `Reviews per reviewer` is a **calculated column** and groups
    by `reviewer_id` if the goal is reviews submitted per reviewer.
-   Confirm the intended cumulative direction for `Cumulative Reviewers`
    (`<=` versus `>=`) and sort the visual consistently.
-   Format `Cumulative %` and `Cumulative % reviewer frequency` as
    percentages.
-   Check whether `host_is_superhost`, `host_identity_verified`, and
    `host_has_profile_pic` store `"t"`/`"f"` text values in the source
    data.
-   Share the dataset only if its license and privacy terms allow
    redistribution. If not, publish the PBIX only when it does not
    expose restricted data, or provide a small anonymized/sample
    dataset.
