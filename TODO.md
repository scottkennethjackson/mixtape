# Mixtape TODOs

## Restore Search After Login Redirect

- Current status: Search term is lost if the user is redirected to Spotify authentication before their first search completes.
- Reason: OAuth redirect triggers a full page reload, which clears in-memory React state. The original search term is not persisted anywhere, so it cannot be restored after login.

## Action Items

- Store pending search before redirect
  1. In the search submit handler, detect unauthenticated state.
  2. Before redirecting to Spotify login, save the search term:
     ```
     sessionStorage.setItem("pendingSearch", searchTerm);
     ```
- Ensure correct post-login landing route
  1. Verify redirect_uri returns the user to the main search/browse route.
  2. Ensure token parsing/auth setup runs before search restoration logic.
- Detect stored search on app load
  1. In the main search/browse component (e.g. /pages/SearchPage.jsx), on component mount:
    ```
    const pendingSearch = sessionStorage.getItem("pendingSearch");
    ```
  2. Only proceed if:
    - User is authenticated
    - pendingSearch is not null
- Trigger automatic search
  1. If pendingSearch exists:
    ```
    setSearchTerm(pendingSearch);
    performSearch(pendingSearch);
    ```
- Clear stored value after use
  1. Immediately after triggering the restored search:
    ```
    sessionStorage.removeItem("pendingSearch");
    ```
  2. Prevents repeated searches on refresh

## Test Scenarios
- User searches while logged out → logs in → original search runs automatically
- User logs in directly (no prior search) → no automatic search
- Page refresh after restored search → search does not run again
- Closing tab clears stored search (expected sessionStorage behavior)

## Definition of Done
- Initial search survives OAuth redirect
- Search input is repopulated after login
- Search executes automatically once
- No duplicate searches on refresh
