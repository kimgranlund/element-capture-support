# Element Capture

[Read the Element Capture guide online](https://kimgranlund.github.io/element-capture/support.html)

| I want to… | What I need |
| --- | --- |
| [Try the demo](https://kimgranlund.github.io/element-capture/#demo) | A browser. No installation needed. |
| [Try the sample in Figma](#try-the-sample-in-figma) | The Figma plugin |
| [Open a capture file](#open-a-capture-file) | The Figma plugin and an Element Capture v1 JSON file |
| [Turn a web element into editable layers](#copy-an-element-from-chrome) | The Chrome extension and the Figma plugin |
| [Take a screenshot](#take-a-screenshot) | The Chrome extension |
| [Save an SVG](#save-an-svg) | The Chrome extension |
| [Export HTML](#export-html) | The Chrome extension |

[Get the Chrome extension ↗](https://chromewebstore.google.com/detail/element-capture/lbhdgnmeijgfphjhfmcngckpioijfhmm) for Chrome 148 or later. **Element Capture Importer** for Figma Design is coming to Figma Community. [Try the demo](https://kimgranlund.github.io/element-capture/#demo) in your browser.

[See what stays editable](#what-stays-editable) · [Troubleshoot a capture](#troubleshooting) · [Get help on GitHub](#get-help-on-github)

## Try the sample in Figma

1. Open a blank Figma Design file and run **Element Capture Importer**.
2. Choose **Try sample**. The whole revenue card opens in **Fit**. Nothing appears on your canvas yet.
3. Open **Layers** to see how the card is built. In **Parts**, uncheck **Revenue chart**. The button changes from **Create 10 layers** to **Create 9 layers**.
4. Choose **Create 9 layers**. On the canvas, select **$48,260** and type a new amount.

To remove the sample, undo your edits first. Undo once more to remove the imported layers.

## Open a capture file

You only need the Figma plugin. Use your own capture or [download the revenue card](https://kimgranlund.github.io/element-capture/revenue-card.json).

1. Run **Element Capture Importer** in a Figma Design file.
2. Choose **Open JSON…** and select the file, or paste a copied capture into **Paste capture JSON**.
3. The preview opens at **100%**. Choose **Fit** to see the whole capture.
4. Open **Parts** to choose what to keep. Read **Checks** for warnings.
5. Choose **Create** to add the layers. For editable SVGs, the button reads **Create layers** without a count.

## What stays editable

Change **$48,260** on the sample card like any other text. The chart is one image. Resize it or leave it out in **Parts**. Its data points stay together.

- **Text.** Edit words and numbers in Figma. If line breaks change, check **Font changes** in the import report.
- **Layout.** Simple rows and columns can become Auto Layout frames. Their contents may move when you leave out a part.
- **SVG shapes.** Look for **Editable SVG** in the importer’s **Layers** tab. After import, expand the frame in Figma to edit its shapes.
- **Images.** Photos and artwork drawn on a web canvas come in as pixels. A frame with a **PNG background** can still contain editable text.

Open **Checks** before importing to see image fills and warnings about missing details.

## Copy an element from Chrome

Check that you have permission to copy and reuse the content. A selected element can include text and images offscreen. See [Terms of use](https://kimgranlund.github.io/element-capture/terms.html).

1. Open a webpage in Chrome. Choose **Element Capture** from the extensions menu or press **Alt + Shift + E** (**Option + Shift + E** on Mac).
2. Click a card or button. If you selected its label, press ↑ to select the whole element.
3. Set **Format** to **Figma** and choose **Copy for Figma**.
4. Open a Figma Design file and run **Element Capture Importer**. Paste into the field marked **Paste capture JSON**.
5. Choose what to keep in **Parts**, review **Checks** and choose **Create** to add the layers.

**Adjust the selection.** Press ↑ for the parent, ↓ for a child or ← and → for siblings. Esc clears the selection or closes the picker.

**Picker in the way?** Drag its header to move it. Choose **Minimize** to use the page, then **Restore Element Capture** to resume.

**Check before sharing.** Check your clipboard history, sync settings and who can see the destination file. Read the [privacy policy](privacy.md).

## Capture an embedded page

Select the embedded frame itself and set **Format** to **Figma**. If the picker asks for access, check the site it names.

- **For editable layers**, check **Remember access for this site** only if you want to keep the permission. Choose **Allow access & copy** and approve the request in Chrome.
- **For one image**, hide anything sensitive covering the frame. Choose **Copy as image** to capture the visible area without granting extra access.

Both options copy JSON. Paste it into **Element Capture Importer**. To paste an image directly onto the canvas, [take a screenshot](#take-a-screenshot).

## Take a screenshot

A PNG includes only what’s visible, including anything covering your selection. Hide sensitive content first.

1. Open **Element Capture** in Chrome. Click an element and choose **PNG**, or drag a rectangle to select a region.
2. Drag inside the region to move it or drag a corner to resize it. Scrolling clears the region.
3. Choose **Capture PNG** and check the preview.
4. Choose **Copy PNG** and paste directly onto the canvas, or choose **Save PNG** to keep a file.

## Save an SVG

Select an element in Chrome with **Element Capture** and choose **SVG**. Use **Copy SVG** for the code or **Save SVG** for a file.

Supported shapes stay editable as vectors. Photos and canvas artwork stay as pixels.

## Export HTML

To reuse a pricing card in a prototype, select the whole card in Chrome with **Element Capture**. You only need the Chrome extension. A region gives you a PNG.

1. Choose **HTML** to keep styles inline on each element. Choose **HTML + CSS** to edit the styles together in a single style block. Its selectors apply only to the capture.
2. Choose **Copy HTML** or **Copy HTML + CSS** and paste the code into your prototype. Keep the style block with the markup if you chose **HTML + CSS**.
3. To open the card offline instead, choose **Save HTML** or **Save HTML + CSS**. Both save one `.html` file. Open it in a browser to preview it or in a code editor to change the price.

The snapshot leaves out scripts and interactions. A checkout button keeps its appearance but won’t place an order. For editable Figma layers, choose **Copy for Figma**.

## Troubleshooting

- **The picker won’t open.** Try a regular webpage. Chrome restricts some pages, including the Chrome Web Store. If the shortcut conflicts, use the extension icon.
- **I can’t copy.** Use the download button. For layers, choose **Save JSON**, then **Open JSON…** in the importer. For a screenshot or SVG, choose **Save PNG** or **Save SVG**.
- **The importer won’t open my file.** Check that it’s an Element Capture v1 JSON file. If you received an SVG or another kind of JSON, ask the sender to capture the original element again and choose **Save JSON**.
- **I got one image.** PNG and **Copy as image** combine the selection into one image. To get editable layers, [copy the original element for Figma](#copy-an-element-from-chrome). An [embedded page](#capture-an-embedded-page) may need site access.
- **A photo or icon is missing.** Bring it fully into view and hide anything covering it. Select its container, choose **Figma**, check **Use screen for missing images** and copy again. This uses screen pixels for the missing artwork.
- **The capture is too large.** Select smaller elements and export them separately. The limits are 8 MiB, 500 captured layers and 32 levels of nesting per file.

## Get help on GitHub

[Search existing issues](https://github.com/kimgranlund/element-capture-support/issues) first. You’ll need a GitHub account to [report a bug](https://github.com/kimgranlund/element-capture-support/issues/new?template=bug.yml) or [ask a question](https://github.com/kimgranlund/element-capture-support/issues/new?template=question.yml).

**Anyone can read your post.** Use the demo or another public example. Leave out private captures, page text, account details and sensitive screenshots.
