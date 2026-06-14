
## 2024-06-14 - Actionable Error States
**Learning:** Transient network errors (like failing to create a profile or chat) cause friction when users have to manually re-initiate the action. Users appreciate quick recovery paths.
**Action:** Always include an actionable `SnackBarAction` (e.g., 'RETRY') in error `SnackBar`s for network operations to provide a direct recovery path.
