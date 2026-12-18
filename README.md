# Build an egocentric dataset for robotics

Preview how first-person recordings and sensor measurements become reviewed HDF5 episodes.

[Walkthrough](GUIDE.md) · [Interactive guide](https://editframe.com/docs/guides/pipelines/egocentric-data)

## Quick start

Use Node.js 24 and npm. You need an Editframe organization with [the dataset preview enabled](https://editframe.com/factory#contact). Hosted processing can incur charges.

```bash
git clone https://github.com/editframe/quickstart-egocentric-data.git
cd quickstart-egocentric-data
```

Set `EDITFRAME_TOKEN` in your terminal to the organization’s API key from the [Developers dashboard](https://editframe.com/resource/developers). Keep it out of browser code and Git.

Set `EDITFRAME_HOST` to your dataset-enabled preview installation. [Prepare your recording and sensor data](GUIDE.md#prepare-the-inputs) using [manifest.example.json](manifest.example.json). Replace the illustrative values and confirm permissions and masking before submission.

```bash
npm exec --package=@editframe/cli -- editframe pipelines create "Egocentric data" --definition egocentric-data.json --json
```

Use the returned `id` as `PIPELINE_ID` to [start a run](GUIDE.md#run-it). Inspect the contact sheet and alignment report before approving delivery of `episode.h5`.

## Adapt with a coding agent

> Read GUIDE.md and the [Editframe pipeline skill](https://github.com/editframe/skills/tree/main/editframe-pipelines). Adapt this example to my inputs. Show me how to verify the result. Ask before uploading media or starting a paid run.
