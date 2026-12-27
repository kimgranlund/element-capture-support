# Element Capture privacy policy

Last updated December 26, 2026

This policy covers the Element Capture website, Chrome extension and Element Capture Importer plugin for Figma Design. The extension and plugin process captures on your device. Neither sends your captures or usage data to the developer, analytics services or advertisers. Neither sells user data.

## Chrome extension

When you open the picker, it uses pointer movements, clicks, scrolling and keyboard commands to highlight elements, adjust your selection and run the actions you choose. It checks for tab and page changes to avoid capturing the wrong content. It keeps no browsing or input history.

**Element exports** use the selected element’s text, labels, layout, styles, images and graphics. Content can extend beyond the visible area. The extension checks page and artwork addresses locally to identify embedded sites and read supported graphics from the browser cache. It skips input values and editable fields when extracting layers.

**Screen captures** work differently. For PNG, **Copy as image** or **Use screen for missing images**, Chrome can provide a screenshot of the entire visible part of the tab. The extension crops it in memory and exports only the selected area or eligible image areas. These pixels can include form values, messages and anything covering the selection. Hide sensitive information before capturing.

**Embedded pages** from another site may need extra access for editable layers. The extension shows the site and requests permission for that site when you choose to allow access. It asks Chrome to remove newly granted access after reading unless you choose **Remember access for this site** and the read succeeds. Existing permissions stay in place. Review or revoke access in Chrome under **Extensions → Manage extensions → Element Capture → Details → Site access**.

**Storage and sharing** depend on your choices. The extension stores only your last element format in Chrome’s local extension storage. Uninstalling clears this preference. The extension keeps no capture library. It writes to the clipboard when you copy and creates a download when you save. It never reads your clipboard. Your clipboard history, device sync and download settings may retain copies. Clear your clipboard history and delete saved files separately to remove those copies.

## Element Capture Importer for Figma

The plugin reads the capture you paste, type or open from a JSON file to validate it and show a preview. When you create layers, it loads available fonts through Figma, checks the bounds of top-level layers on the current page to find space, and adds and selects the new layers.

While the plugin is open, it checks the current selection to see whether it can offer **Repair layout**. For a matching revenue card, it checks layer names, layout, fonts and line breaks on your device. It changes the selected card only when you choose **Repair layout**.

The plugin has no network access or persistent capture storage. Changes you make become part of your Figma file. Figma’s storage, version history, sync and sharing settings apply. People with access to the file may see imported content. Check file access before importing sensitive material. You can undo the import or delete the layers in Figma.

## Limited use

Element Capture uses information from Google APIs solely to provide the capture features described above. Its use of that information complies with the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/policies), including the [Limited Use requirements](https://developer.chrome.com/docs/webstore/program-policies/limited-use).

## Website and support

GitHub Pages hosts the Element Capture website. The demo uses sample artwork and runs in your browser. It does not upload your selections. [GitHub logs visitor IP addresses for security](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages). Posts in the GitHub issue tracker are public. See the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) for details.

## Optional website analytics

The website loads Google Analytics only if you choose **Allow**. Choose **Decline** to use the whole site without analytics. We save your choice in local storage in this browser. To remember an opt-in, we also require a matching preference cookie scoped to this site. It expires after at most one year. If either record is missing, analytics stay off until you allow them again. Open **Analytics settings** in the footer to change it. Withdrawing consent stops collection, clears this site’s analytics cookies and normally reloads the page. If your browser blocks changes to both cookies and local storage, your previous opt-in could return on your next visit. In that case, clear site data before reopening the site. Clearing site data does not erase data already sent.

With your permission, Google receives the page address without query parameters or fragments, browser and device information, cookie identifiers and interactions such as starting or completing the demo, watching the video, opening the guide, downloading the sample or following a store link. Google processes your IP address to estimate your general location. We use these reports to improve the website. We disable Google signals and advertising personalization. We never send selections, clipboard contents or capture files to Analytics.

Analytics runs only on the public website. Your choice does not enable tracking in the extension or Figma plugin. Read [how Google uses information from sites](https://policies.google.com/technologies/partner-sites).

## Questions

We handle support through [GitHub Issues](https://github.com/kimgranlund/element-capture-support/issues). Anyone can read posted questions and reports. Use a public example and leave out private captures, personal information and confidential page details.
