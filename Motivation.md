## Assumptions

- Showing many small thumbnails in the browser is inefficient
  - fetching many small images through the internet is slower than its payload size
- Writing many small files to the disk is inefficient
  - disk usage is bigger than the sum of all the files 
- Creating many thumbnails at once is challenging
  - disk I/O
  - resizing

## Control environment

- Display over the internet
  - A json file containing 200 thumbnail urls
  - React components with `img` tag
  - Initial loading without cache
  - 200 thumbnail images 99% jpeg (256x256) in the local server
  - Throttle network in Chrome dev tools; 3G fast
  - Check timing on Chrome devtools
    - check stats
      - kB transfered
      - kB resources
      - Finish time (s)
      - DOM Content loaded time (s)
      - Load time (s)
- Thumbnail creation
  - [Sharp](https://sharp.pixelplumbing.com/) ; https://github.com/lovell/sharp
  - create 200 images from phone camera
    - 3.85MB 4032x3024 jpg
  - System
    - SSD / i7 single thread
    - over 8GB ram
- Disk size
  - check saved file size and disk size
  - ext4 fs 64GB disk


## Required resources

- 200 copyright free images; take with my phone (G8Thinq)

## Idea

- Consolidate a certain number of thumbnails in a big image
- provide meta data(width/height) with url

## Possible Applications

- Google photo like photo service in NAS
  - save hundreds of gigabytes of original photo images
  - provide an overview with thumbnails
  - select multiple files and manipulate (move/export/downloads etc.)