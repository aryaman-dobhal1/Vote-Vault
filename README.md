<img src="docs/banner.svg" width="100%" alt="Vote-Vault: online voting secured by face recognition">

# Vote-Vault

**Online voting where your face is the second factor.** Voters register with a webcam snapshot. To sign in they need their credentials **and** a live face match, and each session can vote only once per election. Elections run on a countdown with live tallies.

![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-server-000000?style=flat-square&logo=flask&logoColor=white)
![face_recognition](https://img.shields.io/badge/face__recognition-dlib%20encodings-7aa2ff?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-decode-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

## Flow

```text
Sign up ── webcam snapshot ──► stored reference face
Log in  ── email + password + live snapshot
              │
              ▼
   face_recognition: 128-d encoding of the live frame
   compared with the registered face ──► match? ──► session
              │
              ▼
Dashboard ─► election (countdown) ─► one vote per election ─► live tally
```

## Features

- **Face-verified login:** `face_recognition` (dlib) 128-dimension encodings, compared against the voter's registered face
- **Webcam capture in the browser,** sent to Flask as base64 and decoded with OpenCV
- **Timed elections** with a countdown, time-left progress and live vote counts (`/get-votes/<id>`)
- **One vote per election,** enforced server-side per session

## Run it

```bash
pip install flask flask-cors face_recognition opencv-python numpy
python server.py        # http://127.0.0.1:5000
```

`face_recognition` needs dlib. On Windows, the easiest route is a prebuilt dlib wheel, or install CMake and Visual C++ build tools first.

## Status and roadmap

This is a working prototype built to explore biometric authentication. Moving it toward production would mean:

- [ ] Hash passwords (bcrypt) and move users from files into a database
- [ ] Store face *encodings* instead of raw images, and add liveness detection against photo spoofing
- [ ] Tie "one vote" to the verified identity rather than the session, and persist votes
- [ ] Load the session secret from the environment

---

Built by [Aryaman](https://aryaman-dobhal.vercel.app), AI / ML Engineer · [More projects](https://github.com/aryaman-dobhal1)
