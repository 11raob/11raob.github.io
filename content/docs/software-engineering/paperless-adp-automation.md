+++
title = "Automated Paystub Ingestion with Python and Paperless-ngx"
weight = 30
description = "How I extracted pay dates from PDF attachments and used SHA-256 to verify imports and handle retries in Paperless-ngx."
+++

## When is it safe to move the email?

*24 December 2026 · Python 3.12 · Ubuntu Server 24.04 · Paperless-ngx*

I started with a filing problem. ADP sent me paystubs with filenames that looked like random strings. I wanted to find a paystub by the date I was paid. The email had an arrival date, and Paperless-ngx assigned the document a creation date. Neither was necessarily the pay date printed on the first page.

Renaming the PDF solved one problem. Automating the import raised another. What if Paperless stored the PDF successfully, but the importer stopped before it could move the email? On the next run, the same attachment would still be waiting in the inbox.

I tested that situation by running the importer against an attachment I had already imported. **It verified the existing document and moved the email without creating a second copy.**

## Reading the date from the document

My Python script retrieves attachments from a dedicated IMAP folder over TLS. I use Poppler’s `pdftotext` to read the first page. The spacing varied across paystubs, so I looked for the `Pay Date:` label and allowed for spaces or tabs before the date. The parser requires an unambiguous date and checks that it is a valid calendar date.

For example, a printed pay date of `03/14/2025` becomes `20250314.pdf`. This format sorts chronologically. Paperless records the submitted name as the original filename, which I can search through its API. It manages its own numbered files on disk.

## Handling a second attempt

The filename tells me which document to look for. It cannot tell me whether two PDFs for the same pay date contain the same information. I calculate the attachment’s SHA-256 checksum and compare it with the checksum Paperless reports for the stored original.

![A matching filename and checksum allow the importer to move the email immediately. A new PDF goes through staging and verification first. An unverified import leaves the email in place.](/images/projects/paperless-adp-automation/workflow.svg)

*Figure 1. Both paths require a verified original before the importer moves the message.*

For a new document, I finish writing the PDF in a staging directory. I then create a hard link in the Paperless consumption directory. The complete file appears in one operation, and an existing destination cannot be overwritten.

Paperless processes the file asynchronously. The importer polls the REST API for the expected filename and checksum. If it cannot confirm the match, it keeps a pending copy and leaves the email available for another attempt.

## What I verified

| Test | Observed result |
|---|---|
| Date extraction | Correct pay dates on all eight prior paystubs |
| Dry run with a new attachment | Correct proposed filename, with the email untouched |
| Manually triggered import | One new document, searchable by its original filename |
| Integrity check | Stored original and attachment had identical SHA-256 checksums |
| Unattended run with an empty folder | Service completed successfully |
| Unattended run with a previously imported PDF | Verified the existing document and moved the message without a duplicate |

The Paperless consumer task took approximately **4.10 seconds** for the single new import. I did not measure the time from email delivery to verification.

## Running unattended

I enabled a systemd timer to start the service five minutes after boot and about ten minutes after each run finishes. A mount check guards against writing to the wrong filesystem, and `flock` prevents overlapping runs. Systemd supplies the IMAP password and API token through encrypted credentials.

The workflow depends on routing only intended paystubs to the dedicated folder. Finding a pay date does not authenticate the sender.

The next new paystub will test the remaining step. I’ll check the service log, confirm that Paperless added exactly one document with the expected filename and checksum, and verify that the importer moved the email without my intervention.

*I tested the workflow and evaluated the results with assistance from OpenAI’s ChatGPT for implementation, troubleshooting, and drafting.*
