# Element Capture

| I want to… | What I need |
| --- | --- |
| [Copy or save a demo sample](https://kimgranlund.github.io/element-capture/#demo) | Just a browser. No installation needed. |
| [Try the sample in Figma](#try-the-sample-in-figma) | The Figma plugin only |
| [Open a capture file](#open-a-capture-file) | The Figma plugin and a v1 JSON file |
| [Turn a webpage into editable layers](#copy-an-element-from-chrome) | The Chrome extension and the Figma plugin |
| [Take a screenshot](#take-a-screenshot) | The Chrome extension only |
| [Save an SVG](#save-an-svg) | The Chrome extension only |

**Element Capture** runs in Chrome 148 or later. **Element Capture Importer** runs in Figma Design. Both store listings are coming soon.

[See what stays editable](#what-stays-editable) · [Troubleshooting](#troubleshooting) · [Get help on GitHub](#get-help-on-github)

## Try the sample in Figma

1. Open a blank Figma Design file and run **Element Capture Importer**. Choose **Try sample** or [download the revenue card](https://kimgranlund.github.io/element-capture/revenue-card.json) and choose **Open JSON**.
2. Choose **Fit** to see the whole card. Open **Layers** to inspect its structure.
3. In **Parts**, uncheck **Revenue chart**. The button changes from **Create 10 layers** to **Create 9 layers**.
4. Choose **Create 9 layers**. Select the amount on the canvas and edit the text. To remove the import, undo any edits first, then undo once more.

## Open a capture file

If someone sent you an Element Capture v1 JSON file, you can skip Chrome.

1. Run **Element Capture Importer** in a Figma Design file. Choose **Open JSON** and select the file. If you have the JSON on your clipboard, paste it into the plugin’s **JSON field**. The preview opens automatically.
2. Inspect **Layers**, select what to keep in **Parts** and read **Checks** for conversion notes.
3. Choose **Create** with the displayed layer count. Check the result for font substitutions.

## What stays editable

On the revenue card, you can change the dollar amount as text. The chart is one image. You can resize it or leave it out, but its data points stay together.

Simple rows and columns can become Auto Layout frames. Expand a frame marked **Editable SVG** to edit its shapes. Photos and canvases stay as pixels. Complex layouts, effects and fonts can look different. Review **Checks** before creating layers.

## Copy an element from Chrome

**Before you capture**, check that you have permission to copy the content. An element can extend offscreen. Screenshots include anything covering the selection. Hide sensitive overlays, check clipboard history and sync settings, and confirm who can see the destination file. Read the [privacy policy](privacy.md).

1. Open a regular webpage. Click **Element Capture** in Chrome’s extensions menu or press **Alt + Shift + E** (**Option + Shift + E** on Mac).
2. Click the card or button you want. If you picked its label, press ↑ to select the parent. Press ↓ for a child or ← and → for siblings. Esc clears the selection or closes the picker.
3. Set **Format** to **Figma** and choose **Copy for Figma**.
4. In a Figma Design file, run **Element Capture Importer**. Paste into the plugin’s **JSON field**. Review **Layers**, choose **Parts**, read **Checks** and choose **Create** with the layer count.

**Picker in the way?** Drag its header to move it. Choose **Minimize** to use the page, open the menu you need, then choose **Restore Element Capture** on the blue header.

## Capture an embedded page

Select the embedded frame itself in the picker and choose **Figma**. Check the site shown before granting access.

- For editable layers, choose **Allow access & copy** and approve the site in Chrome. Choose **Remember access for this site** before copying only if you want to keep that permission.
- If you decline or Chrome blocks access, **Copy as image** puts the visible area into a single image inside the capture. It needs no extra site access.

Paste either result into the importer’s **JSON field**. For an image you can paste straight onto the canvas, [take a screenshot](#take-a-screenshot).

## Take a screenshot

1. Open **Element Capture** in Chrome. Click an element and choose **PNG**, or drag a rectangle to capture a region. Only visible pixels are included.
2. Drag inside the region to move it or drag a corner to resize it. Scrolling clears the region.
3. Choose **Capture PNG** and check the frozen preview. Choose **Copy PNG** to paste directly onto the Figma canvas, or **Save PNG** to keep a file.

## Save an SVG

Open **Element Capture** in Chrome, select an element and choose **SVG**. Choose **Copy SVG** for markup or use the **Save SVG** download button for a file. Supported shapes stay vector. Photos and canvases can be embedded as pixels.

## Troubleshooting

- **The picker won’t open.** Try a regular webpage. Chrome restricts some pages, including the Web Store. If the shortcut conflicts, use the extension icon.
- **The clipboard is blocked.** Keep **Figma** selected and use the **Save JSON** download button. In the importer, choose **Open JSON** to keep the editable layers.
- **The importer rejects the file or version.** Check that it’s an Element Capture v1 export. SVG and unrelated JSON files won’t open. Ask the sender to select the original element and export a fresh v1 JSON file.
- **I got one image.** PNG and **Copy as image** flatten the selection. To recover editable layers, return to the original page and [copy the element for Figma](#copy-an-element-from-chrome). For an [embedded page](#capture-an-embedded-page), you’ll need site access.
- **A photo or icon is missing.** Bring it fully into view and hide sensitive overlays. Select its container, choose **Figma**, check **Use screen for missing images** and copy again.
- **The capture is too large.** The importer accepts up to 8 MiB, 500 captured layers and 32 levels per file. Select smaller elements and export them separately.

## Get help on GitHub

[Search existing issues](https://github.com/kimgranlund/element-capture-support/issues), [report a bug](https://github.com/kimgranlund/element-capture-support/issues/new?template=bug.yml) or [ask a question](https://github.com/kimgranlund/element-capture-support/issues/new?template=question.yml). You need a GitHub account to post. We answer in the issue so others can find the solution.

**Reports are public.** Use the demo or another public example. Leave out private captures, page text, account details and sensitive screenshots.
