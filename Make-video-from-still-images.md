Note in below example commands, the `10367` is the index number of the first image which is used in feeding the pattern `G%07d.JPG`.


# simple AVI
```
ffmpeg -f image2 -framerate 30 -start_number 10367 -i G%07d.JPG foo.avi
```

# mpeg
```
ffmpeg -r 30 -start_number 10367 -i G%07d.JPG -vcodec libx264 -preset veryslow -crf 15 -pix_fmt yuv420p foo2.mp4
```