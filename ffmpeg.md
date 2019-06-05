### Creating a m3u8

```sh
ffmpeg -i inputfile.mp4 \
-r 60 \
-vf scale=-1:1080 \
-c:v libx264 -c:a aac \
-f segment \
-segment_list file-1080k.m3u8 \
-segment_time 10 \
file-1080p-%05d.ts

ffmpeg -i inputfile.mp4 \
-r 30 \
-vf scale=-1:360 \
-c:v libx264 -c:a aac \
-f segment \
-segment_list file-360p.m3u8 \
-segment_time 10 \
file-360p-%05d.ts

ffmpeg -i inputfile.mp4 \
-r 30 \
-vf scale=-1:120 \
-c:v libx264 -c:a aac \
-f segment \
-segment_list file-120p.m3u8 \
-segment_time 10 \
file-120p-%05d.ts
```

**playlist.m3u8**
```m3u8
#EXTM3U
#EXT-X-STREAM-INF:PROGRAM-ID=1,BANDWIDTH=1000000
file-1080p.m3u8
#EXT-X-STREAM-INF:PROGRAM-ID=1,BANDWIDTH=250000
file-360p.m3u8
#EXT-X-STREAM-INF:PROGRAM-ID=1,BANDWIDTH=64000
file-120p.m3u8
```
player.html
```html
<script src="video.js"></script>
<video width="1920" height="1080" controls>
    <source src="playlist.m3u8" type="application/x-mpegURL">
</video>
```