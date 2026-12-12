# Page Reader

Page Reader reads an HTML document aloud in screen reader order and checks it for common accessibility problems. It runs in the browser.

[Open Page Reader](https://martinsolent.github.io/page-reader/) | [About Page Reader, with a video walkthrough](https://martinsolent.github.io/page-reader/about.html)

![Page Reader showing the reading order list, the page preview with the current item outlined, and the accessibility report](screenshot.png)

## How to use it

Open [Page Reader](https://martinsolent.github.io/page-reader/) (`index.html`). An example booking page with problems is already loaded.

1. Choose what to check:
   - **Load example with problems**
   - **Load fixed example**, the same page with those problems fixed
   - **Clear**, then **Open HTML file**, or paste your HTML and press **Check this page**
2. Press **Play** to hear the page, or use **Previous** and **Next** to move one item at a time. You can change the voice and speed.
3. Use the filter buttons to hear only headings, links, landmarks, form controls or images.
4. Press **Hide the page (listen only)** to try the page by ear.
5. Read the accessibility report. **Show on page** outlines the element with the problem, and **Copy report** copies the results as text.

### Keyboard shortcuts

These work when focus is in the reading order list. Hold Shift with a letter to go backwards.

| Key | Moves to |
| --- | --- |
| Up and down arrows | Previous or next item |
| H | Heading |
| K | Link |
| D | Landmark |
| F | Form control |
| G | Image |

## Limits

A clean report does not prove that a page is accessible. Also test with a keyboard and a screen reader such as NVDA or VoiceOver.

Page Reader does not run scripts in the page you load, and it does not load stylesheets or images held in other files. Contrast and visibility checks only use styles inside the HTML document. The voices available depend on your browser and device.

## Files

| File | What it is |
| --- | --- |
| `index.html` | Page Reader |
| `about.html` | About page with the video walkthrough |
| `walkthrough.mp4` | The video |
| `walkthrough.vtt` | Captions |
| `poster.jpg` | Image shown before the video plays |
| `screenshot.png` | Picture used in this README |

## Putting it on GitHub Pages

Upload all the files to the top level of the repository. In **Settings > Pages**, choose **Deploy from a branch**, then the `main` branch and `/ (root)`.
