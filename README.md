# OLFACULATOR v25

## Random fragrances and My Collection
- Use the die beside either fragrance name to load a saved fragrance and recalculate compatibility. The other slot stays unchanged. When possible, the roll skips fragrances already in either slot.
- Search by fragrance name, note or trait. Each bottle uses the saved note colours in rank order. Load, drag, rename and delete controls are on each card.
- Open **Backups** next to Refresh to export, import or restore the account's collection.
- The page, manifest and service worker use the icon files in the repository root. Deploy them together. No database migration is needed.

## Previous layout updates
- Rebuilt directly from the original v23 project files.
- Placed the desktop Note Relationships window 16px below the 132px masthead.
- Restored vertical scrolling on the Note Relationships window itself so its individual note relationship entries can be navigated.
- Preserved natural document scrolling for tablet and mobile layouts.
- In My Combinations only, restored Fragrance A and Fragrance B as equal side-by-side left/right columns.
- Removed the individual themed borders and backgrounds around fragrance entries while retaining each fragrance's note-colour swatches and the single centre divider.
- Preserved the existing application logic, Supabase configuration, theme system, PWA assets, and database files.

## Account recovery and data safety (v24r2)
- Keep a per-account recovery copy of saved fragrances and combinations in this browser after successful cloud loads and successful changes.
- On a temporary cloud error, show that account's cached copy rather than another account's data.
- Clear account-specific in-memory data when switching or signing out; discard delayed responses from the previous account.
- Refresh the cloud collection when the app regains focus or connectivity.
- Add JSON backup export, safe merge import, and an explicit restore action for the signed-in account's local recovery copy.
- Imported records are assigned to the currently signed-in user; imported owner IDs are never trusted. Existing records are not overwritten.
- Add explicit user ownership filters to reads, updates, and deletes. Existing Supabase RLS policies remain in force.
- No database schema change or migration is required.

## Authentication reliability repair (v24r3)
- Load the Supabase JavaScript client from jsDelivr, with an unpkg fallback if the primary CDN fails.
- Wait for the client library before initializing the account system, and show a clear message if both sources are unavailable.
- Complete sign-in independently from saved-collection refreshes, so a slow or failed collection request does not leave the sign-in flow stuck.
- Handle rejected network requests during collection refresh and use the current account's local recovery copy when available.
- Keep the existing Supabase project URL, active publishable key, database tables, ownership filters, and Row Level Security policies unchanged.
- No database migration is required.
