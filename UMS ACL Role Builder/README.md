# UMS ACL Role Builder

Use the same set of folder permissions for multiple groups in the IGEL UMS Web App. The helper adds a preview to the native **Access Control** dialog. You select the folder, group, and preset, review the changes, and click **Apply**. The helper sets the reviewed permissions and uses UMS **Save and Close**.

The included presets are starting points. **LoB_Standard** is available for device folders and Profiles subfolders. **LoB_Extended** is available for Profiles subfolders. The helper leaves the Profiles root out of scope.

## Install

1. Copy [`supporter-button.js`](supporter-button.js) and [`supporter.json`](supporter.json) into the same directory on the UMS Web App origin.
2. Add the script tag to the UMS Web App’s `index.html` through your existing customization process. Use the same nonce convention as your other UMS customization scripts. Adjust the script path if the files are in a different directory from `index.html`.

   ```html
   <script src="supporter-button.js?v=18" nonce="NONCE_PLACEHOLDER"></script>
   ```

3. Reload the Web App. Open **Access Control** for a test folder and select a group using an account that can manage that folder’s ACL. Confirm that the preview shows the intended folder and group before applying it.

The `v` value is for browser caching. Start with `18` on a fresh install and increment your current value whenever you replace the JavaScript. For JSON-only changes, keep the same script tag and reload.

To confirm the script loaded, you can optionally run `window.UMS_ROLE_HELPER?.build` in the browser console. This copy reports `fe9e4cdae47d`. If it returns `undefined`, check whether both files loaded and whether the console shows a configuration error.

## Configure

Edit `supporter.json` in a text editor and save it as UTF-8. The JavaScript reads the file each time the Web App loads.

- To change a preset, find it by `name` in the `roles` list and edit its permission values.
- To add a preset, copy an existing role in that list and give the copy a unique `name`. Include `devices` for device folders, `profiles` for Profiles subfolders, or both. Copy a complete scope from the supplied presets so the helper can check all expected rows.
- Within a scope, `rights` contains standalone permissions. `categories` contains expandable sections, with each child listed under its parent. Use the permission labels shown in the English UMS dialog. For example, `Start Emergency-Mode` belongs under the `Dual Boot Control` category.
- Set each permission to `Allow`, `Deny`, or `Not Set`. **Not Set clears the explicit setting**, so an inherited permission can still apply.

## Use it

Open the folder’s **Access Control** dialog, select a group on the **Groups** tab, and pick a preset if more than one is offered. Review the folder path, group, and permission changes before clicking **Apply**. Reopen the ACL afterward to confirm what UMS saved.

Test the preset on a disposable folder and group before using it broadly. Review effective permissions with a restricted account, especially if a preset clears a Deny or grants broad device rights such as Firmware Control or Remote Access. If Apply is disabled, read the message in the preview. An unexpected permission label or layout may need a configuration adjustment for your UMS build.
