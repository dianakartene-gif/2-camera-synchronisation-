# 2-camera-synchronisation-

Sync_viewer.ipynb plays the original fibre-photometry (FP) camera video and the original Basler video side by side, matched by their timestamps, so you can check the lag between them frame by frame. No videos are made or saved; only the moments you mark and your lag are saved, as small CSV files.

It is used to compare the automatic lag (lag_s / lag_ms in sync_lags_table.csv, found by motion-energy cross-correlation) with a manual lag found by eye. If they agree to within about one frame (0.033 s), the automatic sync is confirmed.

What you need
Python with opencv-python (the normal version, not -headless), numpy, pandas, matplotlib.
The SamsungUSB drive plugged in, with the data in /Volumes/SamsungUSB/ucl_lab/:
FP run folders: Video.mp4 + Track.csv (FP camera frame times, ms)
Basler folders: the original .avi + its timestamps.csv
aligned_basler_timestamps/<session>_basler_aligned.csv (Basler frame times)
sync_lags_table.csv: the automatic lags (one row per session).

All paths are set in section 1 (Settings) of the notebook:

setting	what it is
SEARCH_FOLDERS	where the data is searched for (/Volumes/SamsungUSB/ucl_lab)
SYNC_TABLE	path to sync_lags_table.csv
video_dir	where results are saved (/Volumes/SamsungUSB/basler vs fp videos side by side)
rotate_fp	rotation of the FP camera image (180: it was mounted the other way round)
How to use it
Open Sync_viewer.ipynb in VS Code.
In section 4, set:
python
SESSION = "mouse1_1212"   # mouse + date, as in the sync table
LAG_S = None              # None = start at the sync table's lag; or e.g. 4.891
START_MIN = 0             # where to start, in minutes (0 = from the beginning)
SIZE = 450                # window height (smaller = smaller windows)
Press Run All. It's safe: this notebook doesn't make any videos.
Two windows open side by side: FP camera (left) and Basler (right). They may open behind VS Code; find them with Cmd + Tab ("python").
Click on the picture in one of the windows so it gets the keyboard.
The notebook cell shows "running" for as long as the windows are open. That's normal. Press Q to close them.

After you close the windows, the notebook carries on by itself: it saves your marked moments and lag, and updates the comparison table.

Keys
to move…	back one frame	forward one frame
FP only	Z	X
Basler only	, (comma)	. (full stop)
Both together	A or ←	D or →

Hold a key down to step quickly. None of the frame keys change your lag.

key	does
Space	play / pause both
R	playback speed: 1×, 0.5×, 0.25×, 0.1×
J / L	both 1 s back / forward (Shift + J / L: 10 s)
M	save the two frames on screen as a marked moment
S	use the two frames on screen as your lag
T	type a lag in ms, then Enter (Backspace to correct, Esc to cancel)
[ / ]	your lag −/+ 10 ms (- / =: ±1 ms, { / }: ±1 s)
0	back to the sync table's lag
Q or Esc	close

Sliders

FP window (no label): where you are in the session. Drag it and both videos jump there.
Basler window, lag (ms): your lag in ms (the number is the lag, e.g. 4858 = 4.858 s).
What's on screen

FP window

timestamp from Track.csv (s, and minutes:seconds) and the FP frame number

Basler window

timestamp: Basler time since its first frame + your lag (on the FP clock), and the Basler frame number
Calculated lag (sync table): the automatic lag
Your lag: green = same as the table, orange = changed (difference in ms and frames)
Frames shown: the two frame numbers on screen and the lag of these two frames
After pressing M: how many moments you've marked, their mean lag, and how far that is from the table

Before the Basler started recording, its window is black with "Basler starts at …".

The two cameras count their frames separately, from their own start, so their frame numbers are different (e.g. FP 17 998 and Basler 17 853 at the same moment). The pictures also look different (different camera, angle, colour). What should match is the moment: the mouse in the same pose, or a movement starting on the same frame.

Frame-accurate check (the manual lag)

For each session:

Find a sharp, brief movement (a head turn, a rear) and pause just before it: Space, then ← / →.
With Z / X, step the FP to the first frame where the movement starts.
With , / ., step the Basler to the first frame where the same movement starts.
Read "Frames shown … lag of these two frames" and press M to save it.
Repeat at 3–5 moments spread through the session (start, middle, end).
Press Q.

Accuracy: each camera records a frame every 0.033 s, so one frame pair is accurate to about ±1 frame (±0.033 s). The average of several pairs is more precise, and a trend from start to end of the session would show clock drift.

How the lag works
Basler time on the FP clock   =  Basler time since its first frame  +  lag
lag of a frame pair           =  FP timestamp (Track.csv)  −  Basler time since its first frame
difference                    =  manual lag − automatic lag      (÷ 33.3 ms = frames)

A positive lag means the Basler started after the FP. This is true for every session (usually 0.4–5 s; mouse1_1512 is 128.31 s). A bigger lag shows an earlier Basler frame next to the same FP frame.

What is saved

All in video_dir (/Volumes/SamsungUSB/basler vs fp videos side by side):

file	what
<mouse>/<session>/<session>_viewer_marks.csv	every moment you marked: frame numbers, time, lag of the pair, difference from the table
<mouse>/<session>/<session>_manual_lag.csv	your manual lag for the session (mean of the marked moments)
manual_sync_checks.csv	manual lags of all sessions
sync_comparison_table.csv	automatic vs manual lag for every session, in ms and frames (section 6)

The verdict is set automatically: manual within 1 frame of the automatic lag = "aligned", otherwise "needs fix".

Reading the results
Manual − automatic within ±1 frame (±0.033 s): the automatic lag is confirmed.
Bigger: that session needs the manual lag (or a drift correction, if the start and end of the session give different lags).
Check first the sessions most likely to be off:
low corr: mouse4_1812 (0.49), mouse1_1812 (0.55), mouse2_1812 (0.56); just above 0.6: mouse6_1812, mouse5_1812 (all 18 Dec sessions are the weakest)
high drift: mouse6_1712, mouse1_1812, mouse1_1512, mouse4_1212
