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

```spl
index=main source="*sts07_access.log"
| stats count by status
```

You should see four responses with status 200, one 403 and one 404. If the counts are doubled, check for a duplicate upload. If the status column is empty, check the source type.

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

## 3. Write a handover

Identify the device and cite the request, mapping and assignment IDs. Explain what changes if you remove the source port. Finish with one fact the logs cannot establish and one record you would request next.

Check your conclusion on page 4 of the [guide](SkillsToSecure-Splunk-Setup.pdf) after writing your answer.
