## Assumptions

- Showing many small thumbnails in the browser is inefficient
  - fetching many small images through the internet is slower than its payload size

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