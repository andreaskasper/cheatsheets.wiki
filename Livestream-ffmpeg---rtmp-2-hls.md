2 qualities

```sh
 docker run --rm -v ${PWD}:/tmp/workdir jrottenberg/ffmpeg -i "rtmp://example.com:1935/live/app" \
    -filter_complex "[v:0]split=2[vtemp001][vout002];[vtemp001]scale=w=960:h=540[vout001]" \
    -preset veryfast -g 25 -sc_threshold 0 \
    -map [vout001] -c:v:0 libx264 -b:v:0 2000k -maxrate:v:0 2200k -bufsize:v:0 3000k \
    -map [vout002] -c:v:1 libx264 -b:v:1 6000k -maxrate:v:1 6600k -bufsize:v:1 8000k \
    -map a:0 -map a:0 -c:a aac -b:a 128k -ac 2 \
    -f hls -hls_time 4 -hls_playlist_type event -hls_flags independent_segments \
    -master_pl_name master.m3u8 \
    -hls_segment_filename stream_%v/data%06d.ts \
    -use_localtime_mkdir 1 \
    -var_stream_map "v:0,a:0 v:1,a:1" stream_%v.m3u
```

multiple:
```sh
 docker run --rm -v ${PWD}:/tmp/workdir jrottenberg/ffmpeg -i "rtmp://example.com:1935/live/app" \
    -filter_complex "[v:0]split=2[vtemp001][vout003];[vtemp001]scale=w=854:h=480[vout001];[vtemp001]scale=w=426:h=240[vout002]" \
    -preset ultrafast -g 25 -sc_threshold 0 \
    -map [vout001] -c:v:0 libx264 -b:v:0 500k -bufsize:v:0 500k \
    -map [vout002] -c:v:1 libx264 -b:v:1 2000k -bufsize:v:1 3000k \
    -map [vout003] -c:v:2 libx264 -b:v:2 6000k -bufsize:v:1 8000k \
    -map a:0 -map a:0 -map a:0 -c:a aac -b:a 128k -ac 2 \
    -f hls -hls_time 4 -hls_playlist_type event -hls_flags independent_segments \
    -master_pl_name master.m3u8 \
    -hls_segment_filename stream_%v/data%06d.ts \
    -use_localtime_mkdir 1 \
    -var_stream_map "v:0,a:0 v:1,a:1" stream_%v.m3u
```
