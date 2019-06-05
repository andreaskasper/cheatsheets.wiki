### Creating a m3u8

```sh
ffmpeg -i inputfile.mp4 -c:v libx264 -c:a aac -f segment -segment_list playlist.m3u8 -segment_time 10 file%04d.ts
```

```html
<video width="352" height="198" controls>
    <source src="playlist.m3u8" type="application/x-mpegURL">
</video>
```