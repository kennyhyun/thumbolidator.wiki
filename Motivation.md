## Assumptions

- Showing many small thumbnails in the browser is inefficient
  - fetching many small images through the internet is slower than its payload size
- Writing many small files to the disk is inefficient
  - disk usage is bigger than the sum of all the files 
- Creating many thumbnails at once is challenging
  - disk I/O
  - resizing

## Verification

- Initial page loading
  - place 200 thumbnail images (256x256) in the local server
  - react component using `img` tag
- Limitations
  - disable cache
  - throttle in Chrome dev tools; 3G mobile
- Validation
  - Check with timing on Chrome devtools


## Required resources

- 200 copyright free images