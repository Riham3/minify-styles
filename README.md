# Riham Blogs' CSS Minifier
**Try it out at:** [https://cigarettesprettysmokes.pages.dev/minify/style/](https://cigarettesprettysmokes.pages.dev/minify/style/)

## Overview
A browser-based CSS minifier built on **ccso**, the same engine behind many production build pipelines. It runs locally in your browser, ccso itself is bundled and runs client-side, so no source code is uploaded to a server and nothing is stored after you close the tab.

Paste CSS into the textarea or upload a CSS file, then click **Compress**. The minified result appears in the textarea and is automatically copied to your clipboard.


## Usage
Two steps: provide source, compress.

- Paste code directly into the **Source** textarea, or click **Upload** and pick a single valid CSS file.
- Click **Compress**. A snackbar confirms success or explains what went wrong.


| Option | Result |
|--------|--------|
| Upload | Loads a local CSS file into the textarea |
| Compress | Runs ccso minification on the current source |


## Others
Once a file is uploaded, its contents replace whatever is in the textarea, so check before overwriting unsaved work.

Minification is lossless for valid CSS but can break code that relies on custom syntax, non-standard hacks, or legacy browser quirks. Test the output before deploying.

Submit bug reports or feature requests at Riham Blogs' [Submit Feedback](https://cigarettesprettysmokes.pages.dev/feedback/).

<img width="1242" height="1692" alt="IMG_5360" src="https://github.com/user-attachments/assets/9179cbb4-5242-4660-8d05-2279d5fb0b01" />
<img width="2208" height="1096" alt="IMG_5361" src="https://github.com/user-attachments/assets/cffde9bf-aa9b-487e-add8-6ca5b12bfdae" />
