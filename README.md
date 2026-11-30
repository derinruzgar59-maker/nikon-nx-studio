<div align="center">

# 📸 Nikon NX Studio — RAW Photo Workflow Media Editor

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://derinruzgar59-maker.github.io/nikon-nx-studio/)

[![ps](https://img.shields.io/badge/Ps-Installer-06b6d4?style=social&labelColor=0d1117)]() [![pulls](https://img.shields.io/badge/Pulls-312K-22d3ee?style=social&labelColor=0d1117)]() [![win](https://img.shields.io/badge/Win-Windows_10_%7C_11-0891b2?style=social&labelColor=0d1117)]() [![status](https://img.shields.io/badge/Status-Verified-2ea44f?style=social&labelColor=0d1117)]()

</div>

---

Nikon Nx Studio turns a folder of NEF and NRW frames into a fluid visual workspace, where exposure, color, and noise adjustments stack non-destructively beside each original and previews render fast enough to keep your culling rhythm intact. Its sidecar-driven browser and asynchronous export queue let you shape a shoot from first pass to final JPEG or 16-bit TIFF without ever leaving the timeline of your edit. Built for Windows 10 and 11, the tool pairs Nikon's own RAW demosaic path with a metadata panel, rating filters, and lens correction profiles that snap into place per lens ID. Think of it as an openly accessible darkroom bench: approachable for a first session, deep enough for a full delivery.

## 📋 System Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Sidecar-first editing**, every exposure, color, and noise adjustment lands in a companion file beside the original, so your NEFs stay pristine and re-editable months later.
- **Native Nikon RAW decode**, NEF and NRW containers open at full bit depth through the vendor demosaic path, with Picture Control rendering that matches what the camera previewed.
- **Live preview canvas**, GPU-accelerated rendering keeps the loupe responsive while you drag sliders, with a before/after toggle for honest comparisons.
- **Batch export pipeline**, queue hundreds of frames for JPEG or 16-bit TIFF output and keep culling in the browser while the renderer drains in the background.
- **Lens correction profiles**, distortion, vignetting, and chromatic aberration maps apply automatically per lens ID from the built-in database.
- **Split noise reduction**, luminance and chroma smoothing move independently, so high-ISO frames keep texture where it matters and lose the grain where it doesn't.
- **Local adjustment points**, place color control points to lift exposure or saturation in one region without layer documents or mask painting.
- **Rating and metadata filters**, sort by stars, capture time, body, or keyword across folders to surface keepers fast.
- **Watched-folder handoff**, set a tether destination and incoming frames appear with your preset already applied, ready for review.
- **Workspace memory**, panel layout, recent folders, and preview cache persist between sessions so the morning starts where the night ended.

## How it works

Nikon Nx Studio treats the RAW file as a sealed negative and every adjustment as a note scribbled on a transparent overlay. Nothing you do in the develop panel rewrites a single pixel of the original NEF or NRW; instead, the app records each slider position, mask shape, and color point into a companion sidecar that sits beside the file like a recipe card tucked into a cookbook. Reopen the folder tomorrow and the card is read back, the overlay rebuilt, and your edits reappear exactly where you left them.

The visual spine of the app is the browser, a contact-sheet grid that renders each frame through Nikon's own demosaic engine. Thumbnails sharpen as you scroll, star ratings and color labels accumulate like marginalia, and the loupe view toggles between the edited render and the untouched original with a single keystroke so you can judge the distance you have traveled. When a frame earns a closer look, the develop workspace opens a live preview pipeline: exposure and white balance move first, tone curves and color control points layer on top, and luminance and chroma noise reduction work in parallel lanes so high-ISO grain smooths without smearing fine texture.

Because edits are instructions rather than pixels, the same sidecar that drives the screen also drives the export queue. Select a batch, choose JPEG for the share folder or 16-bit TIFF for the print lab, and the queue renders each frame asynchronously while the browser stays live underneath, ready for more culling. Color space, bit depth, and sharpening travel with the job, so a wedding gallery and a fine-art print run can leave the machine side by side without stepping on each other's settings.

## Workflow

Start in the browser: point Nikon Nx Studio at a folder of NEF or NRW frames and let the thumbnail grid fill in. Rate, flag, and filter as the previews resolve, so the keepers surface before you ever open a full-size render. Double-click a frame to enter the edit workspace, where the histogram, picture control, and sidecar-backed adjustment panels sit beside the image.

Shape the look in layers of intent. Set exposure and white balance first, then reach for tone curves and color control points to pull the eye where it belongs. Push the noise reduction stack on high-ISO frames, letting luminance and chroma smoothing work separately so detail survives. Every move writes to a companion sidecar, so the original RAW stays pristine and any edit is a round trip away from its before state.

When a look lands, copy it forward. Apply the current preset to a selection straight from the grid, or paste adjustments from the previous frame to keep a session visually coherent. Use the before-and-after toggle to sanity-check the grade against the untouched decode.

Finish in the export queue. Choose JPEG for sharing or 16-bit TIFF for print, pick the target color space, and send the selection to drain asynchronously while you keep culling. For repeatable runs, hand the same job to the NXCLI helper so a folder of deliverables renders on a schedule without touching the interface.

## FAQ

### Can I move my catalog between machines without losing the edits I've painted in?

Absolutely. The sidecar-first design travels well: copy the per-user preferences folder to the new workstation and your workspace layout, recent folders, and preview scratch follow along. Keep sidecars beside originals for portability, or mirror them into a dedicated folder when the source media is read-only. On first launch the browser rebuilds thumbnails on its own schedule, so give a large session a few minutes to repaint before judging performance.

### Do the browser and the command helper fight over the same files?

They share the same thumbnail database, so the two coexist but not silently. Queue a large batch while the browser sits idle and let the export drain before you resume heavy culling; concurrent rendering into the same output folder is not supported and will surface as stalled progress bars. Schedule long jobs for the quiet hours and the two work in harmony.

### What happens to my adjustments when I move up to a newer build?

Sidecars written by earlier releases are read on first open and repainted into the current schema the moment you save. Before a major version jump, duplicate your sidecar folders somewhere safe; once a frame has been saved in the newer format, stepping backward is not supported, so the backup is your undo button.

### Can I share a finished look across an entire shoot?

Yes. Build a development preset once, then stamp it across a selection with a single keystroke or hand it to the batch importer by name. Stack it with per-frame color control points for local moves, and the sidecar keeps both the global recipe and the local brushwork separate and editable. For a full delivery set, save the recipe and let the export queue apply it while you keep culling the next card.

### Why do previews sometimes lag behind my slider drags?

Rendering fidelity and interactivity pull in opposite directions. Drop preview quality to Draft on integrated graphics, or switch hardware acceleration off when older drivers paint blocky artifacts; the loupe repaints at full fidelity the moment you pause. If a folder feels sluggish, clear the preview scratch and let one session's thumbnails rebuild, then raise the cache ceiling on a roomy SSD.

### Is there a way to keep a shoot's look consistent from import to print?

Lock the workflow in layers: a named preset on ingest, a default output color space for screen, and 16-bit TIFF for the print path. Let the batch importer apply the preset as frames arrive from a watched folder, so the culling view and the delivered file share one visual language from the first frame to the final proof.

## License

This project ships under the MIT License, and the practical side of that is simple: the canvas is yours. You can view the source, study how the RAW pipeline stitches sidecars to originals, fork the workspace layout, and fold it into your own delivery tooling. The only condition we ask is that the copyright line and permission text travel with any substantial copy of the code, so the lineage stays visible. Think of it as attribution baked into the frame rather than a watermark stamped on top.

The short version, in workflow terms:

- **Open canvas**, read, compile, and run the editor on as many machines as your studio needs, whether that is one retoucher's laptop or a lab bench of six stations.
- **Remix the pipeline**, modify the source, add camera profiles, or rebuild the export queue around your own naming conventions.
- **Ship your variant**, distribute your modified build, provided the original notice travels alongside it.
- **No warranty line**, the software comes as-is, without guarantees of merchantability or fitness for a particular shoot. Test on a copy of your catalog before you push it to the whole session.

If you are an admin rolling this out across a department, the MIT terms mean you do not need to negotiate per-seat paperwork or route a request through legal just to image a lab machine. Keep the notice file in the install directory, document any local modifications in a changelog next to it, and you are compliant. If you patch the browser to sort differently, note it. If you swap in a custom lens database, note it. Visible lineage makes future upgrades, and future handoffs to a new IT owner, far less painful.

For contributors sending changes back upstream, the same terms apply to your patch: by submitting, you agree it can be distributed under this license. There is no separate contributor agreement to chase. Keep pull requests focused, one behavior per change, and include a short before-and-after note so the review stays fast.

One practical reminder for commercial print workflows: the license covers the software, not the photographs. Your NEFs, your sidecars, and your exported TIFFs remain entirely yours, governed by whatever contract you signed with the client. This project never claims a stake in the frames that pass through it.