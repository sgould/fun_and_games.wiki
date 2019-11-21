This page contains useful commands that I use often but always forget.

## Making Videos

Converting from avi to mpeg:

    avconv -i <input>.avi -vcodec mpeg4 -b:v 1200k <output>.mp4
    ffmpeg -i <input>.avi -c:v mpeg4 <output>.mp4

Create a video from a sequence of images:

    avconv -i "<input>%d.png" -vcodec mpeg4 <output>.mp4
    avconv -i "<input>%04d.png" -vcodec h264 -crf 1 -r 24 <output>.mp4

## Ubuntu Network Troubles

    sudo service network-manager restart
