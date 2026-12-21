# How to Read Web Server Logs Like a Security Analyst

**SkillsToSecure · Case 07 · Beginner Splunk lab**

Someone requested a payroll PDF twice. The web server refused one request and returned the file on the other. Two devices shared a public IP address at the exact second of the successful request. **Which device made it, and what can you prove about the person using it?**

All records are fictional. You can complete the investigation offline in a local Splunk Enterprise instance with the supplied files.

## Get the files

1. Select **Code → Download ZIP** on GitHub and extract the archive on the machine where you use Splunk Web.
2. If you need Splunk, start with the [Ubuntu and VirtualBox setup guide](SkillsToSecure-Splunk-Setup.pdf). If Splunk is already running, open **Search & Reporting**.
3. Open the [case-07](case-07/) folder. You only need one copy of the files. The PDF also includes them as a ZIP attachment.

## 1. Compare the two requests

Open [sts07_access.log](case-07/sts07_access.log) in a text editor. Pick one line and find the client IP, timestamp, request path, HTTP status and response size.

In Splunk Web, choose **Settings → Add Data → Upload**. Upload the log **once**. Choose source type `access_combined`, index `main` and host `web-server-01`. Check that the preview shows six separate events, then select **Review → Submit → Start Searching**.

Set the time picker to **All time**. Run each search separately.

### Read all six events

```spl
index=main source="*sts07_access.log"
```

Expand an event to read its raw log line.

### Count requests by response status

```spl
index=main source="*sts07_access.log"
| stats count by status
```

You should see four responses with status 200, one 403 and one 404. If the counts are doubled, check for a duplicate upload. If the status column is empty, check the source type.

### Find the payroll document requests

```spl
index=main source="*sts07_access.log" "payroll-forecast.pdf"
```

Compare the status and byte count in both results. Record the successful request's time in UTC. The raw log uses `+0000` even if Splunk displays your local time.

## 2. Trace the connection

The access log omits the client port. The application team has supplied a separate export containing that detail for four requests. Use it to match the request to a router record and then to a device.

Go to **Settings → Lookups → Lookup table files → Add new**. Save each CSV separately in the `search` app, keeping its exact filename. These files are static lookup tables.

| File | What to check | Rows |
| --- | --- | ---: |
| [sts07_web.csv](case-07/sts07_web.csv) | Request ID, source port and destination | 4 |
| [sts07_router.csv](case-07/sts07_router.csv) | Network address translation (NAT) and internal IP | 5 |
| [sts07_devices.csv](case-07/sts07_devices.csv) | Device assigned the internal IP at that time | 5 |

Open [Case 07 searches](case-07/Case%2007%20searches.txt) and run one block at a time, including the leading pipe. Use the recorded UTC timestamps to select each active row. A time window includes its start and excludes its end.

Assume the clocks agree, traffic passes through one translating router, there is no proxy and the assignment records are accurate.

### Open the enriched web export

```spl
| inputlookup sts07_web.csv
```

Expect four rows. This export includes the source port missing from the raw access log.

### Compare requests in the same second

```spl
| inputlookup sts07_web.csv
| search utc="2026-08-07T10:16:31Z"
| table record utc source_ip source_port protocol service_ip service_port resource account status
```

Compare the payroll and calendar requests. Record the payroll request's ID, source IP, source port, protocol and destination.

<details>
<summary>Check your result</summary>

The two rows are R-701 and R-704. R-704 requested payroll-forecast.pdf from 192.0.2.61 using source port 55814 over TCP to 198.51.100.88:443. R-701 used source port 55841 for the calendar request.

</details>

### Find the router mappings

```spl
| inputlookup sts07_router.csv
| search outside_ip="192.0.2.61" outside_port=55814 protocol="TCP" service_ip="198.51.100.88" service_port=443
| table mapping from_utc until_utc inside_ip inside_port
```

Expect two candidate rows. Compare their time windows with **10:16:31 UTC on 7 August 2026**. This search returns candidates without automatically choosing the active interval. The Splunk time picker does not filter these static lookup rows by their UTC columns.

<details>
<summary>Check your result</summary>

N3 covers 10:16:08–10:19:09 and points to 10.20.4.39. N1 starts at 15:10 and cannot explain the morning request. Each interval includes its start and excludes its end.

</details>

### Identify the device at the original time

```spl
| inputlookup sts07_devices.csv
| search inside_ip="10.20.4.39"
| table assignment from_utc until_utc device
```

Use the same original event time to choose between the two assignments.

<details>
<summary>Check your result</summary>

D2 assigned the address to the Library laptop at 10:16:31 UTC. D3 assigned it to the Staff tablet from 11:45 UTC. The supported chain is R-704 → N3 → D2 → Library laptop.

These records do not establish who used the session or whether anyone read the PDF.

</details>

### Repeat the investigation without the source port

Remove only the source port from the router filter. Predict how many internal addresses could fit, then check the intervals again.

```spl
| inputlookup sts07_router.csv
| search outside_ip="192.0.2.61" protocol="TCP" service_ip="198.51.100.88" service_port=443
| table mapping from_utc until_utc inside_ip
```

Run this separate search to compare the candidate addresses with the device assignments.

```spl
| inputlookup sts07_devices.csv
```

<details>
<summary>Check your result</summary>

The router search returns four rows. N2 and N3 cover the original event time. They point to 10.20.4.21 and 10.20.4.39. At that time, D1 identifies the Reception PC and D2 identifies the Library laptop. Without the source port, both devices fit the available connection evidence.

</details>

## 3. Write a handover

Identify the device and cite the request, mapping and assignment IDs. Explain what changes if you remove the source port. Finish with one fact the logs cannot establish and one record you would request next.

Check your conclusion on page 4 of the [guide](SkillsToSecure-Splunk-Setup.pdf) after writing your answer.
