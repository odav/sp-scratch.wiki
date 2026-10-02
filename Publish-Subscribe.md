# Publish/Subscribe (PS) in CSIP

Publish/Subscribe (PS) is an efficient mechanism for processing large volumes of CSIP requests as batch workloads. Instead of submitting requests directly to a model service, clients submit one or more standard CSIP JSON requests to a PS endpoint. The PS service queues and forwards these requests to the execution service based on current system load and resource availability.

This approach maximizes throughput for high-volume workloads while improving resource utilization.

PS uses **webhooks** to deliver service responses asynchronously. The caller is responsible for configuring and maintaining a webhook endpoint that is reachable by the service.

Two submission methods are available:

1. **Single-request submission** via a PS endpoint (traditional approach)
2. **Batch submission** of many requests packaged in a ZIP archive (recommended)

For production workloads, **Method 2 is strongly recommended** because it significantly reduces the number of HTTP requests required.

## Prerequisites

- A REST client (for example, `curl`, Postman, or the Python CSIP package)
- A webhook endpoint for receiving responses (for example, `webhook.site`)

The examples below use `curl`.

---

## Method 1: Submit a Single Service Request via PS

### Request Payload

To submit a model service (MS) request through PS, modify the original MS request by adding a `webhook` entry to the `metainfo` section.

Optionally, include a `delegate` entry that specifies the target model service URL.

The `delegate` value may be:

- A fully qualified URL, or
- A relative service path

When a relative path is used, the PS service constructs the full URL using the protocol, hostname, and port of the PS endpoint.

Other than these additions, the request remains a standard MS request.

### Example Using a Full URL

`req.json`

```json
{
  "metainfo": {
    "webhook": "https://webhook.site/f4e220b7-0217-45da-8a34-3750330f72f3",
    "delegate": "http://csip.engr.colostate.edu:????/csip-swatplus/4.1"
  },
  "parameter": []
}
```

### Example Using a Relative Service Path

```json
{
  "metainfo": {
    "webhook": "https://webhook.site/f4e220b7-0217-45da-8a34-3750330f72f3",
    "delegate": "csip-swatplus/4.1"
  },
  "parameter": []
}
```

> **Note:** The `webhook` URL shown above is for testing purposes only. Replace it with your own webhook endpoint.

### PS Call

Submit the request to a PS endpoint:

```bash
curl --json @req.json http://csip.engr.colostate.edu:????/csip-ps
```

The service response will be delivered asynchronously to the configured webhook.

### Considerations

With this method, each request requires its own HTTP POST call. For example, a batch of 100,000 model runs requires 100,000 separate requests to the PS service.

For large-scale workloads, use **Method 2**, which allows many requests to be submitted in a single call.

---

## Method 2 (Recommended): Submit Multiple Requests as a ZIP Archive

This method allows many model service requests to be bundled into a single ZIP archive and submitted together using a multipart form-data request.

### PS Request JSON

```json
{
  "metainfo": {
    "webhook": "https://webhook.site/f4e220b7-0217-45da-8a34-3750330f72f3",
    "delegate": "csip-swatplus/4.1"
  },
  "parameter": [
    {
      "name": "first",
      "value": "50"
    },
    {
      "name": "last",
      "value": "100"
    }
  ]
}
```

### Metadata and Parameters

#### `webhook`

Specifies the webhook endpoint that will receive service responses.

#### `delegate`

Specifies the model service that should execute each request contained in the archive.

If an individual request inside the ZIP archive also contains a `delegate` entry, that value takes precedence over the one defined in the PS request.

As a result, the PS request may omit `delegate` when every request file already specifies its own target service.

#### `first` and `last` (Optional)

These parameters allow a subset of archived requests to be submitted.

In the example above, only requests **50 through 100** are processed, even if the ZIP archive contains additional requests.

Important notes:

- Request numbers are determined by the order of files within the ZIP archive.
- The PS service does **not** reorder files by name, timestamp, or any other attribute.
- This feature is useful for:
  - Testing a subset of requests
  - Running large batches incrementally
  - Resubmitting portions of a batch

Default behavior:

- `first` defaults to `1`
- `last` defaults to the total number of request files in the archive

---

## Preparing the Batch Archive

1. Create one request file for each model run.
2. If all requests target the same model service, you do not need to include a `delegate` entry in every file.
3. Package all request files into a single ZIP archive.

> **Important:** Request files must be stored in the root of the ZIP archive. Do not place them inside folders or subdirectories.

---

## PS Call

Submit both the PS request JSON and the ZIP archive as multipart form data:

```bash
curl -X POST https://example.com \
  -F "param=@req.json;type=application/json" \
  -F "batch=@batch.zip;type=application/zip"
```

### Form Data Requirements

The multipart form-data request **must** use the following field names:

- `param`: The PS request JSON file
- `batch`: The ZIP archive containing the batch requests

Both field names are required and must match exactly.

---

## Summary

- **Method 1:** Submit a single service request per HTTP call. Best for testing, debugging, and small workloads.
- **Method 2:** Submit many requests in a ZIP archive using a single HTTP call. Recommended for production and large-scale batch processing.

For most production scenarios, **Method 2 provides significantly better efficiency and scalability** by reducing the number of HTTP requests and allowing large batches to be processed through a single PS submission.
