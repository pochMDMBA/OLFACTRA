# OLFACULATOR v27

## Fragrance icons and slot controls

- Select a highlighted icon in My Collection to choose from 72 white designs. Hover over a choice or focus it with the keyboard to see its name. New fragrances get a random icon. Existing defaults and saved selections stay the same.
- The previous and next arrows follow the full collection order and wrap at either end. In an empty slot, next starts at the first fragrance and previous at the last.
- The die loads a random fragrance, skipping both active scents when possible. Each control changes just its own slot and recalculates compatibility.
- My Combinations shows both fragrance icons, names and note colours alongside the saved score and tier. Search by pair name, fragrance or note.
- The icons in My Combinations are read-only. Changes made in My Collection appear in every linked pair. New pairs link by fragrance ID, and older pairs use matching names.
- Open **Backups** beside Refresh in either collection to export, import or restore account data. Exports include the displayed icons.
- Deploy the root files together. Icon choices use the existing profile JSON and require no database migration.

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
