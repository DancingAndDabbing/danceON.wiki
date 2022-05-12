# danceON Offline Video Processing

This wiki page provides information on the process and workflow for the offline processing of videos for use with [danceON](https://dancinganddabbing.github.io/danceON/) or [danceONml](https://dancinganddabbing.github.io/danceONml/). 

The general workflow for processing a (collection of) video(s) is:
1. Log into the CRUNCHIE server and send all videos to process to CRUNCHIE.
2. Convert each video to a standard type, i.e., 30fps, `.mp4` format.
3. Run OpenPose on the video to create: (a) a video with skeleton overlay and (b) a folder of JSON files (one skeleton per frame).
4. Convert the folder containing the JSON files to a PoseNet JSON file (this is what danceON and Teachable Machine use).
5. Send all the `.mp4` and JSON files back to you. You can then use the videos in danceON.

Each of the above steps is explained in detail in the following sections.



## Login Access to CRUNCHIE

The first step to video processing is to log into the CRUNCHIE server through SSH (typically through a command-line terminal). Contact any member of the danceON research team to get the login information. 

`ssh <username>@<domain>`

`<you will be asked for your password here>`

After logging into CRUNCHIE, create a directory (i.e., folder) that will house the videos to be processed:

`mkdir <name of directory>`

> Example: After logging into CRUNCHIE, create a directory called `videostoprocess` to house the videos to be processed by entering the following command in the command-line terminal: `mkdir videostoprocess`

In a separate command-line terminal, navigate to the parent of the directory in your local machine that contains your video(s) and use SCP to copy the directory of your videos into CRUNCHIE (you may be prompted for your password): 

`scp -r <directory to copy> <username>@<domain>:<directory that will contain the copy>`

> Example: You are in the `Desktop` directory of your local machine. Within `Desktop`, you have a `danceonvids` directory that contains the videos you are going to process. Copy `danceonvids` into the `videostoprocess` directory in CRUNCHIE by entering the following command in the command-line terminal: `scp -r danceonvids <username>@<domain>:videostoprocess`

After the copy is complete, navigate into the directory you copied in CRUNCHIE. Inspect the contents of the directory to ensure that your videos are in the directory (e.g., list them down using `ls -l`).

> Example: Navigate to the `danceonvids` directory you copied into the CRUNCHIE server by entering the following command in the command-line terminal: `cd videostoprocess/danceonvids`



## Convert Videos to a Standard Type

Create a directory named `converted`. Then, convert your video(s) to a format with 30fps in .mp4:

`ffmpeg -i <filename of video to convert> -vcodec h264 -acodec mp2 -r 30  <new filename of video>.mp4`

This produces an .mp4 video without sound.

> Example: Convert your video `cooldance.mov` into the required format by entering the following command in the command-line terminal: `ffmpeg -i cooldance.mov -vcodec h264 -acodec mp2 -r 30  cooldance.mp4`

### Note: Fixing rotations with conversions

Sometimes, the command above will rotate the videos. To address that, use the `-noautorotate` flag, for example:

`ffmpeg -noautorotate -i <filename of video to convert> -vcodec h264 -acodec mp2 -r 30  <new filename of video>.mp4`

### Note: Converting with sound

To convert with sound, change the value of the `-acodec` flag from `mp2` to `aac`, for example:

`ffmpeg -i <filename of video to convert> -vcodec h264 -acodec aac -r 30  <new filename of video>.mp4`

This produces an .mp4 video with sound in the same quality as the original video format.

To convert with sound and increase the volume, use the `-filter:a` flag and `volume` audio filter. The following example increases the volume by 50dB:

`ffmpeg -i <filename of video to convert> -vcodec h264 -acodec aac -filter:a "volume=50dB" -r 30  <new filename of video>.mp4`

This produces an .mp4 video with sound increased by 50dB.



## Run OpenPose to Generate a Video with Overlaid Skeleton and JSON files

Run OpenPose on the video(s) you converted to create (a) a video(s) with the skeleton overlay and (b) a directory of JSON files with the body position data at each frame (one skeleton per frame):

`op --video <video to process>.mp4 --write_video converted/<video to process>_skel.mp4 --write_json <video to process>_files --number_people_max 1 --part_candidates`

This will generate the following:
1. A video with the skeleton overlay `<video to process>_skel.mp4` located in the `converted` directory
2. A directory of JSON files `<video to process>_files` with the body position data of the video you processed

> Example: Process the video `cooldance.mp4` by entering the following command in the command-line terminal: `op --video cooldance.mp4 --write_video converted/cooldance_skel.mp4 --write_json cooldance_files --number_people_max 1 --part_candidates`. This produces `cooldance_skel.mp4` inside the `converted` directory and the `cooldance_files` directory containing JSON files.

### Note: Fixing rotations

Sometimes, the command above will rotate and flip the videos. To address that, use the `--frame_rotate` flag (use `180` for the value) and the `--frame_flip` flag (use `true` for the value), for example:

`op --video <video to process>.mp4 --write_video converted/<video to process>_skel.mp4 --frame_rotate 180 --frame_flip true --write_json <video to process>_files --number_people_max 1 --part_candidates`



## Convert JSON files to a PoseNet JSON file

Convert the directory containing the JSON body position data files to a PoseNet JSON file:

`~/scripts/op2kf2pn.R <name of directory containing the JSON body position data files>`

This will generate a single PoseNet JSON file from all the JSON files in the supplied directory. The PoseNet JSON file is what danceON and Teachable Machine use.

> Example: Process the directory containing the JSON body position data files, `cooldance_files`, by entering the following command in the command-line terminal: `~/scripts/op2kf2pn.R cooldance_files`. This produces `cooldance_files_kf.json`.

You can inspect the JSON file produced by using the `cat` command (e.g., `cat cooldance_files_kf.json` -- Note that this will display the entire content of the JSON file in the command-line terminal).

Note that the conversion approach above is one of three ways. Please check the [Addendum](#addendum) below for information on other approaches for conversion.

You may also move the PoseNet JSON files into the `converted` directory to house all the related processed files together in one directory.

> Example: Assuming that you are in the parent directory of `converted`, move all the PoseNet JSON files into the `converted` directory by entering the following command in the command-line terminal: `mv *.json converted/`



## Retrieve the danceON videos and JSON files

Retrieve the processed files from the remote CRUNCHIE server into your local machine (you may be prompted for your password):

`scp -r <username>@<domain>:<CRUNCHIE directory location> <local directory destination>`

> Example: You are in the `Desktop` directory of your local machine. Within `Desktop`, you have a `danceonvids` directory. In the CRUNCHIE server, you have a directory `videostoprocess`, which further contains the `converted` directory that houses all the files you want to copy locally. Copy from CRUNCHIE into your local machine by entering the following command in the command-line terminal: `scp -r <username>@domain>:videostoprocess/converted Desktop/danceonvids/`



## Addendum

Other approaches to converting JSON files to a PoseNet JSON file are the following:

(Assume the JSON files are in a directory called `cooldance_files`)

1. Conversion: Raw Output

`~/scripts/op2pn2.R cooldance_files`

2. Conversion: Raw Output, uses low probability predictions to ensure no missing frames

`node .../append.js cooldance_files`
`node ../converter_coco.js cooldance_files.json`



## Note: Future Plans with Offline Video Processing

This wiki page will be updated in sync with development on danceON and may, in the future, be decomissioned as the need for offline processing becomes automated in future danceON iterations. We are planning to develop a back-end server that will house the automated video-processing functionality.

