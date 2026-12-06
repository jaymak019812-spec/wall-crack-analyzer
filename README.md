# Wall Crack Analyzer

Wall Crack Analyzer is a Streamlit app for photo-based wall crack screening.
Upload or capture a photo, inspect it in an interactive 3D viewer, and download
a PDF with the suggested crack type, severity, and practical next steps.

## What the app does

- **Capture or upload a photo.** Add a wall photo and record the wall material
  for the report.
- **Inspect the photo.** Rotate, zoom, and pan the 3D wall preview. Switch to
  the original 2D photo or explore an illustrative wall cross-section.
- **Review the findings.** See the suggested crack type, severity,
  classification confidence, and scores for other patterns.
- **Download a PDF report.** Save the submitted photo, possible causes,
  monitoring guidance, and a numbered checklist. The checklist explains what
  to document and share when the app recommends a professional assessment.
- **Explore the reference guide.** Compare common crack patterns and read about
  the signs associated with each one.

The screening engine covers eight crack categories, including hairline,
vertical settlement, stair-step, horizontal, diagonal, map cracking, and
thermal movement. The 3D surface shading and wall layers are illustrative.

## Run locally

From the repository root, run the following commands in a Python environment.

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Open the local address printed by Streamlit. For deployment, use `app.py` as
the Streamlit entry point and include the project files and
`.streamlit/config.toml`.

## How the analysis works

The app runs inference on the machine hosting Streamlit. It uses image
processing and geometric rules to examine crack patterns, and can use a locally
trained MobileNetV3 classifier when the checkpoint passes the validation
threshold. No external vision API key is required.

The training and evaluation scripts are optional. With a labelled dataset in
`Sample_Images/`, run `python train_model.py` to train a checkpoint or
`python evaluate_model.py` to review model performance.

### Uploaded photos

The trained-model workflow can save photos associated with predictions at or
above 95% confidence under `data/candidate_uploads/` for later offline
retraining. Keep that directory out of public repositories. A hosted deployment
processes uploaded photos on the host server.

## Project structure

| File | Role |
| --- | --- |
| `app.py` | Streamlit interface, screening pipeline, and findings |
| `wall_viewer.html` | Interactive 2D and 3D photo preview |
| `inspection.css` | Interface styles and responsive layout |
| `inspection_report.py` | PDF report generation |
| `crack_ml.py` | Local model inference and training candidate collection |
| `train_model.py` and `evaluate_model.py` | Model training and evaluation |
| `.streamlit/config.toml` | Streamlit theme |

## Screening guidance

The app provides an initial assessment from a photo. Classification confidence
describes the suggested pattern match. A qualified structural engineer can assess
structural safety on site.

## License

MIT License
