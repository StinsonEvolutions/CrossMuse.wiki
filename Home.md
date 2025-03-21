# CrossMuse

**CrossMuse** is an open-source Python project that lets you experience your favorite playlists in a whole new way—by playing crossfading clips of songs in a seamless DJ mix. The project downloads (and locally caches) songs from a provided playlist JSON file, dynamically processes random clips (with configurable crossfade and clip length settings), and begins playback once a set prefill time is reached.

---

## Table of Contents
- [Overview](#overview)
- [Why CrossMuse?](#why-crossmuse)
- [Functionality & How It Works](#functionality--how-it-works)
- [Usage Tips](#usage-tips)
- [Running Locally](#running-locally)
- [Packaging into a Binary](#packaging-into-a-binary)
- [Contributing, Reporting Bugs & Suggesting Features](#contributing-reporting-bugs--suggesting-features)
- [Legal Disclaimer](#legal-disclaimer)
- [About yt_dlp](#about-yt_dlp)

---

## Overview

CrossMuse is a Python application designed to transform how you preview playlists. It downloads songs (using yt_dlp for accessing YouTube Music content), processes them into short, crossfaded clips, and plays them back in the playlist’s order. Playback kicks in once enough audio data has been pre-buffered, and each song clip is processed in real time so that you always hear a fresh mix.

---

## Why CrossMuse?

While many streaming services (like Spotify) offer limited crossfade functionality, CrossMuse is built for those who want a quick, DJ-style preview of their music. Though somewhat limited as of beta 0.1.0, the plan is to allow searching for and downloading YouTube Music playlists in the next release (and later down the road, perhaps some sort of AI support or integration for dynamically generated playlists based on a prompt)or custom AI-generated playlists, CrossMuse delivers a free and open-source solution that bypasses the restrictions of traditional streaming platforms.

- **Empowering Users:** Experience seamless transitions between songs without waiting for long load times.
- **Flexibility:** Manages downloading and playing back songs with custom crossfade applied dynamically, and works for any set of songs provided in the json playlist (so, you know, once we can actually generate new playlists through the app, watch out!)
- **Community-Driven:** Designed to be shared, contributed to, and improved upon by like-minded enthusiasts.

---

## Functionality & How It Works

CrossMuse is built on a solid MVC architecture:

- **Model:**  
  - **SongLoader:** Runs in a separate process to download and process songs. Each song is cached locally, and random clips (with crossfade applied) are dynamically generated.  
  - **AudioPlayer:** Also runs in its own process, reading processed clips from a shared multiprocessing queue and feeding them into an audio buffer for playback.
- **View:**  
  - A Tkinter-based GUI that lets you input values (such as prefill time and clip length) and control playback (start, stop, pause/resume).
- **Controller:**  
  - Wires the GUI actions to start and stop the background processes

---

## Usage Tips

- **Prefill Settings:** Lowering the prefill time can make playback start sooner, but be cautious - if the clip length is short (e.g., 15 seconds or less), it might lead to buffering or stuttering as the entire song must be downloaded and processed before extracting a clip.
- **Crossfade Configuration:** Experiment with different crossfade durations (up to half the clip length) to find the smoothest transitions. Or just have fun with the chaos that is 2 second clips with 1 second crossfades
- **Resource Management:** Since the app spawns separate processes and threads, make sure your system has sufficient resources for a seamless experience. Have only tested on my local machines, so not sure what minimum requirements are yet (feel free to share your experiences).

---

## Running Locally

To run CrossMuse on your local machine, follow these steps:

1. **Clone the Repository:**
   ```sh
   git clone https://github.com/yourusername/CrossMuse.git
   cd CrossMuse```
2. Install Dependencies: Ensure you have Python installed and run:
   ```sh
   pip install -r requirements.txt```
3. Run the Application:
   ```sh
   python cm_main.py```

---

## Packaging into a Binary

For Windows users who prefer a standalone executable, you can package CrossMuse with PyInstaller. Open a Command Prompt in the project root and run:

   ```sh
   pyinstaller --onefile --noconsole --add-data "path\to\Sample Playlists\*;Sample Playlists" --add-data "path\to\logo.png;." --name "CrossMuse" cm_main.py
```

This command bundles your app into a single executable with no console window, including necessary data files.

---

## Contributing, Reporting Bugs & Suggesting Features

CrossMuse is an open-source project, and we welcome code contributions, bug reports, and feature suggestions. If you’d like to contribute:

Fork the Repository: Make your changes and submit a pull request.
Report Issues: Use GitHub’s issue tracker to report bugs or suggest improvements.
Join the Conversation: Share your ideas on our discussion board and help shape the future of CrossMuse!

---

## Legal Disclaimer

Disclaimer: The CrossMuse project and its contributors are not liable for any copyright infringement or any legal issues that may arise from downloading songs via yt_dlp or any other component. Use the software responsibly and ensure you comply with all relevant laws and terms of service.

---

## About

CrossMuse uses [yt_dlp](https://github.com/yt-dlp/yt-dlp) to access YouTube Music songs. Please note that since yt_dlp relies on the YouTube API, this project may fail if YouTube implements breaking changes in its API. Stay updated with yt_dlp’s repository for the latest information.

We’re excited to share CrossMuse with you and look forward to your feedback and contributions. Enjoy exploring your music in a whole new way!