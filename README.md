# Signal XY Plot for Kvaser CanKing

**Kvaser Americas · Example extension · Version 1.1.1**

Plot one decoded CAN signal against another in real time to explore their relationship. Choose independent X and Y signals and ranges, retain a configurable trace history, and optionally use a third signal to color the trace.

[![Download Signal XY Plot 1.1.1](assets/download-signal-xy-plot.svg)](https://github.com/Kvaser-Americas/signal-xy-plot/releases/download/v1.1.1/canking-signal-xy-plot-1.1.1.tgz)

**Click the green button to download the extension.** Save `canking-signal-xy-plot-1.1.1.tgz` and install it directly in CanKing using the steps below. You do not need to extract it, use Git, or install development tools.

> **Example software — provided as-is**
>
> This extension is provided **as-is, as an example**, without warranty or guaranteed technical support, updates, or bug fixes. You are responsible for evaluating, installing, configuring, testing, and maintaining it, and for determining whether it is suitable for your use. Review its licensing and limitations before use.

## Screenshot

![Signal XY Plot in Kvaser CanKing showing AccelLat on the X axis and EngineSpeed on the Y axis, with automatic ranges, a blue trace, and a highlighted newest point.](assets/signal-xy-plot.png)

*Example trace with a 2,000-point history limit and no color signal selected. The screenshot shows the measurement offline with the retained trace.*

## Requirements

- Kvaser CanKing 7 with extension installation and decoded DBC signal support.
- DBC definitions for the X and Y signals, loaded in the measurement setup.
- The applicable DBC database nodes connected to their CAN sources in CanKing.
- A running measurement with matching CAN traffic for live updates.
- A decoded third signal if you want value-based trace coloring.
- Appropriate Kvaser hardware and drivers when connecting to a physical CAN bus.

The screenshot shows CanKing 7.6.1. The included package documentation identifies CanKing API 7.5.1 as its development baseline and describes compatibility handling for a CanKing 7.5 timestamp issue. A minimum supported CanKing version has not been independently verified here.

## Install

1. Click **Download Signal XY Plot** above and save the `.tgz` file.
2. Open **Kvaser CanKing**.
3. Open the **More (…)** menu and choose **Extensions → Install**.
4. Select `canking-signal-xy-plot-1.1.1.tgz`.
5. Add or open the **Signal XY Plot** workspace view.
6. Load your DBC definitions in the measurement setup and connect the database nodes to the applicable CAN sources.
7. Select the **X signal** and **Y signal**, then start the measurement.

Keep the downloaded file in its original `.tgz` format. If the download button is unavailable, this version’s release attachment may not yet be published.

## Features

- **Independent signal selection:** Choose X and Y signals from the DBCs loaded in the measurement setup.
- **Independent axis ranges:** Use DBC limits by default or automatic ranging separately for either axis.
- **Optional third signal:** Color trace segments using a blue → cyan → amber → red gradient driven by another decoded signal.
- **Color range controls:** Choose DBC limits or automatic ranging for the color signal, with a live legend and latest-value display.
- **Range fallback:** Infer the raw signal range when a DBC declares unusable limits such as `[0|0]`.
- **Trace history:** Retain the newest 100, 500, 1,000, or 2,000 XY points.
- **Current values:** Show the latest X and Y values and highlight the newest point.
- **Clear trace:** Discard the retained trace and start a new observation.
- **More plot space:** Hide or show the complete settings panel.
- **Persistent settings:** Save all three signal selections, range modes, and trace length in the CanKing project.
- **Workspace resizing:** Repaint when a hidden workspace is restored or resized.

## Quick start

1. Select the signal for the horizontal axis under **X signal**.
2. Select the signal for the vertical axis under **Y signal**.
3. Leave each axis on its DBC limits, or choose **Auto range** to fit the retained trace points.
4. Choose a **Trace** history limit appropriate to the amount of recent activity you want to retain.
5. Start the measurement and watch the trace develop.
6. Optionally select a **Color signal** and choose its range mode. Use the legend to interpret the color scale.
7. Use **Clear trace** to start a fresh observation and **Hide settings** to give the plot more room.

## Understanding the plot

This is a signal-versus-signal plot: the horizontal axis is the selected X signal, not time. The trace can help you inspect patterns between two decoded values, while the highlighted newest point identifies the most recent displayed position.

Automatic ranges fit the points currently retained in the trace, so the displayed limits can change as new points arrive and older points leave the history. DBC ranges provide limits based on the signal definitions, with an inferred-range fallback when needed.

The optional color signal adds a third value to the display. Its gradient represents that value within the selected color range; red does not itself indicate an alarm. Without a color signal, the example screenshot shows a single-color trace.

The history limit is a number of points, not a fixed duration. Do not assume that separate CAN signals update simultaneously or that a visible relationship establishes causation; validate the decoding and timing for your application.

## Troubleshooting and limitations

**No signals available:** Confirm the required DBCs are loaded and their database nodes are connected to the correct CAN sources.

**No trace or no new points:** Confirm X and Y are selected, the measurement is running, and matching traffic is arriving. A retained trace alone does not confirm live data.

**Axes are difficult to read:** Try **Auto range** independently for X and Y, or check the DBC limits. Clear the trace if old operating conditions are stretching an automatic range.

**No color variation:** Confirm a color signal is selected and receiving data, then check its range and legend. A narrow value span within a broad DBC range can produce similar colors.

This is example software for self-service use. Results depend on DBC decoding, incoming traffic, signal update timing, selected ranges, and retained history. Validate your setup and conclusions for your application.

## Version 1.1.1

Adds a persistent **Hide settings / Show settings** control to collapse the configuration panel and give the plot more workspace.

Version 1.1.0 added optional third-signal trace coloring with DBC or automatic color ranges, a live legend, and latest-value display. Version 1.0.0 introduced independent X/Y selection and ranges.

## Feedback and product support

Where enabled, use this repository’s **Issues** tab to report problems or suggest improvements. Include your CanKing version, extension version, signal/range settings, and steps to reproduce the problem. A response or fix is not guaranteed. Do not include confidential databases, traffic, or customer data in public reports.

For general Kvaser product information, downloads, and support resources, visit [kvaser.com](https://kvaser.com). This does not imply support for this example extension.

## Distribution and licensing

This repository distributes a built CanKing extension package. The supplied package is marked `UNLICENSED` and does not include an open-source license or the original development source project. Public download availability does not itself grant an open-source license. No additional license permissions are granted by this README.

---

**Kvaser Americas** · [Kvaser website](https://kvaser.com) · [Kvaser Americas on GitHub](https://github.com/Kvaser-Americas)
