
# FAQ
## how to convert mp4 to y4m

```
ffmpeg -i test.mp4 -pix_fmt yuv420p test.y4m
sed -i '0,/C420mpeg2/s//C420/' test.y4m
```
you can use it in chrome as below

```
google-chrome --use-fake-device-for-media-stream --use-file-for-fake-video-capture=test.y4m

```