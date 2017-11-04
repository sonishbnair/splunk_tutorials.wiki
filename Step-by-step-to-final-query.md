# Step by step to final query report
## 1. Written basic query with host and query string.
   host=* source="/opt/share/metadata_qc*" "QCing status" OR "Error No Matching MAM asset found"

## 2. Extract field using splunk regular expression.
   - extracted "Replication_QCStatus_Title"
   - add extracted field in query by using the "rex" key._`rex "^(?:[^\[\n]*\[){4}(?P<Replication_QCStatus_Title>[^\]]+)"`_.
   - Continue extract other fields and add to query.

## 3. Replace the extracted field value with replace method.
   - _`eval Replication_QCStatus=replace(Replication_QCStatus, "QCing status", "")`_

## 4. Change _time to the format which is readable format.
   - `_eval _time = strftime(_time, "%m/%d/%y %H:%M:%S")_`

## 5. Replace null values in the field with fillnull
   - replacing _null _value in the field Replication_QC_ID with "None"
   - _`fillnull value="None" Replication_QC_ID`_

## 6. Rename default field name with user friendly names
   - _`rename _time as Time`_


