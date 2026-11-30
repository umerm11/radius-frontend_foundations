# Task 3 README

* `Real table & scope:` The table holds real gym schedule data (not layout), and scope="col" / scope="row" helps screen readers link cells to their column or row headers.
* `<figure> & <figcaption>:` They group media and its caption semantically, which is clearer for accessibility than a generic `<div> and <p>`.
* `Video fallback`: If the browser cannot play the video, visitors see the fallback text and a download link.
* Media sources & credits:
  * [image-1]: Free source & license, under 5 MB.
  * [image-2]: Free source & license, under 5 MB.
  * [video]: Own recording, under 5 MB, no autoplay.
  * [audio]: Own recording, under 5 MB, no autoplay.
* `Trusted <iframe>:` Only embed trusted sources to protect visitors from malicious scripts, clickjacking, tracking, or broken content.