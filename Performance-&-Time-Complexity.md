# Performance & Time Complexity

## Algorithmic Complexity: O(n)

The Cetamura Batch Tool is designed to process extensive collections of files and directories efficiently. Its core algorithms: directory traversal, manifest validation, file pairing, image conversion, and packaging operate in **linear time**, or **O(n)**, where *n* is the total number of files processed per batch.

### What Does O(n) Mean?

- **O(n)** means that the time it takes to run the script grows directly with the number of files and folders being processed. If you double the number of files, the runtime roughly doubles.
- Every file (image, XML, manifest) is visited and processed once. There are no unnecessary nested loops or repeated scans, making this approach optimal for batch workflows.

### Visual Flowchart

```mermaid
flowchart TD
    A[Start: Select Parent Folder] --> B{For each Year Folder}
    B --> C{For each Subfolder}
    C --> D[Read Manifest.ini]
    C --> E[Pair JPG with XML]
    C --> F[Validate Files]
    C --> G[Convert Images/Package ZIP]
    C --> H[Log/Report Results]
    H --> I[Next Subfolder]
    I --> J[Next Year Folder]
    J --> K[Complete/Finish]
```

### Why O(n) Is Optimal

- **File System Traversal:** Every file and folder must be checked at least once. This is inherently O(n).
- **Validation and Pairing:** Only one pass is needed to pair images and XMLs, and to validate manifests.
- **Image Processing:** Each conversion or packaging operation works on a single file or small batch, never on all files at once.
- **No Nested Full-Scans:** The script does not use nested loops that would make complexity O(n²) or worse.

### Practical Runtime

- **Typical batch:** 1,000 files → 1,000 units of work.
- **CI runtime:** 6–10 minutes for full validation, packaging, and reporting (see [docs/cicd.md](docs/cicd.md)).
- **Scaling:** Performance remains predictable and manageable as datasets grow.

### Optimizing Further

- For extremely large datasets, parallelization or chunked processing to reduce wall-clock time could be helpful, but the underlying complexity will remain O(n).
- Bottlenecks are most likely to occur due to disk I/O or network speeds, not due to algorithmic inefficiency.

---

**Summary:**  
The batch processing workflow is algorithmically optimal for its use case. O(n) complexity ensures scalability, reliability, and fast processing—even for large archaeological datasets.