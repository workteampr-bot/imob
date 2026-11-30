<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

- Keep `/imoveis` code-gated through the shared published-property filter, returning no results for an empty code; keep homepage featured selection separate.
- Track batch upload progress from XMLHttpRequest byte events, reserving completion until the property save succeeds.
- Read footer contact details from the site configuration loader so panel changes never leave a hardcoded WhatsApp contact behind.
- Store rental data on applications, not profiles; pre-account drafts use an encrypted HttpOnly cookie and account access is checked against the confirmed user ID on every handler.
- Clear a stale rental draft cookie only when its implicit application no longer exists; explicit missing IDs and existing applications must retain their ownership checks.
- CPF login resolves the account only server-side and returns tokens only after password verification matches the bound user; SMS password recovery uses a private, browser-bound challenge with atomic consumption and rechecks the stored owner and verified phone before changing a password.
- Resolve rental property address and amounts by exact public code, and re-read the available rental property at save time rather than accepting client-supplied amounts.
- Keep masked rental inputs separate from canonical stored values: validate CPF check digits server-side, preserve country-prefixed SMS numbers, and store income numerically.
- Reuse the validated postal lookup for applicant addresses, discard stale CEP responses, and leave number and complement for the applicant because CEP cannot supply them.
- Keep rental uploads private and verify ownership before issuing document links or accessing payment and contract records.
- Route SMS through the configured connector; complete signatures after atomic SMS confirmation and accepted selfies without claiming biometric identity verification.
- Use the rental continuation helper to save the current phone before requesting its OTP, so SMS always targets the persisted application number.
- Keep the admin customer monitor mounted across tabs, polling admin-protected applications with verified phones and a persisted account-creation timestamp; baseline existing IDs silently and enable Web Audio through a user gesture for new-customer beeps.
- Validate matching rental passwords with a shared browser/server schema; after signup returns a confirmed user and session, bind the application to that user and restore the session before documents, without storing passwords on applications.
- Reuse DocumentStep for identity and income with browser-only camera capture; validate document type and enforce account-then-identity-then-income ordering in upload handlers, keeping files private.
- Income upload completion requires an already authenticated application owner, persists review status without overwriting later decisions, and navigates using the existing session rather than creating a new login from document possession.
- Rental AI uses streamed Responses analysis and persists terminal access pauses; document readability is not proof of authenticity.
- Delete customers through admin-checked confirmation; remove private files and Auth accounts via APIs and rental records atomically; never delete an account bound to another CPF.
- Use persisted bill categories for reservation rent, reservation condominium and deposit; build contract previews and final content with one server helper and reject creation when the reviewed content changed.
- Keep broker phone settings and SMS event history private to admin handlers; validate customer ownership and resolve event subjects server-side, recording notification failures without undoing completed customer actions.
- Persist versioned contract document snapshots and render their PDF with the shared model renderer; re-read deposit bills at creation and compare the complete reviewed snapshot to prevent stale amounts.
- Keep each admin contract tab paired with its corresponding bill categories and inline bill form; retain server preview approval before contract creation so layout changes do not send documents prematurely.
- Derive admin labels from the customer's persisted contracts; signature completion never implies biometric identity verification.
- Render private document thumbnails from admin-issued signed URLs; dynamically load PDF rendering only in browser effects to keep SSR safe.
- Reuse the compact searchable CustomerList for admin customer and rental lists so selection, CPF formatting and deletion stay consistent.
- Keep property management in its dedicated admin tab, separate from site configuration, to reuse the protected CRUD flow.
- Parse batch SQLite files only in the browser with sql.js and match ZIP media by the normalized imagesFolder path; save validated rows through admin-checked server functions, preserving source keys to prevent duplicates.
- Generate immutable unique public property codes in a database trigger; keep UUIDs and legacy short URLs working for internal references and existing links.
- Resolve imported streets and neighborhoods from SQLite postal codes through an admin-checked ViaCEP lookup before preview; preserve source values and flag lookup failures instead of inventing addresses.

- Import site identity through admin-checked PNG/TXT handlers into shared site configuration; contract generation excludes logo downloads and bytes, and the shared PDF renderer never renders logos, including legacy snapshots.
- Normalize company opening dates with a shared browser-safe validator and calculate elapsed complete years in the about-page loader to avoid inconsistent date parsing and hydration.
- Edit shared site text through a field allowlist and the existing server-verified admin cookie; update one field at a time so direct edits cannot overwrite unrelated settings or issued contracts.
- Persist page text and optional CTA visibility by stable allowlisted slots; never let the editor hide essential account, payment or signature actions.
- Use the shared PasswordInput for password fields so visibility toggles remain accessible and never submit forms.

