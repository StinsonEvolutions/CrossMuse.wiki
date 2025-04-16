# CrossMuse

Experience music in a new way with **CrossMuse**, an open-source application that lets you locally stream crossfading clips from community playlists.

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

CrossMuse is a Python application designed to provide a new way to enjoy music. You can directly search for, save, and load Youtube Music playlists within the app, configure playback settings like clip length, crossfade duration, shuffle and repeat, and Crossmuse will handle the rest. It uses [ytmusicapi](https://github.com/sigma67/ytmusicapi) for playlist search and [yt_dlp](https://github.com/yt-dlp/yt-dlp) to download content, processing audio in the background for a seamless audio experience.

---

## Why CrossMuse?

There are countless options for music playback, but not really any good options for just playing clips of each track. And while some apps like Spotify support crossfading between tracks, this is often limited or locked behind a paywall. Enter *Crossmuse*, a free and open-source solution for a unique customizable DJ-style music experience!

Want 60-second clips of top 90's hits for a lively party? Or 15-second clips of film scores for a music-guessing game? Or maybe full length soothing lullabies but with extended 30-second crossfades between them? The possibilities are - well, maybe not _endless_, but certainly non-zero! 😄

CrossMuse delivers a free and open-source solution with the following highlights:

- **Playlist Management:** Easily search for, save, and load YouTube Music playlists directly within the application using the "Generate" tab.
- **Seamless Transitions:** Experience smooth, DJ-style crossfades between songs without interruptions.
- **Customizable:** Configure settings like clip length and crossfade duration to customize your experience.
- **Repeat & Shuffle:** Enjoy options for playlist repeat and shuffle modes, including intelligent shuffling to avoid immediate repetitions.
- **Community-Driven:** Designed to be shared, contributed to, and improved upon by enthusiasts.

---

## Functionality & How It Works

CrossMuse utilizes an MVC architecture with separate processes for core tasks:

- **Model:**
    - **SongLoader:** Runs in a separate process to download and process songs based on the selected playlist. Songs are cached locally, and random clips (with crossfade applied) are dynamically generated. The loader efficiently downloads only the required clip length using weighted random start times and yt-dlp range downloads, with added retries and timeouts. It manages song loading across repeat cycles.
    - **AudioPlayer:** Operates in its own process, reading processed clips from a shared multiprocessing queue and feeding them into an audio buffer for seamless playback. It tracks song IDs alongside audio chunks for precise status updates and features improved buffer underrun handling.
- **View:**
    - A Tkinter-based GUI allows you to input settings (prefill time, clip length, enable shuffle/repeat) and control playback (start, stop, pause/resume). The "Generate" tab provides playlist search and management, including saving and loading playlists. Playback controls are globally accessible, and status messages display the currently playing song.
- **Controller:**
    - Manages the interaction between the GUI actions and the background processes for starting, stopping, and controlling playback and playlist operations. It features a centralized status message handler with priority management and enhanced error handling throughout the application. Log clearing occurs on playback start.

---

## Usage Tips

- **Playlist Management:** Enter a search term in the "Generate" tab and click on an option to see the track list; if this suits your fancy, click "Save Playlist", followed by "Load Playlist" if you want to start it right away. You can load any previously saved playlists (or the handful of provided sample playlists) by clicking the "Select Playlist" button in the Configure tab.
- **Configuration:** Hop over to the "Configure" tab to specify desired clip length in seconds (enter "0" for full length songs) and crossfade duration (limited to half the clip length), and toggle your preference for repeat and shuffle. Can also load existing playlists here, or set advanced settings in the "Customize" tab.
- **Playback**: Click Start once all is set for songs to start downloading and playing - this usually takes just a few seconds, but may take longer depending on your prefill buffer setting and the specific songs being accessed. Status messages at the bototm will keep you updated on progress, and you can Pause/Resume or Stop at any time (note that there is a brief delay after hitting Stop while everything properly shuts down and resets state for the next playback).
- **Prefill Settings:** Lowering the prefill time can start playback sooner, but be cautious with very short clip lengths (e.g., 15 seconds or less) as it might lead to buffering.
- **Resource Management:** CrossMuse uses separate processes and threads, so ensure your system has sufficient resources for optimal performance, especially with long playlists (usually not an issue, but could be on certain configurations).

---

## Running Locally

To run CrossMuse on your local machine, follow these steps:

1. **Clone the Repository:**
    ```sh
    git clone [https://github.com/yourusername/CrossMuse.git](https://github.com/yourusername/CrossMuse.git)
    cd CrossMuse
    ```
2. **Install Dependencies:** Ensure you have Python installed and run:
    ```sh
    pip install -r requirements.txt
    ```
3. **Run the Application:**
    ```sh
    python cm_main.py
    ```

Note that a console window will appear behind the main application window; this can be minimized if desired, but must remain open while the application is running.

---

## Packaging into a Binary

For Windows users who prefer a standalone executable, you can package CrossMuse with PyInstaller. Open a Command Prompt in the project root and run:

    ```sh
    pyinstaller --onefile --collect-all ytmusicapi --add-data "path\to\CrossMuse\Sample Playlists\*;Sample Playlists" --add-data "path\to\CrossMuse\logo.png;." --name "CrossMuse" cm_main.py
    ```

This command bundles your app into a single executable, including necessary data files. (And for any pyinstaller-savvy readers wondering why `--noconsole` isn't specified, well, I figured a background console window is much less annoying than constant appearing-then-disappearing console windows from ffmpeg processing - try for yourself and you can see what I mean!)

---

## Contributing, Reporting Bugs & Suggesting Features

CrossMuse is an open-source project, and we welcome code contributions, bug reports, and feature suggestions. If you’d like to contribute:

- **Fork the Repository:** Make your changes and submit a pull request.
- **Report Issues:** Use GitHub’s issue tracker to report bugs or suggest improvements.
- **Join the Conversation:** Share your ideas on our discussion board and help shape the future of CrossMuse!

---

## Legal Disclaimer

Disclaimer: The CrossMuse project and its contributors are not liable for any copyright infringement or any legal issues that may arise from downloading songs via yt_dlp or any other component. Use the software responsibly and ensure you comply with all relevant laws and terms of service.

---

## About yt_dlp

CrossMuse uses [yt_dlp](https://github.com/yt-dlp/yt-dlp) to access YouTube Music songs. Please note that since yt_dlp relies on the YouTube API, this project may fail if YouTube implements breaking changes in its API. Stay updated with yt_dlp’s repository for the latest information.

We’re excited to share CrossMuse with you and look forward to your feedback and contributions. Enjoy exploring your music in a whole new way!