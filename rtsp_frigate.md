# Monitoring
## RTSP Server
```
docker run --rm -it \
-e MTX_PROTOCOLS=tcp \
-e MTX_WEBRTCADDITIONALHOSTS=<FRIGATE-URL> \
-p 8554:8554 \
-p 1935:1935 \
-p 8888:8888 \
-p 8889:8889 \
-p 8890:8890/udp \
-p 8189:8189/udp \
bluenviron/mediamtx:1.4.2
```

## Stream webcam to RTSP server
Linux:
```
ffmpeg -f v4l2 -i /dev/video0 -c:v libx264 -pix_fmt yuv420p -preset veryfast -tune zerolatency -r 5 -b:v 600k -video_size 640x480 -f rtsp rtsp://IP:8554/stream
```

Mac:
```
ffmpeg -f avfoundation -framerate 30 -video_size 640x480 -i "0" -r 1 -c:v libx264 -preset veryfast -tune zerolatency -f rtsp rtsp://IP:8554/stream
```

Windows:
```
.\ffmpeg -f dshow -i video="USB Camera" -video_size 640x470 -r 5 -c:v libx264 -preset veryfast -tune zerolatency -f rtsp rtsp://IP:8554/stream
```

## Frigate (for object detection & monitoring the streams)
```
docker run -d \
  --name frigate \
  --restart=unless-stopped \
  --stop-timeout 30 \
  --mount type=tmpfs,target=/tmp/cache,tmpfs-size=1000000000 \
  --shm-size=64m \
  -v ./config:/config \
  -v /etc/localtime:/etc/localtime:ro \
  -e FRIGATE_RTSP_PASSWORD='password' \
  -p 8971:8971 \
  -p 5001:5000 \
  -p 8554:8554 \
  -p 8555:8555/tcp \
  -p 8555:8555/udp \
  ghcr.io/blakeblackshear/frigate:stable
```

#### Frigate Config
```yaml
mqtt:
  enabled: false

cameras:
  mycam: # <------ Name the camera
    enabled: true
    ffmpeg:
      inputs:
        - path: rtsp://<URL>:8554/mystream # <----- The stream you want to use for detection
          roles:
            - detect
    detect:
      enabled: true # <---- disable detection until you have a working camera feed
      width: 640
      height: 480
  mycam2:
    enabled: true
    ffmpeg:
      inputs:
        - path: rtsp://<URL>:8554/mystream2 # <----- The stream you want to use for detection
          roles:
            - detect
    detect:
      enabled: true # <---- disable detection until you have a working camera feed
      width: 640
      height: 480
detect:
  enabled: true
face_recognition:
  enabled: true
version: 0.16-0

auth:
  reset_admin_password: true
```
