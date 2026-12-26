# Clay bricks

Generated from the entries on `main` by CI; to list a brick, see the README there. Listing is not vetting: read a brick before you depend on it.

| Brick | Description | Native | Repository |
|-------|-------------|--------|------------|
| `ann` | Neural networks: dense, convolutional and embedding layers, training, layer weights and activations, PCA, ONNX and C export, int8 quantization: a native brick over libann | yes | https://github.com/mseminatore/clay-ann |
| `dataframe` | Dataframes like a small pandas: typed columns to select, filter, sort, group, join and summarize, CSV and SQLite in and out, seeded shuffle and split, and hand-offs to the ann and plot bricks |  | https://github.com/mseminatore/clay-dataframe |
| `hex` | Hex encoding, decoding and hexdumps for byte strings |  | https://github.com/mseminatore/clay-hex |
| `image` | Load, save and draw images: PNG, JPEG, BMP and more, pixels as bytes or 0..1 floats, an antialiased canvas with text, animated GIF and APNG: a native brick over stb_image | yes | https://github.com/mseminatore/clay-image |
| `knit` | Reports from Markdown with Clay code chunks, like R Markdown's knitr: a PDF or a web page with interactive figures, math, tables, captions, cross-references, links and bookmarks |  | https://github.com/mseminatore/clay-knit |
| `learn-native` | A C kernel for the learn brick: k-means, k-nearest-neighbour search, k-NN imputer distances and logistic regression fitting, with the same results as learn's own Clay code, 5 to 25 times faster | yes | https://github.com/mseminatore/clay-learn-native |
| `learn` | Machine learning beyond neural networks: k-nearest neighbours, k-means, baselines, scaling and k-NN imputing, pipelines, metrics, splits, cross-validation and grid search, with ann networks as models |  | https://github.com/mseminatore/clay-learn |
| `mdns` | Multicast DNS (Bonjour/Avahi): advertise services on the local network, and optionally browse or listen for them |  | https://github.com/mseminatore/clay-mdns |
| `ntp` | Simple NTP (SNTP) client: ask a server for the time and your clock's offset |  | https://github.com/mseminatore/clay-ntp |
| `pdf` | Write PDF files: pages, flowing and rich text with super- and subscripts, shapes, Bezier paths, colors, transparency, PNG and JPEG images, links and bookmarks |  | https://github.com/mseminatore/clay-pdf |
| `plot` | Charts in the style of matplotlib's pyplot: line, bar, pie, scatter, box, violin, contour, image, quiver, streamplot and polar plots with math text, as PNG, SVG, PDF, interactive HTML or terminal text |  | https://github.com/mseminatore/clay-plot |
| `point` | 2D points and vectors: distance, lerp, length, normalize, dot, cross, rotate, project, reflect |  | https://github.com/mseminatore/clay-point |
| `rectangle` | A basic rectangle class: area, perimeter and center, point and rectangle containment, intersection and union, and in-place move, resize, inflate and scale |  | https://github.com/mseminatore/clay-rect |
| `syslog` | Simple syslog client and server: send log messages to a syslog server |  | https://github.com/mseminatore/clay-syslog |
| `ukanren` | Relational (logic) programming: microKanren with miniKanren conveniences, for finding the values that make a set of relations true |  | https://github.com/mseminatore/clay-ukanren |
| `zip` | Read and write zip archives, in files or in memory, and compress Strings as zlib, raw deflate or gzip, with CRC-32 and Adler-32: a native brick over miniz | yes | https://github.com/mseminatore/clay-zip |
