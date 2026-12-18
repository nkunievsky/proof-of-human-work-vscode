<div align="center">

# Proof of Human Work

**Record a writing session. Allocate its time to an edition. Give readers a verifiable PDF.**

![Apple Silicon only](https://img.shields.io/badge/Apple%20Silicon-only-25635A) ![macOS 15 or later](https://img.shields.io/badge/macOS-15%2B-25635A) ![VS Code](https://img.shields.io/badge/VS%20Code-1.85%2B-1769A6) ![Version](https://img.shields.io/badge/release-0.7.39-6A4E85)

[**Download the VS Code extension**](https://github.com/nkunievsky/proof-of-human-work-vscode/releases/download/v0.7.39/proof-of-human-work-0.7.39.vsix) &nbsp;·&nbsp; [**Online verifier**](https://nkunievsky.github.io/proof-of-human-work-verifier/) &nbsp;·&nbsp; [**Illustrated user guide (PDF)**](docs/user-guide.pdf) &nbsp;·&nbsp; [**Practice project**](examples/first-session)

</div>

Proof of Human Work adds a **Session** sidebar to desktop VS Code. While you edit, a local browser tab handles the camera and the extension tracks activity in your project. When you allocate time, the extension builds a PDF and a certificate tied to that edition. A later revision can request continuity with an earlier one.

## System requirements

**The recording extension requires an Apple Silicon Mac (M1 or newer) running macOS 15 Sequoia or later.** Intel Macs, Windows, Linux and browser-based VS Code are unsupported. Readers can use the [browser verifier](https://nkunievsky.github.io/proof-of-human-work-verifier/) without installing the Mac extension.

| Component | Supported setup |
| --- | --- |
| Computer | Apple Silicon, native arm64 apps, macOS 15 or later |
| Editor | [Desktop VS Code](https://code.visualstudio.com/download) 1.85 or later, a trusted local project folder |
| Python | Native arm64 Python 3.12 and the [pinned packages](requirements.txt) |
| Publishing tools | MacTeX for LaTeX, Poppler for PDF rendering, Tesseract with English language data |
| Recording | Camera, permission in a local browser tab and an internet connection for signed timestamps |

The bundled proof tools are Apple Silicon binaries. The [prebuilt Python 3.12 package for chiavdf 1.2.4](https://pypi.org/project/chiavdf/1.2.4/#files) and the [supported Homebrew installation](https://docs.brew.sh/Installation#macos-requirements) set the macOS 15 minimum for these instructions. Check **Apple menu → About This Mac** for your chip and macOS version.

## What changed in 0.7.39

- New Mac editions count key presses, clicks, scrolls and drags across your focused VS Code window, including the integrated terminal and chat. The counter reads totals without capturing key values, commands or pointer coordinates.
- Visits shorter than 30 seconds can contribute to the activity estimate. A camera or focus interruption ends the current window.
- The existing time checkpoints now include salted commitments to activity counts. The extension encrypts the counts locally. Readers can verify that the score uses the committed counts. The proof cannot establish who generated the input or whether it concerned the paper.

**Upgrading?** Stop the old recording first. Install the new VSIX and run **Developer: Reload Window**. Existing editions retain the policy they started with. Open the [practice project](examples/first-session) in a fresh folder to test the new policy. To use editor-only events instead, disable `paperPresence.macInputCounts` before starting a new edition.

## Installation

1. **Install the desktop tools.** Install [Visual Studio Code](https://code.visualstudio.com/download), [MacTeX](https://tug.org/mactex/) for PDF compilation, and [Homebrew](https://brew.sh/) if needed. In Terminal, install Python, the PDF renderer and the English OCR engine.

   ```sh
   brew install python@3.12 poppler tesseract
   ```

2. **Install the pinned Python dependencies.** These commands create a dedicated environment under your user account and print the absolute path needed in step 4.

   ```sh
   workvenv="$HOME/.local/share/proof-of-human-work/venv"
   "$(brew --prefix python@3.12)/bin/python3.12" -m venv "$workvenv"
   "$workvenv/bin/python" -m pip install -r https://raw.githubusercontent.com/nkunievsky/proof-of-human-work-vscode/v0.7.39/requirements.txt
   "$workvenv/bin/python" -c 'import cv2, ezkl, chiavdf; print("Python environment ready")'
   printf '%s\n' "$workvenv/bin/python"
   ```

3. **Install the VSIX.** Download the [installer](https://github.com/nkunievsky/proof-of-human-work-vscode/releases/download/v0.7.39/proof-of-human-work-0.7.39.vsix). In VS Code press **⇧⌘P**, run **Extensions: Install from VSIX…**, and select the downloaded file. Reload the window if prompted. The [release](https://github.com/nkunievsky/proof-of-human-work-vscode/releases/tag/v0.7.39) includes SHA-256 checksums.

   <img src="docs/images/install.png" width="590" alt="VS Code command palette with Install from VSIX selected">

4. **Connect the environment.** In **Code → Settings → Settings**, search for `@id:paperPresence.pythonPath`. Paste the absolute Python path from step 2 into the **User** setting. Open your paper’s **folder**, then click **Proof of Human Work** in the Activity Bar. The Session sidebar should show **Start session**.

## Your first edition

<table><tr><td width="30%" valign="top"><img src="docs/images/session.png" alt="Session sidebar before recording starts" width="270"></td><td valign="top">

**1 · Prepare the paper.** Open your main LaTeX file. The [practice document](examples/first-session/main.tex) already includes the statement in an author footnote. Put a standalone English **Abstract** on page one, followed on that page by **Introduction**, **Background**, or **Overview**.

**2 · Record.** Click **Start session**, select the main file if prompted, and name the paper. Enable the camera on the local browser page, then return to the project in VS Code. Keep the tab open. Check the camera, liveness and editor indicators if time stays at zero.

**3 · Allocate.** Save your edits, stop the session, and choose **Create PDF and allocate time**. Follow the storage prompts. Choose a local destination for a private first run. Allow the proof stages to finish.

**4 · Verify.** Choose **Verify PDF and certificate**, then select the exported PDF and its matching certificate. The exported certificate contains all its proof files.

</td></tr></table>

### Check a published edition online

Readers can [verify a PDF and certificate](https://nkunievsky.github.io/proof-of-human-work-verifier/) or [compare two editions for overlapping allocations](https://nkunievsky.github.io/proof-of-human-work-verifier/#compare) in a browser. For a comparison, supply two certificates from the same registry. Add either PDF to check its document match. The report distinguishes a shared signed ancestor from time claimed by two distinct allocations.

### Put the time in an author footnote

Add the definition **before** `\begin{document}`. Place the statement where the reader should see it. Both snippets are available as copy buttons in the sidebar.

```tex
\providecommand{\PaperPresenceStatement}{Certified time pending.}
\author{Example Author\thanks{\PaperPresenceStatement{}}}
```

### Chain a revision

After finalizing, choose **Start next session** and record the revision. Save your changes and choose **Chain current version**. Select the predecessor and follow the provider, model and witness prompts. **This computer** is a personal test. **GitHub Actions** uses a GitHub-hosted witness and asks permission to set up a public launcher on first use. Your selected AI provider receives the consolidated manuscripts and may charge your API account. The certificate records the witness mode and model.

For GitHub publishing or the hosted witness, install Git and a current GitHub CLI, then authenticate with `gh auth login`. For the hosted witness, `gh attestation verify --help` should be available. Publishing targets a repository you can write to. The inline continuity protocol in this release allows 64 KiB for the complete serialized request and 16 KiB for the response. A pair of long manuscripts can exceed this limit. The proof tools may need network access for initial setup data.

### What to keep and what to share

| File | Use |
| --- | --- |
| `paper-with-proof.pdf` | The exact exported PDF to share and verify. Recompiling produces a different file. |
| `certificate.json` | Select this one file in the verifier. The PDF is optional for checking the certificate and required for checking the paper itself. |
| arXiv source ZIP and preview, when generated | Use the linked submission version when public URLs exist. A local preview contains local links. |
| Project and private registry data | Keep locally for future revisions. Publish through the extension’s export flow to select the public artifacts. |

The certificate distinguishes recorded presence from estimated activity. The new Mac profile uses system-wide event counters while the recording window has focus and the camera qualifies. It resets its baseline at observed interruptions. Very fast focus changes can affect attribution. The public schedule and totals can reveal work patterns. Camera evidence supports a qualifying face under the protocol. It does not identify the author or establish what they were thinking. Current camera-backed certificates can disclose recording minutes. External timestamp services receive commitments. Manuscripts go to the selected AI provider when you request a continuity comparison.

### If something looks wrong

- **No sidebar:** Open a trusted local folder. In the command palette, run **View: Open View…** and select the Proof of Human Work **Session** view.
- **Registry startup error:** Recheck the absolute Python path and run the import check above in Terminal. If upgrading, stop the old recording before reloading VS Code.
- **Camera tab closed or credit paused:** Stop and start the session to open a fresh local link. Enable the camera and return focus to the recorded VS Code window. Incomplete or unsupported minutes may be excluded.
- **PDF build or abstract error:** Compile the main `.tex` file independently, confirm that the first page meets the heading requirement, and check that `pdftoppm` and `tesseract` are installed.
- **Sharing failed after allocation:** Use **Publish PDF and Certificate** to retry sharing the finalized edition.

[Open the illustrated guide](docs/user-guide.pdf) · [Download release assets](https://github.com/nkunievsky/proof-of-human-work-vscode/releases/tag/v0.7.39) · [Report an installation issue](https://github.com/nkunievsky/proof-of-human-work-vscode/issues)
