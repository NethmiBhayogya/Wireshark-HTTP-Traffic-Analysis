# Analyzing HTTP Traffic with Wireshark

## Project Overview

This project focuses on capturing and analyzing HTTP traffic using Wireshark. The practical exercises demonstrate how web browsers communicate with web servers through HTTP requests and responses.

The analysis includes HTTP GET requests, response status codes, request and response headers, TCP stream inspection, and examination of transferred HTML payload data.

## Objectives

- Capture HTTP traffic using Wireshark.
- Apply display filters to identify HTTP packets.
- Analyze HTTP GET requests and request headers.
- Examine HTTP server responses and status codes.
- Follow TCP streams to inspect HTTP conversations.
- Extract and examine HTTP response payloads.
- Understand GZIP compression in HTTP communication.

## Tools & Technologies

- **Wireshark** – Network protocol analyzer.
- **Google Chrome** – Web browser used to generate HTTP traffic.
- **NeverSSL** – HTTP website used for traffic generation.
- **HTTP** – Hypertext Transfer Protocol.
- **TCP** – Transmission Control Protocol.

## Lab Environment

| Component | Details |
|---|---|
| Operating System | Windows |
| Packet Analyzer | Wireshark |
| Web Browser | Google Chrome |
| Test Website | NeverSSL |
| Network Interface | Wi-Fi |
| Protocol Analyzed | HTTP |

## Practical Exercises

### Exercise 01: Capture HTTP Traffic

Started a packet capture using the Wi-Fi network interface in Wireshark.

Accessed the NeverSSL website through a web browser to generate unencrypted HTTP traffic.

Stopped the capture after the webpage loaded successfully.

**Result:** Successfully captured network packets containing HTTP communication.

**Screenshot:**

![HTTP Traffic Capture](Screenshots/01_traffic_capture.png)

### Exercise 02: Filter HTTP Traffic

Applied the following Wireshark display filter:

```wireshark
http
```

This filter displayed packets identified as HTTP traffic within the captured session.

**Result:** Successfully identified HTTP requests and responses from the captured network traffic.

**Screenshot:**

![HTTP Display Filter](Screenshots/02_http_filter.png)

### Exercise 03: Analyze HTTP Requests

Inspected an HTTP GET request and examined its request headers.

**Observed information:**

| Field | Description |
|---|---|
| Request Method | GET |
| Request URI | /online |
| HTTP Version | HTTP/1.1 |
| Host | Destination hostname |
| User-Agent | Browser and client information |
| Accept | Supported content types |
| Accept-Encoding | gzip, deflate |
| Accept-Language | Preferred language settings |
| Connection | keep-alive |

**Result:** Successfully examined HTTP request information and identified important request headers.

**Screenshot:**

![HTTP GET Request](Screenshots/03_http_get_request.png)

### Exercise 04: Analyze HTTP Responses

Examined the HTTP responses corresponding to the captured GET requests.

Two important HTTP status codes were identified.

**1. HTTP 301 – Moved Permanently**

The server returned a redirection response directing the browser to the updated resource location.

Observed headers included:

- Server: Apache/2.4.68
- Location: Redirect destination
- Content-Type: text/html
- Content-Length: 299

**2. HTTP 200 – OK**

The server successfully processed the subsequent request and returned the requested resource.

Observed headers included:

- Server: Apache/2.4.68
- Content-Type: text/html; charset=UTF-8
- Content-Encoding: gzip
- Content-Length: 1173
- Last-Modified
- ETag
- Accept-Ranges

**Result:** Successfully identified HTTP response status codes and examined server response headers.

**Screenshots:**

![HTTP 301 Response](Screenshots/04_http_response.png)

![HTTP 200 Response](Screenshots/06_http_200_response.png)

### Exercise 05: Extract and Examine Payload Data

Used the Wireshark Follow TCP Stream feature to inspect the communication between the browser and web server.

The TCP stream revealed:

- HTTP GET request information.
- HTTP response headers.
- HTML response content.
- Server redirection information.
- Compressed response payload data.

**GZIP Compression Observation**

The successful HTTP response contained:

```http
Content-Encoding: gzip
```

This indicated that the server compressed the HTML response before transmission.

The raw TCP stream displayed compressed binary data instead of readable HTML.

Also examined HTTP objects through Wireshark's Export Objects → HTTP feature.

**Result:** Successfully inspected HTTP conversations and examined the transferred response payload.

**Screenshot:**

![TCP Stream Analysis](Screenshots/05_tcp_stream.png)

## Key Findings

The practical analysis demonstrated several important characteristics of HTTP communication:

1. HTTP GET requests are used by browsers to request web resources.
2. HTTP status code 301 indicates permanent redirection.
3. HTTP status code 200 indicates a successful response.
4. HTTP headers reveal information about client requests and server responses.
5. Server response headers can expose web server software information.
6. GZIP compression reduces the size of transmitted web content.
7. Wireshark Follow TCP Stream allows analysts to inspect complete TCP conversations.

## Security Observations

- Unencrypted HTTP traffic can expose request headers and transmitted content to parties capable of capturing the traffic.
- Server response headers may disclose technology information.
- HTTPS helps protect web communication through encryption.
- Network traffic analysis is useful for troubleshooting and identifying potentially suspicious communication.

## Conclusion

This practical provided hands-on experience in capturing, filtering, and analyzing HTTP traffic using Wireshark.

Through the exercises, I explored HTTP request and response structures, identified redirection and successful response status codes, examined server headers, and inspected HTML payload data through TCP stream analysis.

I also learned how GZIP compression affects the visibility of transmitted HTTP content during packet inspection.

These skills provide a foundation for network troubleshooting, protocol analysis, and cybersecurity investigations.

## Skills Demonstrated

- Network Traffic Analysis
- Wireshark Packet Inspection
- HTTP Protocol Analysis
- TCP Stream Analysis
- HTTP Request and Response Inspection
- Network Troubleshooting
- Basic Security Analysis

---

**Project Type:** Networking & Cybersecurity Practical  
**Tool:** Wireshark  
**Protocol:** HTTP  
**Status:** Completed
