# EBS Snapshot Cleanup Lambda
An AWS Lambda function that automatically deletes unused EBS snapshots.  
Snapshots are removed if:
- They have no associated volume
- Their volume is not attached to a running instance
- Their volume no longer exists
