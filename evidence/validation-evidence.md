## Test 1 – Normal Input

Sample ID: SAMPLE-0001

Value: 42

Threshold: 60

Expected: WITHIN_THRESHOLD

Observed: WITHIN_THRESHOLD

Result: PASS

## Test 2 – Missing Input

Sample ID: SYNTHETIC-MISSING-001

Value: Missing

Expected: MISSING_DATA

Observed: MISSING_DATA

Result: PASS

The missing value was not replaced.

## Test 3 – Out-of-Range Input

Sample ID: SAMPLE-0004

Value: 87

Threshold: 48

Expected: OUT_OF_RANGE

Observed: OUT_OF_RANGE

Result: PASS
