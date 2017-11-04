1. Written basic query with host and query string.
   host=* source="/opt/share/metadata_qc*" "QCing status" OR "Error No Matching MAM asset found"

2. Extract field using splunk regular expression.
   - extracted "Replication_QCStatus_Title"
   - add extracted field in query by using the "rex" key._rex "^(?:[^\[\n]*\[){4}(?P<Replication_QCStatus_Title>[^\]]+)"_.
   - Continue extract other fields and add to query.

3. Replace the extracted field value with replace method.
   - 
   - _eval P2M_Replication_QCStatus=replace(P2M_Replication_QCStatus, "QCing status", "")_

