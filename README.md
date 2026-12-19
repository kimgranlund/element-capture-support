# Element Capture

[Try the browser demo](https://kimgranlund.github.io/element-capture/#demo) to copy a sample print or save it as SVG, PNG or JSON. No installation is needed.

To capture a live page, use the **Element Capture** Chrome extension. To create editable layers in Figma Design, use the **Element Capture Importer** plugin. Both store listings are coming soon. The steps below apply if you already have the tools installed.

## Get help on GitHub

[Search existing issues](https://github.com/kimgranlund/element-capture-support/issues), [report a bug](https://github.com/kimgranlund/element-capture-support/issues/new?template=bug.yml) or [ask a question](https://github.com/kimgranlund/element-capture-support/issues/new?template=question.yml). We answer in the issue so others can find the solution. You need a GitHub account to post.

**Reports are public.** Use the demo or another public example. Leave out private captures, page text, account details and sensitive screenshots.

## Try the sample in Figma

1. Open a blank design file and run **Element Capture Importer**. Choose **Try sample** or [download the revenue card](https://kimgranlund.github.io/element-capture/revenue-card.json) and choose **Open JSON**. Choose **Fit** to see the whole card.
2. Open **Layers** to inspect the hierarchy. Open **Parts** and uncheck **Revenue chart** to keep just the header and figures. The button changes from **Create 10 layers** to **Create 9 layers**.
3. Choose **Create** with the displayed layer count. Edit the amount or resize the frame. Undo once to remove the import.

## Copy an element from Chrome

1. In Chrome 148 or later, open a regular webpage and click **Element Capture** in the extensions menu. The default shortcut is **Alt + Shift + E** or **Option + Shift + E** on Mac.
2. Select a card, button or other element. Use ↑ and ↓ for parent and child, or ← and → for siblings. Press Esc to clear the selection or close the picker.
3. Choose **Figma** and **Copy for Figma**. In the importer, paste into the JSON field. You can also use the download button in Chrome and **Open JSON** in the importer.
4. Review the preview, choose parts and read **Checks** before creating layers. The result reports any font substitutions.

Use only content you have permission to copy. An element can include content outside the visible page. To capture an embedded page from another site, review the site in the picker before granting access. **Copy as image** puts the visible pixels into a single image in the importer’s JSON. It needs no extra site permission.

## Save a drawing or screenshot

- **SVG** preserves supported vector shapes. Photos and canvases may be embedded images.
- **PNG** captures visible pixels, including overlays. Select an element or drag a region, choose **Capture PNG**, then copy or save it. You can paste a PNG directly onto the Figma canvas.
- **JSON** saves the same structured capture used for Figma. The importer accepts Element Capture v1 files up to 8 MiB, 500 captured layers and 32 levels.

## Troubleshooting

- **The picker won't open.** Chrome restricts some pages, including the Web Store. Try a normal website. If the shortcut conflicts, use the extension icon.
- **Paste created no editable layers.** Paste into the plugin's text field. For a PNG, recapture the original element with **Figma** selected.
- **An image is missing.** Bring it fully into view. Hide sensitive overlays, check **Use screen for missing images** and copy again. Complex graphics and layouts may still differ.
- **The capture is too large.** Select a smaller element in Chrome. Splitting the selection before export reduces the input size.

Read the [privacy policy](privacy.md) for details on local processing, site permissions and files you share.
