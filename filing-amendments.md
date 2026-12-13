# When a $500 donation counts twice

[Follow the Money IL](https://github.com/Doommen3/Illinois_campaign_finance) · PostgreSQL · Python · pytest

A committee files a quarterly report, then amends it. Both versions list the same contribution. The public record should preserve both filings. A reporter looking up how much the committee raised should see **$500**.

Here’s the case I use to test that distinction. The committee and receipts are fictional, and the test runs the same SQL that builds the reporting tables.

## Three filings, one contribution

| Filing | Received | Quarter ended | Receipt | Amount |
| --- | --- | --- | --- | ---: |
| Original | April 10 | March 31 | `50001` | $500 |
| Amendment | May 1 | March 31 | `50002` | $500 |
| Later filing | June 1 | Missing | — | — |

The June filing has no receipts. It can still change the total.

The query uses the last reporting period as a cutoff. It takes receipts from the selected filing for each completed period and adds newer contributions that have yet to appear in a quarterly report.

In PostgreSQL, sorting dates in descending order puts missing values first by default. That made the query select the June filing. With the quarter end missing, the query fell back to January 1, 1900. Both versions of the contribution now looked like new receipts. Each had a different ID, so combining rows with `UNION` kept both.

## The fix

The [query that selects the latest filing](https://github.com/Doommen3/Illinois_campaign_finance/blob/6775015b68294e632717f312d185803073e1221e/scripts/isbe_sunshine_etl.py#L461-L493) puts missing period ends last.

```sql
ORDER BY f.committee_id, f.reporting_period_end DESC NULLS LAST
```

That restores March 31 as the cutoff for this committee. Separately, the [receipt query](https://github.com/Doommen3/Illinois_campaign_finance/blob/6775015b68294e632717f312d185803073e1221e/scripts/isbe_sunshine_etl.py#L496-L516) prefers a filing with an active quarterly report for each period, then uses the filing timestamp and document ID to break ties. In this example the amendment wins.

## A stronger test than checking the total

A query that kept only the original would also return $500. It would pass a test of the total while silently ignoring the correction.

The [regression test](https://github.com/Doommen3/Illinois_campaign_finance/blob/6775015b68294e632717f312d185803073e1221e/tests/test_isbe_most_recent_filings_view.py#L102-L129) checks the reporting period and filing ID, then checks exactly which receipt survived.

```python
assert _condensed_ids(conn, COMMITTEE) == [REFILED_RECEIPT]
```

Only receipt `50002` should reach the report. That distinction matters whenever an amendment corrects a donor’s name or address without changing the amount.

[More test cases](https://github.com/Doommen3/Illinois_campaign_finance/blob/6775015b68294e632717f312d185803073e1221e/tests/test_isbe_most_recent_filings_view.py#L134-L192) · [Project repository](https://github.com/Doommen3/Illinois_campaign_finance) · [Back to my profile](https://github.com/Doommen3/Doommen3)
