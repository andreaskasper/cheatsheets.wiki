### Creating a m3u8

```sh
ffmpeg -i inputfile.mp4 \
-r 60 \
-c:v libx264 -c:a aac \
-f segment \
-segment_list file-1080k.m3u8 \
-segment_time 10 \
file-1080k-%05d.ts

ffmpeg -i inputfile.mp4 \
-r 30 \
-c:v libx264 -c:a aac \
-f segment \
-segment_list file-1080k.m3u8 \
-segment_time 10 \
file-360k-%05d.ts

ffmpeg -i inputfile.mp4 \
-r 30 \
-c:v libx264 -c:a aac \
-f segment \
-segment_list file-1080k.m3u8 \
-segment_time 10 \
file-120k-%05d.ts
```

**playlist.m3u8**
```m3u8
#EXTM3U
#EXT-X-STREAM-INF:PROGRAM-ID=1,BANDWIDTH=2040000
2040k/file-2040k.m3u8
#EXT-X-STREAM-INF:PROGRAM-ID=1,BANDWIDTH=1540000
1540k/file-1540k.m3u8
#EXT-X-STREAM-INF:PROGRAM-ID=1,BANDWIDTH=1040000
1040k/file-1040k.m3u8
#EXT-X-STREAM-INF:PROGRAM-ID=1,BANDWIDTH=640000
640k/file-640k.m3u8
#EXT-X-STREAM-INF:PROGRAM-ID=1,BANDWIDTH=440000
440k/file-440k.m3u8
#EXT-X-STREAM-INF:PROGRAM-ID=1,BANDWIDTH=240000
240k/file-240k.m3u8
#EXT-X-STREAM-INF:PROGRAM-ID=1,BANDWIDTH=64000
64k/file-64k.m3u8
```

```html
<video width="1920" height="1080" controls>
    <source src="playlist.m3u8" type="application/x-mpegURL">
</video>
```