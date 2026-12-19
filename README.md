# SnapClass – Attendance Management System

A web app where teachers take attendance from a class photo or a voice recording, and students enroll with their face. Built with Python, Streamlit and Supabase.

**Live demo:** <https://snapclass-attendance-system-jupcepnnehz4wdb8soo5.streamlit.app/>

![Home screen](screenshots/home.png)

## Features

**Teachers**
- Register and log in (passwords hashed with bcrypt)
- Create subjects and share a join link or QR code
- Take attendance from one or more class photos (face recognition) or from a voice recording
- Review the detected students before saving, then edit if needed
- View attendance records per subject

**Students**
- Register with a face photo (voice sample optional)
- Log in with face recognition
- Enroll in a subject using its code, QR code or link
- View their subjects and attendance

## How it works

1. A student registers and the app stores a face embedding (and optionally a voice embedding) in the database.
2. The teacher uploads class photos. The app finds faces and compares them with the enrolled students of that subject.
3. The teacher reviews the result and confirms. Present and absent students are saved in `attendance_logs`.

Face and voice recognition use pretrained models. No model is trained from scratch.

## Tech stack

| Area | Tools |
|---|---|
| App / UI | Python, Streamlit |
| Database | Supabase (PostgreSQL) |
| Face recognition | dlib, face_recognition_models, scikit-learn |
| Voice recognition | Resemblyzer, librosa |
| Security | bcrypt |
| Extras | segno (QR codes) |

## Project structure

```
app.py                     # entry point
src/
  components/              # dialogs, header, footer, cards
  database/                # Supabase client and queries
  pipelines/               # face and voice recognition
  screens/                 # home, student and teacher screens
  ui/                      # shared styling
```

## Database tables

`teachers`, `students`, `subjects`, `subject_students`, `attendance_logs`

## Run locally

Requires **Python 3.12**.

```bash
git clone https://github.com/abhishek1514/snapclass-attendance-system.git
cd snapclass-attendance-system
python -m venv venv
venv\Scripts\activate        # Windows
pip install -r requirements.txt
```

On Windows, `resemblyzer` may fail because of `webrtcvad`. In that case install it like this:

```bash
pip install torch scipy webrtcvad-wheels
pip install --no-deps resemblyzer
```

Create `.streamlit/secrets.toml`:

```toml
SUPABASE_URL = "https://YOUR-PROJECT-ID.supabase.co"
SUPABASE_KEY = "your-supabase-secret-key"
```

Create the five tables in your Supabase project, then run:

```bash
streamlit run app.py
```

## Deployment

Deployed on Streamlit Community Cloud with Python 3.12. `SUPABASE_URL` and `SUPABASE_KEY` are added in the app's Secrets settings.

## Limitations

- No liveness detection, so a printed photo of a student could be accepted.
- Accuracy depends on photo quality, lighting and face angle.

## Future improvements

- Liveness detection
- CSV export of attendance
- Low-attendance alerts

## Credits

Developed by **Abhishek Babu** 
