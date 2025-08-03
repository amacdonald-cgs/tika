# Tika-Pipes Workflow: Asynchronous Processing with the /async Endpoint

This document provides a comprehensive description of the Tika-pipes feature, focusing on the workflow of an asynchronous request to the `/async` endpoint for extracting metadata, images, and embedded documents.

## 1. High-Level Overview

Tika-pipes is a powerful framework within Apache Tika (version 2.x and later) designed for large-scale, asynchronous document processing. It decouples the process of fetching documents, parsing them, and emitting the results, making it highly scalable and resilient.

The `/async` endpoint on the `tika-server` leverages the Tika-pipes framework to process a batch of documents asynchronously. A user submits a list of documents to be processed, and `tika-server` manages the entire workflow, from fetching the source files to writing the extracted data to a specified destination.

This workflow is particularly useful for:

*   **Bulk processing:** Efficiently processing large collections of documents.
*   **Decoupled architecture:** Separating the concern of fetching files from the parsing and emitting process.
*   **Resilience:** The forked-process model isolates parser crashes, preventing them from taking down the entire `tika-server`.
*   **Scalability:** The architecture allows for horizontal scaling of the parsing workload.

The core components of the Tika-pipes framework are:

*   **Fetchers:** Responsible for retrieving the source documents from various locations (e.g., local filesystem, S3, HTTP).
*   **Emitters:** Responsible for sending the extracted data to a specified destination (e.g., local filesystem, Solr, OpenSearch, S3).
*   **Pipes Iterator:** (Used in `tika-app`, not directly by the `/async` endpoint) Iterates over a collection of documents to be processed.
*   **`FetchEmitTuple`:** A JSON object that acts as a "job ticket" for a single document, specifying which fetcher to use, the location of the document, which emitter to use, and where to store the output.

## 2. Configuration (`tika-config.xml`)

To use the `/async` endpoint, you must configure `tika-server` with a `tika-config.xml` file. This file defines the available fetchers and emitters.

**Key configuration elements:**

*   **`<fetchers>`:** This section defines one or more fetchers. Each fetcher is given a name that will be used to reference it in the `/async` request.
*   **`<emitters>`:** This section defines one or more emitters, each with a unique name.
*   **`<server>`:** The `enableUnsecureFeatures` parameter must be set to `true` to enable the Tika-pipes endpoints. **This has significant security implications, and should only be done in a trusted environment.**

**Example `tika-config.xml`:**

```xml
<properties>
  <fetchers>
    <fetcher class="org.apache.tika.pipes.fetcher.fs.FileSystemFetcher">
      <params>
        <name>fsf</name>
        <basePath>/path/to/source/documents</basePath>
      </params>
    </fetcher>
  </fetchers>
  <emitters>
    <emitter class="org.apache.tika.pipes.emitter.fs.FileSystemEmitter">
      <params>
        <name>fse</name>
        <basePath>/path/to/extracted/output</basePath>
      </params>
    </emitter>
  </emitters>
  <server>
    <params>
      <enableUnsecureFeatures>true</enableUnsecureFeatures>
    </params>
  </server>
</properties>
```

In this example:
*   A `FileSystemFetcher` named `fsf` is configured to fetch files from `/path/to/source/documents`.
*   A `FileSystemEmitter` named `fse` is configured to write the extracted JSON output to `/path/to/extracted/output`.

## 3. The `/async` Request

A request to the `/async` endpoint is an HTTP POST request with a JSON payload. The payload is a JSON array of `FetchEmitTuple` objects.

**`FetchEmitTuple` Structure:**

| Key       | Description                                                                                             | Required |
|-----------|---------------------------------------------------------------------------------------------------------|----------|
| `fetcher` | The name of the fetcher to use (as defined in `tika-config.xml`).                                         | Yes      |
| `fetchKey`| The location of the document for the fetcher to retrieve (e.g., a relative path for `FileSystemFetcher`). | Yes      |
| `emitter` | The name of the emitter to use (as defined in `tika-config.xml`).                                         | Yes      |
| `emitKey` | The location for the emitter to write the output (e.g., a relative path for `FileSystemEmitter`).         | Yes      |
| `handler` | (Optional) The content handler to use (`text`, `html`, `body`). Defaults to `html`.                      | No       |
| `maxEmbeddedResources` | (Optional) The maximum number of embedded resources to extract. -1 for no limit. | No |
| `writeLimit` | (Optional) The maximum number of characters to extract from the container and each embedded document. -1 for no limit. | No |


**Example `/async` request using `curl`:**

```bash
curl -X POST -H "Content-Type: application/json" -d '[
  {
    "fetcher": "fsf",
    "fetchKey": "document1.pdf",
    "emitter": "fse",
    "emitKey": "document1.pdf.json"
  },
  {
    "fetcher": "fsf",
    "fetchKey": "archive.zip",
    "emitter": "fse",
    "emitKey": "archive.zip.json"
  }
]' http://localhost:9998/async
```

This request instructs `tika-server` to process two files: `document1.pdf` and `archive.zip`. The results will be written to `document1.pdf.json` and `archive.zip.json` in the emitter's base path.

## 4. Processing Workflow

Here is a step-by-step breakdown of the workflow:

1.  **Request Reception:** The `tika-server` receives the POST request to the `/async` endpoint. It parses the JSON payload to get the list of `FetchEmitTuple`s.

2.  **Queueing:** The server places the `FetchEmitTuple`s into an internal queue for processing. The `/async` endpoint immediately returns a `200 OK` response to the client, indicating that the jobs have been accepted.

3.  **Processing Loop:** `tika-server` processes each `FetchEmitTuple` from the queue one by one in a forked process. This isolation is key to the robustness of Tika-pipes. If a parser crashes on a specific file, it only affects that forked process, not the main `tika-server` process.

4.  **Fetching:** For each `FetchEmitTuple`, the server's `AsyncProcessor` uses the specified `fetcher` (e.g., `fsf`) to retrieve the document from the `fetchKey` (e.g., `document1.pdf`). The fetcher returns an `InputStream` and a `Metadata` object.

5.  **Parsing:** The `RecursiveParserWrapper` is used to parse the document. This is the same mechanism used by the `/rmeta` endpoint.
    *   It parses the main document, extracting its metadata and content.
    *   It recursively identifies and parses any embedded documents. This includes:
        *   Files within a ZIP or other archive format.
        *   Attachments in an email.
        *   Embedded objects in a Microsoft Office document (e.g., an Excel spreadsheet within a Word document).
        *   **Images** within a document (e.g., JPEGs in a PDF).

6.  **Emitting:** After parsing, the `AsyncProcessor` sends the results to the specified `emitter` (e.g., `fse`). The emitter writes the extracted data to the location specified by the `emitKey`. The output is a JSON file containing an array of metadata objects.

## 5. Output Format

The output of the Tika-pipes process is a single JSON file for each `FetchEmitTuple`. This file contains a JSON array of `Metadata` objects.

*   The **first object** in the array always represents the container document.
*   **Subsequent objects** represent the embedded documents, including images.

**Key fields in the output JSON:**

*   **`X-TIKA:content`**: The extracted text or HTML content of the document. The format depends on the `handler` specified in the `FetchEmitTuple` (or the default).
*   **`Content-Type`**: The MIME type of the document.
*   **`X-TIKA:embedded_resource_path`**: For embedded documents, this field shows the path to the embedded resource within its container (e.g., `/embed1.zip/image.jpg`).
*   **Other metadata fields:** All other metadata extracted from the document (e.g., `Author`, `Creation-Date`, `image-width`, `image-height`).

**Example Output (`archive.zip.json`):**

Let's say `archive.zip` contains a text file `readme.txt` and an image `photo.jpg`. The output might look like this:

```json
[
  {
    "Content-Type": "application/zip",
    "X-Parsed-By": ["org.apache.tika.parser.DefaultParser", "org.apache.tika.parser.pkg.PackageParser"],
    "X-TIKA:content": "\n<div class=\"embedded\" id=\"readme.txt\" />\n<div class=\"embedded\" id=\"photo.jpg\" />\n"
  },
  {
    "Content-Type": "text/plain; charset=ISO-8859-1",
    "X-TIKA:embedded_resource_path": "/readme.txt",
    "X-TIKA:content": "This is the content of the readme file."
  },
  {
    "Content-Type": "image/jpeg",
    "image-width": "800",
    "image-height": "600",
    "X-TIKA:embedded_resource_path": "/photo.jpg",
    "X-TIKA:content": ""
  }
]
```

In this example:
*   The first object describes the `archive.zip` file itself.
*   The second object contains the metadata and extracted text from `readme.txt`.
*   The third object contains the metadata for `photo.jpg`. The `X-TIKA:content` is empty because there is no text to extract from the image itself (unless OCR is configured and enabled). The metadata includes the image dimensions.
