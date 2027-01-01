<div align="center">

# Proof of Human Work

**Record a writing session. Allocate its time to an edition. Give readers a verifiable PDF.**

![Apple Silicon only](https://img.shields.io/badge/Apple%20Silicon-only-25635A) ![macOS 15 or later](https://img.shields.io/badge/macOS-15%2B-25635A) ![VS Code](https://img.shields.io/badge/VS%20Code-1.85%2B-1769A6) ![Version](https://img.shields.io/badge/preview-0.7.70-6A4E85)

[**Download the VS Code extension**](https://github.com/nkunievsky/proof-of-human-work-vscode/releases/download/v0.7.70/proof-of-human-work-0.7.70.vsix) &nbsp;·&nbsp; [**Online verifier**](https://nkunievsky.github.io/proof-of-human-work-verifier/) &nbsp;·&nbsp; [**Illustrated user guide (PDF)**](docs/user-guide.pdf) &nbsp;·&nbsp; [**Practice project**](examples/first-session)

</div>

Proof of Human Work adds a **Session** sidebar to desktop VS Code. While you edit, a local browser tab handles the camera and the extension tracks activity in your project. When you allocate time, the extension builds a PDF and a certificate tied to that edition. A later revision can request continuity with an earlier one.

The [illustrated user guide](docs/user-guide.pdf) walks through **all five storage options on pages 4–8** and **version chaining on pages 9–13**. See **pages 14–16 for default and custom LaTeX comments**, page 18 for arXiv, and page 19 for verification. [Download the PDF](https://raw.githubusercontent.com/nkunievsky/proof-of-human-work-vscode/main/docs/user-guide.pdf) to use its clickable contents.

> **Upgrading from 0.7.67 or earlier?** Finish any exports in the old version first. Save your edits, stop recording and close the camera tab. Install the new VSIX and run **Developer: Reload Window**. If an older registry is still running, save your work and restart your Mac. The Python packages are unchanged since 0.7.64. For older installations, repeat step 2.
>
> **Start fresh with MiniFASNet V2.** Choose **Start session → Start a new paper…** and select the same main file, or use a fresh practice folder. Keep your existing project and registry files. Time recorded with the old camera model cannot carry over. The current verifier rejects certificates and revision histories that use the old camera format.

## System requirements

**The recording extension requires an Apple Silicon Mac (M1 or newer) running macOS 15 Sequoia or later.** Intel Macs, Windows, Linux and browser-based VS Code are unsupported. Readers can use the [browser verifier](https://nkunievsky.github.io/proof-of-human-work-verifier/) without installing the Mac extension.

| Component | Supported setup |
| --- | --- |
| Computer | Apple Silicon, native arm64 apps, macOS 15 or later |
| Editor | [Desktop VS Code](https://code.visualstudio.com/download) 1.85 or later, a trusted local project folder |
| Python | Native arm64 Python 3.12 and the [pinned packages](requirements.txt) |
| Publishing tools | MacTeX for LaTeX. Poppler and Tesseract support older abstract checks. |
| Recording | Camera, permission in a local browser tab and an internet connection for signed timestamps |

The bundled proof tools are Apple Silicon binaries. The [prebuilt Python 3.12 package for chiavdf 1.2.4](https://pypi.org/project/chiavdf/1.2.4/#files) and the [supported Homebrew installation](https://docs.brew.sh/Installation#macos-requirements) set the macOS 15 minimum for these instructions. Check **Apple menu → About This Mac** for your chip and macOS version.

## Installation

1. **Install the desktop tools.** Install [Visual Studio Code](https://code.visualstudio.com/download), [MacTeX](https://tug.org/mactex/) for PDF compilation, and [Homebrew](https://brew.sh/) if needed. In Terminal, install Python, the PDF renderer and the English OCR engine.

   ```sh
   brew install python@3.12 poppler tesseract
   ```

2. **Install the pinned Python dependencies.** These commands create a dedicated environment under your user account and print the absolute path needed in step 4.

   ```sh
   workvenv="$HOME/.local/share/proof-of-human-work/venv"
   "$(brew --prefix python@3.12)/bin/python3.12" -m venv "$workvenv"
   "$workvenv/bin/python" -m pip install -r https://raw.githubusercontent.com/nkunievsky/proof-of-human-work-vscode/v0.7.70/requirements.txt
   "$workvenv/bin/python" -c 'import cv2, ezkl, chiavdf, aiortc, aioice; print("Python environment ready")'
   printf '%s\n' "$workvenv/bin/python"
   ```

3. **Install the VSIX.** Download the [installer](https://github.com/nkunievsky/proof-of-human-work-vscode/releases/download/v0.7.70/proof-of-human-work-0.7.70.vsix). In VS Code press **⇧⌘P**, run **Extensions: Install from VSIX…**, and select the downloaded file. Reload the window if prompted. The [release](https://github.com/nkunievsky/proof-of-human-work-vscode/releases/tag/v0.7.70) includes SHA-256 checksums.

   <img src="docs/images/install.png" width="590" alt="VS Code command palette with Install from VSIX selected">

4. **Connect the environment.** In **Code → Settings → Settings**, search for `@id:paperPresence.pythonPath`. Paste the absolute Python path from step 2 into the **User** setting. Open your usual **research workspace**, then click **Proof of Human Work** in the Activity Bar. The Session sidebar checks your setup before you start.

### Check for missing requirements

<table><tr><td width="35%" valign="top"><img src="docs/images/setup.png" width="270" alt="Example setup report for a Mac missing Python, pdfLaTeX and GitHub CLI"></td><td valign="top">

Open **Session** in a trusted local workspace. Expand **Setup** or run **Proof of Human Work: Check Setup** from the Command Palette. The example shows a Mac missing Python, pdfLaTeX and GitHub CLI.

**Recording and export** lists platform, Mac Input Counts, Python, package, timestamp tool, LaTeX and proof tool issues. If Python cannot run, complete steps 1, 2 and 4 above, then choose **Check setup again** to see the package list.

**Optional features** lists dependencies for GitHub, Direct WebRTC, arXiv or older certificates. You can record and save locally without GitHub.

The check runs locally. It installs nothing, changes no settings and never opens the camera. Camera permission, network access and GitHub sign-in are checked when you use those features.

</td></tr></table>

## Work with code and a manuscript in the same window

Open the full workspace in VS Code. Click **Start session** and select the main LaTeX file, even if it is several folders deep. While the camera and focus checks pass, activity in this window can include writing code, using the terminal and working in chat. Editing a separate script or generating an unrelated dataset leaves the manuscript snapshot unchanged.

For example, if you select `manuscript/main.tex`, the reader files for the first edition appear here.

```text
research/
├── code/
├── data/
└── manuscript/
    ├── main.tex
    ├── references.bib
    └── Proof of Human Work/
        └── main - Version 1/
            ├── paper-with-proof.pdf
            └── certificate.json
```

Keep figures, included sections and local styles inside the main file’s folder or its subfolders. Use literal paths relative to that folder. For a bibliography, run BibTeX or Biber first and keep the matching `.bbl` beside the main file. For example, `main.tex` uses `main.bbl`. Computed paths, parent-directory references and symlinks are unsupported.

The 64 MiB and 2,000 file limits apply only to the manuscript and its supported inputs. The size of the rest of the workspace does not matter. The private `.presence-output/` and shared recording metadata in `.paper-presence/` sit beside the main file for new registrations. Keep both out of public repositories.

## Your first edition

<table><tr><td width="30%" valign="top"><img src="docs/images/session.png" alt="Session sidebar before recording starts" width="270"></td><td valign="top">

**1 · Prepare the paper.** Open your main LaTeX file. The [practice document](examples/first-session/main.tex) already includes the statement in an author footnote. Compile the main file with pdfLaTeX. New editions do not require an English abstract or specific headings.

**2 · Record.** Click **Start session**, select the main file if prompted, and name the paper. Enable the camera on the local browser page, then return to the project in VS Code. Keep the tab open. Check the camera, liveness and editor indicators if time stays at zero.

**3 · Allocate.** Save your edits, stop the session, and choose **Create PDF and allocate time**. For a first trial, select **Save beside the manuscript** in an unshared folder. If the paper has no visible statement, choose whether to add one. Wait for the proof stages to finish and select **Show files**.

**4 · Verify.** Choose **Verify PDF and certificate**, then select the exported PDF and its matching certificate. The exported certificate contains all its proof files.

</td></tr></table>

### Read the session counter

<table><tr><td width="33%" valign="top"><img src="docs/images/focus.png" width="270" alt="Example session showing 6 minutes 45 seconds eligible and 8 of 9 focused minute checks passed"></td><td valign="top">

**Eligible time** includes receipt-backed and pending seconds. In this example, the recorder logged 7m 15s and excluded 30s. Of the 6m 45s still eligible, 45s await confirmation.

**Minute checks in focus** counts a scheduled camera check only when the recorded VS Code window had focus for all three samples. Here, 8 of 9 checks passed. Use the time counter to see how many seconds count. A check can cover a minute in which you worked for only a few seconds.

**Live check** describes the latest camera samples. YuNet looks for a face at least 64 pixels wide and tall at a detection score of 0.70 or above. MiniFASNet V2 screens for liveness locally at a score of 0.80 or above. All three samples must pass. A later live pass cannot restore a minute that failed.

While the camera is running, scheduled checks continue when you switch apps. Time stops accruing outside the project window. A failed check can still exclude seconds recorded in the same minute, even when the check is omitted from the focused ratio. The sidebar lists excluded seconds separately.

</td></tr></table>

### Check a published edition online

Open [Verify a certificate](https://nkunievsky.github.io/proof-of-human-work-verifier/) and select the exported PDF and `certificate.json`. **Those two files are enough for a new export.** The verifier uses the included public key to check the signature, proofs and PDF match. A valid signature alone cannot tell you who owns that key.

- **Authors** can run **Proof of Human Work: Export Issuer Public Key** on the Mac that issued the certificate. Share only `registry-public-key.json` through a separate channel, such as your institutional profile. Keep the registry folder private.
- **Readers** can open [Authenticate issuer](https://nkunievsky.github.io/proof-of-human-work-verifier/#authenticate) and select that independently obtained key along with the certificate and PDF. A mismatch stops verification.
- **Earlier single-file exports** without an embedded key can be upgraded after this check. Choose **Download self-contained certificate** and keep it with the same PDF. This preserves the signed evidence and requires no new recording.

To [compare allocations](https://nkunievsky.github.io/proof-of-human-work-verifier/#compare), supply two certificates from the same registry. Add either PDF to check its document match. The report distinguishes a shared signed ancestor from time claimed by two distinct allocations. Strict comparisons also require independently obtained recording credentials.

### Put the time in an author footnote

Add the definition **before** `\begin{document}`. Place the statement where the reader should see it. Both snippets are available as copy buttons in the sidebar.

```tex
\providecommand{\PaperPresenceStatement}{Certified time pending.}
\author{Example Author\thanks{\PaperPresenceStatement{}}}
```

The default comment reports total recorded presence and estimated active work across the linked versions. It states the coverage when the model assessed only part of that time. A first edition needs no AI comparison. On a revision the model and witness refer to the latest link.

<img src="docs/images/footnote.png" alt="Example author footnote showing one hour of recorded presence across two versions, 48 minutes of estimated active work and a GitHub-hosted witness" width="680">

### Write your own comment

Choose **Customize LaTeX comment… → Editable comment template** in the sidebar and paste the block once in the preamble after `\documentclass`. Edit the wording in `\PaperPresenceCustomStatement`. Keep the original `\PaperPresenceStatement{}` in the author footnote. The template appends the certificate link automatically. [Try the complete example](examples/custom-comment/main.tex).

```tex
% Paste in the preamble. Place \PaperPresenceStatement{} in the paper.
% Edit the wording below. Proof of Human Work appends the certificate link.
\providecommand{\PaperPresenceStatement}{Certified time pending.}
\newcommand{\PaperPresenceCustomStatement}{%
  We recorded \PaperPresenceTotalRecordedTime{} on this manuscript%
  \PaperPresenceIfActive{, including an estimated
    \PaperPresenceTotalActiveTime{} of active work}{}.%
  \PaperPresenceIfChained{ The latest continuity check used
    \PaperPresenceModel{} with a \PaperPresenceWitness{}.}{}%
}
```

The same menu lets you copy individual macros.

| Macro | What readers see |
| --- | --- |
| `\PaperPresenceTotalRecordedTime{}` | Recorded presence across the current edition and its certified ancestors |
| `\PaperPresenceTotalActiveTime{}` | Sum of estimated active work across those editions |
| `\PaperPresenceTotalModeledTime{}` | Duration the activity model assessed |
| `\PaperPresenceVersionCount{}` | Number of versions in this history |
| `\PaperPresenceModel{}` and `\PaperPresenceModelID{}` | Readable model name and exact returned identifier for the latest check |
| `\PaperPresenceWitness{}` | GitHub-hosted, author-controlled local, or designated independent witness |
| `\PaperPresenceRecordedTime{}`, `\PaperPresenceEstimatedTime{}`, `\PaperPresenceModeledTime{}` | Recorded, estimated active and modeled time for this edition alone |

`\PaperPresenceIfChained{yes}{no}` hides the comparison sentence on a first edition. `\PaperPresenceIfActive{yes}{no}` handles missing estimates. Outside the template, copy **Draft definitions for individual macros** into the preamble and include `\PaperPresenceProofLink{}` in the text yourself. Ordinary drafts display placeholders. Changing the wording in a later edition leaves earlier signed PDFs intact.

### Chain a revision

1. In the same project, choose **Start next version** and **Continue … as the next version**. Record the revision and save your changes.
2. Choose **Chain current version** and select the predecessor by date and edition ID. This command also creates the PDF and allocates the new time. If you already clicked **Create PDF and allocate time**, choose **Carry forward time from…** to reach the same workflow.
3. Choose a witness. For the [online verifier](https://nkunievsky.github.io/proof-of-human-work-verifier/), choose **GitHub Actions** for every link. **Direct WebRTC** supports Files delivery. **Cloudflare** supports Files and inline delivery. First use can prompt you to create a public witness repository. **This computer** is for personal tests. **Independent notary** requires an operator and a verifier configured to trust its key.
4. Choose Google Gemini, OpenAI or Anthropic Claude. Enter your provider API key and select an eligible model from your account. The provider can read both consolidated LaTeX manuscripts, including source comments, and may charge for each comparison. The certificate records the model and witness.
5. For long manuscripts choose **Gemini Files**, **OpenAI Files** or **Claude Files**. For short manuscripts you can choose **Inline LaTeX** when available. If prompted, approve creating the public witness repository or installing its workflow only after reviewing the disclosure.
6. Choose where to save the pair. You can use GitHub Actions as the witness and still save the PDF locally. Verify the new PDF and certificate together.

For GitHub publishing or the hosted witness, install Git and a current GitHub CLI, then authenticate with `gh auth login`. For the hosted witness, `gh attestation verify --help` should be available. Publishing targets a repository you can write to. The inline continuity protocol in this release allows 64 KiB for the complete serialized request and 16 KiB for the response. A pair of long manuscripts can exceed this limit. The proof tools may need network access for initial setup data.

**Direct WebRTC** needs outbound UDP and permission to manage GitHub Actions secrets in the witness repository. The GitHub runner and Google’s STUN service see your public IP. The extension temporarily stores connection details in an Actions secret. It checks connectivity before uploading manuscripts and may try a second runner. If your network blocks UDP, choose **GitHub Actions · Cloudflare** for a new comparison.

| Files option | What the witness checks |
| --- | --- |
| Gemini Files | Five exchanges check Google’s file hashes before and after a judgment referencing those uploads. This relies on Google keeping the contents stable throughout. |
| OpenAI Files (experimental) | Five exchanges check the uploads, request a hash check in an OpenAI Agents environment, confirm reported readiness and obtain a judgment on the uploads. The verifier relies on OpenAI reporting readiness only after both checks succeed. |
| Claude Files (experimental) | Four exchanges check the prescribed hosted command, its output hashes, the two file copies and a judgment referencing those copies. This relies on Anthropic preserving the copies. |

Both manuscripts must fit the model’s context. OpenAI Files and Claude Files also limit each consolidated manuscript to 8 MiB. The provider receives the full texts. The certificate can reveal file IDs, sizes and evaluation dates. The extension requests deletion afterward, but hosted copies may persist until expiry. Workspace setup, tool use and judgments can carry separate charges. Review the comparison count and any failed step before choosing **Retry**. A new attempt may incur new charges.

### Where to save

| Option | Result |
| --- | --- |
| Save beside the manuscript | The two reader files under `Proof of Human Work/main - Version 1/` for a first edition of `main.tex` |
| Save an additional local copy… | The same PDF and certificate beside the manuscript and in a second folder you choose |
| Link to a certificate on my website | Upload the exported certificate unchanged and paste its direct HTTPS URL |
| Upload certificate to GitHub Gist | An unlisted certificate accessible to anyone with its link. The PDF stays local. |
| Publish PDF and certificate to a GitHub repository | Both files go to the target repository’s default branch. Readers need access. |

For GitHub, choose a repository, then accept the suggested folder name or enter a name such as `Labor Markets v2`. Use a different folder for each edition. Choose **Open both files on GitHub** to see `paper.pdf` and `certificate.json` together under `papers/Labor Markets v2/`. The PDF links to the first commit, which contains only the certificate. The second commit adds the PDF.

Each successful export saves the pair beside the main file, including when you publish online. A suffix such as `Version 1 (2)` protects an existing folder. Only chaining adds an edition to the signed history. Keep `.presence-output/` private. It can contain the source archive and proof material and may still sync to cloud storage.

### What to keep and what to share

| File | Use |
| --- | --- |
| `paper-with-proof.pdf` | The exact exported PDF to share and verify. Recompiling produces a different file. |
| `certificate.json` | Select this one file in the verifier. The PDF is optional for checking the certificate and required for checking the paper itself. |
| arXiv source ZIP and preview, when generated | Use the linked submission version when public URLs exist. A local preview contains local links. |
| Project and private registry data | Keep locally for future revisions. Publish through the extension’s export flow to select the public artifacts. |

### Privacy and interpretation

New recordings use aggregate Mac event counters while the camera qualifies and the project window has focus. Keep **Mac Input Counts** enabled. The estimate covers activity throughout that window, including terminals and chat. Input counts and camera images stay local. These checks cannot establish who was present, whether the person was concentrating, or who generated the input.

The current profile hides the exact recording dates and minutes in the exported certificate. It exposes the issuance day, totals, relative activity schedule, exclusions and overlap markers. Older certificates may reveal recording times. Timestamp providers receive checkpoint digests. A GitHub witness uses a public workflow with public run metadata. You can still keep the PDF local.

### If something looks wrong

- **No sidebar.** Open a trusted local folder and use **View: Open View… → Session** under Proof of Human Work.
- **Face detected but time is paused.** Check that the recorded VS Code window has focus. Keep your face in view with even lighting. A missed face in any one sample can affect the minute.
- **Camera tab closed.** When frames stop, select **Reopen camera** in the same sidebar, then **Enable camera** in the new tab.
- **Slow export.** Leave VS Code open. Check the progress message. Background time proofs and parallel proving are configurable in **Recording settings**.
- **Source changed.** Resume this edition, save the current inputs while recording and stop before allocating.
- **Sharing failed after allocation.** Run **Publish PDF and Certificate** on the finalized edition to retry delivery without allocating again.

[Open the illustrated guide](docs/user-guide.pdf) · [Download release assets](https://github.com/nkunievsky/proof-of-human-work-vscode/releases/tag/v0.7.70) · [Report an installation issue](https://github.com/nkunievsky/proof-of-human-work-vscode/issues)
