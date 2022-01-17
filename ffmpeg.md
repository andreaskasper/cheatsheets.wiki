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

Alternative:
```sh
ffmpeg -i HDF_007385_Freiburg_1940_1950_deutsch-MPEG-4_HD_1080p25.mp4 -threads 0 -f hls -hls_time 2 -hls_playlist_type vod -hls_flags independent_segments -hls_segment_type mpegts -hls_segment_filename 1080p/v%04d.ts -var_stream_map "v:0,a:0" hls.m3u8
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