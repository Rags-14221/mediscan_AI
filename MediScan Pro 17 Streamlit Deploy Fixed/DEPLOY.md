# Deploy MediScan AI Pro 17 on Streamlit Community Cloud

IMPORTANT: upload the CONTENTS of this zip to the ROOT of your GitHub
repo (app.py must be at the top level, NOT inside a subfolder).

1. GitHub repo -> delete any nested "MediScan AI Aurora Pro 17" folder.
2. Upload all files from this zip to the repo root. Commit.
3. share.streamlit.io -> your app -> Manage app -> Settings:
   - Main file path: app.py
   - Python version: 3.12 or 3.13
   - Secrets: MEDIX_API_KEY = "your-gemini-key"
4. Reboot the app. First build takes a few minutes.

requirements.txt here uses Cloud-compatible versions. The zip for
your Windows laptop keeps its own pinned requirements — do not mix
them: the laptop pins (pandas 3.1.2 etc.) do not exist for Streamlit
Cloud's Python and cause "Error installing requirements".
