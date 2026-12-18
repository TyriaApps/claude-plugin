# Affiliate branding on forms

## What it does

- Works on direct public form links only: `TYRIA_ORIGIN/forms/FORM_ID?workspaceId=WORKSPACE_ID&affiliate=aff_...`. Shared links (`/s/...`) ignore it.
- Shows the affiliate's logo and name in place of the workspace's, but only for an active, published affiliate in the form's own workspace. In every other case (wrong workspace, unknown, unpublished or inactive affiliate) the form quietly keeps the workspace branding.
- Never records attribution. `?affiliate=` on a form link does not set `tyria_affiliate_id` or `tyria_affiliate_tracking_id`; use the tracking script for that.

## Public branding data

`GET TYRIA_ORIGIN/api/public/affiliate-branding/AFFILIATE_ID` returns the affiliate's public display name, logo and public custom fields (also `/logo` and `/files/FILE_ID`). Affiliate ids are `aff_` followed by 8 to 64 letters, digits, dashes or underscores.

## If branding doesn't show

- Check the link is a direct form link with `workspaceId` and a valid `aff_` id. Open the same form without `affiliate=` to rule out a sharing problem.
- Check the affiliate is active, published and in the form's workspace. If not, workspace branding is the expected result.
- Check attribution separately: branding showing up doesn't mean a click was recorded.
