# Local review page for AWS Continuum issues

This sample shows how to turn AWS Continuum issue data that you have already saved with the AWS CLI into one offline HTML page. On that page you can review each issue and grade it for your own triage. The page shows:

- an overview with exposure-path diagrams
- every issue, laid out like its page in the AWS Continuum console, with the risk assessment, validation proof, proposed patch and contributing findings

For each issue you record whether it is real or a false positive, your own severity, whether the proposed patch fixes it, notes, and comments on lines of the patch. Grades stay in your browser and in files you export. Nothing is sent to AWS.

The same page ships as part of the `continuum-fix` skill in the [`aws-continuum` plugin](https://github.com/aws/agent-toolkit-for-aws/tree/main/plugins/aws-continuum), where a coding agent collects the evidence and builds the page for you. Use the plugin if you want that workflow. Use this sample to see how the page works or to build it yourself.

## Try the demo

Clone this repository, or download [`demo/review.html`](demo/review.html) with GitHub's **Download raw file** button, and open it in a browser. GitHub shows the file's source rather than the page. The demo was built from synthetic data: 12 made-up issues across every workflow state. It contains no customer data.

## Requirements

- Node.js 20 or newer. There is nothing to install: the scripts use only Node's standard library.
- To build a page for your own environment: the AWS CLI with Continuum support, and credentials that can make the read-only calls listed below.

## Build a page from your own data

1. Save the responses of these read-only calls under a reports directory, using the layout in [`references/review-data.md`](references/review-data.md):
   - `aws continuum get-environment`
   - `aws continuum get-code-issue`
   - `aws continuum list-code-issue-artifacts`
   - `aws continuum get-code-issue-artifact`
   - `aws continuum get-code-finding`

   Keep these files private. Proofs can include exploit requests and responses.
2. Write `review-input.json` in the same directory. It holds your classification of each issue, a short overview, and optional exposure-path diagrams in Mermaid flowchart syntax.
3. Build the page:

   ```console
   node scripts/build-review-page.mjs <reports-dir> <reports-dir>/review.html --environment-id <environment-id>
   ```

   The script checks every input file and writes the page with mode `0600`. If a diagram cannot be drawn, it stops and reports the diagram's title with Mermaid's line and column.
4. Open `review.html` in a browser and grade the issues. Your progress is saved in the browser's local storage.
5. Choose **Review & export → Download grades** to save your grades as JSON. To keep a history, record each export:

   ```console
   node scripts/record-grades.mjs <grades.json>
   ```

   This validates the export and adds it under `${CONTINUUM_PLUGIN_DATA:-$HOME/.continuum-plugin}/reviews/<environment-id>/`, with folders `0700` and files `0600`. It never overwrites an existing entry. The next page you build starts from your latest recorded grades.

## How it stays private

- **No network access.** The page's Content Security Policy allows only the page's own inline script, pinned by its hash, and blocks every request (`default-src 'none'`, `connect-src 'none'`).
- **No HTML from the service.** Text from the service is inserted as text, never as HTML, and the page creates no links. Header values that look like credentials are hidden in exploit requests.
- **Diagrams are drawn at build time.** The build script draws them as SVG, using the vendored [Mermaid](https://mermaid.js.org/) 13.0.0 in a Node `vm` context with no DOM, at `securityLevel: 'strict'`. The page carries the finished SVG and no diagram runtime. Before it shows a diagram, the page parses the SVG again and removes scripts, embedded HTML, links and event attributes.
- **Read-only.** The scripts read only local files. They make no AWS calls and run no code from your repositories.

## Layout

| Path | Contents |
| --- | --- |
| `assets/review-page.html` | The page template. All of its logic is in one inline script. |
| `assets/vendor/` | `mermaid.min.js`, copied unchanged from the npm package `mermaid@13.0.0`, with its license and `mermaid.json`. `mermaid.json` records the tarball integrity and the file's SHA-256, and the build checks the hash before it runs the file. |
| `scripts/build-review-page.mjs` | Builds the page from saved evidence. |
| `scripts/record-grades.mjs` | Validates an export and records it in the review history. |
| `scripts/test/` | Offline tests. Run them with `node --test scripts/test/*.test.mjs`. |
| `references/review-data.md` | Input files, `review-input.json`, and the export format. |
| `demo/review.html` | A prebuilt page from synthetic data. |

## Security

See [CONTRIBUTING](CONTRIBUTING.md#security-issue-notifications) for more information.

## License

This sample is licensed under the MIT-0 License. See the [LICENSE](LICENSE) file. Third-party components are listed in [THIRD-PARTY-LICENSES](THIRD-PARTY-LICENSES).
