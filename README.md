# AMASAMYA - accessibility audit extension

AMASAMYA checks web pages for accessibility problems and suggests how to fix them. You can use it with a keyboard and a screen reader.

This repository has the source code for the **Chrome and Edge extension, version 5.5.2**. The files in `extension/` match the v5.5.2 release package, except for `ROADMAP.md`. That file has the release history and isn't part of the package.

- [Install for Chrome](https://chromewebstore.google.com/detail/blnfmiipkccpggpinjofhhglfcgglbif)
- [Install for Edge](https://microsoftedge.microsoft.com/addons/detail/amasamya-accessibility-/enpnjjkakecacidhckphimkmhobjcblj)
- [Install for Firefox](https://addons.mozilla.org/firefox/addon/amasamya-accessibility-audit/). The Firefox source code isn't in this repository.

The web platform is at [platform.amasamya.com](https://platform.amasamya.com). Its source code isn't in this repository.

## What it can do

- **Check one page.** 25 audit engines check the open page. Most findings name a WCAG 2.2 criterion and suggest a fix.
- **Check a whole site.** Site Crawl checks up to 200 pages in one run.
- **Look back at recent audits.** Audit History keeps up to 10 audits for each page.
- **Run scheduled crawls.** You can set up daily or weekly crawls on the web platform. The extension can send a summary to Slack, Microsoft Teams, or another webhook.
- **Export results.** Formats include HTML, CSV, JSON, SARIF, plain text, and a report you can save as a PDF.
- **Use optional Vision AI.** Two tools, Focus Indicator Narrator and Visual Layout Auditor, use your own Anthropic, OpenAI, or Google Gemini API key.

## Limits

Automated checks can't find every problem, and they can report problems that aren't real. Check every result by hand. Include keyboard and screen reader testing.

In version 5.5.2:

- **Focus results need extra care.** The focus indicator checks can report problems that aren't real. They can also miss a focus outline that has been removed. Always check focus indicators by hand.
- **The VPAT 2.5 export isn't a complete conformance report.** It covers six criteria. It can say "Supports" because no problem was found, even if a criterion wasn't tested. Don't publish it or send it to customers as an ACR.
- **There are no separate GIGW 3.0 or IS 17802 checks.** The VPAT export only shows how its six criteria relate to these standards.
- **Comparisons between audits don't work in the panel.** The panel doesn't load the code that compares audits, so it can't show what changed. A check of the code history and saved release packages found this problem in versions 4.3.0 to 5.5.2.
- **Interaction Sweep sends simulated key events.** It doesn't press real keys, so confirm any keyboard traps by hand.

## The 25 audit engines

This table lists the WCAG criteria each engine mainly checks. It doesn't mean that an engine tests a criterion in full.

| # | Engine | Main WCAG criteria |
|---|---|---|
| 1 | Focus Order | 2.1.2, 2.4.3 |
| 2 | Focus Visibility | 2.4.7 |
| 3 | Colour Contrast | 1.4.3, 1.4.6, 1.4.11 |
| 4 | Heading Structure | 1.3.1, 2.4.6 |
| 5 | Landmarks | 1.3.1, 2.4.1 |
| 6 | Images | 1.1.1 |
| 7 | Forms | 1.3.1, 3.3.2 |
| 8 | Links and Buttons | 2.4.4, 4.1.2 |
| 9 | High Contrast | Forced-colours support |
| 10 | Dark Mode | Dark mode support |
| 11 | Text Spacing | 1.4.12 |
| 12 | DOM Order | 1.3.2 |
| 13 | ARIA Validation | 4.1.2 |
| 14 | Target Size | 2.5.8 |
| 15 | Label in Name | 2.5.3 |
| 16 | Resize Text | 1.4.4 |
| 17 | Dark Mode Contrast | 1.4.3 |
| 18 | Colour-Only Meaning | 1.4.1 |
| 19 | Target Size AAA | 2.5.5 |
| 20 | Identify Input Purpose | 1.3.5 |
| 21 | Dragging Movements | 2.5.7 |
| 22 | Consistent Help | 3.2.6 |
| 23 | Redundant Entry | 3.3.7 |
| 24 | Accessible Authentication | 3.3.8 |
| 25 | Interaction Sweep | 2.1.1, 2.1.2, 2.4.7 |

## Keyboard shortcuts

Press `Alt+Shift+1` on a page to run an audit. On a Mac, press `Option+Shift+1`. To change this shortcut, open `chrome://extensions/shortcuts` or `edge://extensions/shortcuts`.

If focus is still on the page, press `F6` until you reach the AMASAMYA panel. The panel has these shortcuts:

| Shortcut | What it does |
|---|---|
| `Alt+N` | Go to the next failure |
| `Alt+P` | Go to the previous failure |
| `Alt+S` | Go to the summary |
| `Alt+T` | Go to the findings table |
| `Alt+U` | Speak the summary |
| `Alt+F` | Change the severity filter |
| `Alt+/` | Hear the shortcut help |

## Run it from the source code

1. Clone this repository.
2. Open `chrome://extensions` or `edge://extensions`.
3. Turn on **Developer mode**.
4. Press the **Load unpacked** button.
5. Choose the `extension` folder from this repository.
6. Open a web page and press `Alt+Shift+1`.

## Where your data goes

- **Audits run in your browser.** Page content isn't sent to AMASAMYA. Audit history is saved in your browser.
- **Vision AI is optional.** When you use it, screenshots go directly to the AI service you chose. Your API key is also sent to that service so it can accept the request.
- **API keys are saved on your device**, in the extension's local storage (`chrome.storage.local`). Use a separate key with a spending limit. To remove all saved keys, use the **Clear Keys** button in Settings.
- **Scheduled crawls use a web platform account**, which is stored in Google Firebase. Your account stores the schedule name, page or sitemap addresses, timing, and any webhook address. When the web platform is open and you're signed in, it also saves a summary of each run. Each summary includes the run times, number of pages, result counts, and whether an alert was delivered.
- **Scheduled crawl alerts are optional.** They go to the webhook you choose and include the schedule name, number of pages, result counts, and run times. Alerts sent to a generic webhook also include the schedule's ID and timing. They don't include page content.

## Permissions

| Permission | Why it's needed |
|---|---|
| `activeTab` and `scripting` | To run checks on web pages. |
| `tabs` | To read page titles and addresses, and to open pages during a crawl. |
| `<all_urls>` | To check the pages you choose, including during site crawls and scheduled crawls. Scheduled crawls can start without you pressing a key. |
| `sidePanel` | To show the results. |
| `storage` | To save settings, API keys, audit history, schedules, and run summaries. |
| `alarms` | To start scheduled crawls. |
| `debugger` | To take screenshots at different screen sizes in the optional Visual Layout Auditor. Chrome and Edge show a message while this is active. |

A small script also runs on AMASAMYA's own websites. It lets the extension and web platform share crawl results and schedules.

## Report a problem

Please [open an issue](https://github.com/AMASAMYA/AMASAMYA/issues). If AMASAMYA doesn't work well with your assistive technology, include:

- your assistive technology, browser, and operating system, with their versions
- what you expected to happen
- what happened instead

Don't include API keys, webhook addresses, or other private information. To report a security problem, please email `akhilesh.malani@gmail.com` instead.

To help improve AMASAMYA, read the [contributing guide](CONTRIBUTING.md).

## Who made it

AMASAMYA was founded by **Akhilesh Malani**, a blind accessibility architect. The idea, requirements, and hands-on testing are Akhilesh's. AI tools wrote the code.

AMASAMYA is a personal-capacity project. It is self-funded and not connected to any employer. Find out more at [amasamya.com](https://amasamya.com) and [akhileshmalani.com](https://akhileshmalani.com).

## Licence

AMASAMYA uses the [MIT Licence](LICENSE).
