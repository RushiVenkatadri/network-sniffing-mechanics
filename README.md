
---

## Detailed Step-by-Step Breakdown

### Step 1: Breaking the Wi-Fi Perimeter
Before internal network sniffing can occur, an entity must establish a physical or wireless connection to the local network layer.

#### A. Exploiting Legacy Protocols
* **Vulnerability:** Legacy routers utilizing WEP (Wired Equivalent Privacy) or WPS (Wi-Fi Protected Setup). WEP relies on short, repeating initialization vectors, while WPS utilizes an easily guessable 8-digit pin protocol.
* **Mechanism:** Passive monitoring scripts collect network initialization vectors (IVs). Once a threshold number of packets are collected, automated mathematical algorithms calculate the pre-shared network key offline.

#### B. WPA2 Handshake Capture & Offline Cracking
* **Vulnerability:** Standard WPA2/WPA3 networks using a weak or guessable Pre-Shared Key (PSK).
* **Mechanism:** 1. The attacker broadcasts a targeted **De-authentication (de-auth) Frame** to temporarily disconnect a legitimate active client device from the Access Point (AP).
  2. As the client device automatically attempts to reconnect, it executes the standard cryptographic **4-Way Handshake**.
  3. The attacker intercepts and saves this encrypted handshake sequence to a local capture file.
  4. The file is processed offline using specialized wordlist dictionaries and GPU-accelerated computing to guess the original cleartext password string.

---

### Step 2: Redirecting Traffic (The Man-in-the-Middle)
On a switched network architecture, data packets are unicast explicitly to individual device MAC addresses. To view traffic between a target user and the internet gateway, the data flow must be forcibly redirected through the intermediary machine.



#### The ARP Poisoning Technique
This phase exploits the trust-based design of the **Address Resolution Protocol (ARP)**, which maps local IP addresses to physical hardware (MAC) addresses.

1. **Protocol Flaw:** ARP operates statelessly and lacks an authentication layer. Operating systems accept broadcasted ARP replies without validating if an inquiry was actually sent.
2. **The Spoofing Payload:** The intercepting device continuously sends malicious, unsolicited ARP responses across the local network:
   * **To the User's Target Client:** *"The IP of the Default Gateway is mapped to my MAC Address."*
   * **To the Network Router/Gateway:** *"The IP of the Target Client is mapped to my MAC Address."*
3. **The Routing Interception:** Both devices cache the fraudulent information. When the target client transmits a data packet intended for the internet, it is physically addressed and routed directly to the intercepting host machine, which logs the payload and forwards it along to the real gateway to maintain network stability.

---

### Step 3: Capturing Raw Data (Packet Sniffing)
With all local subnet traffic actively routed through the monitoring interface, the data stream must be translated into an analytical record.

#### Promiscuous Mode Execution
* **Mechanism:** By default, a Network Interface Card (NIC) discards any incoming frames not explicitly matching its own MAC address hardware profile. The interface is toggled into **Promiscuous Mode**, forcing the network chip to process and pass every captured frame up to the operating system kernel.
* **Storage:** The data stream is recorded natively into a structured **PCAP (Packet Capture)** binary file. This file functions as a chronological, timestamped registry of all Layer 2 through Layer 7 network headers and data payloads.

---

### Step 4: Circumventing Encryption (The Battle with HTTPS)
If a user communicates over a secure channel (`https://`), the payloads are dynamically encrypted using Transport Layer Security (TLS) before leaving the local device interface, appearing in a standard packet capture as unreadable ciphertext.

#### A. SSL/TLS Stripping
* **Mechanism:** The intercepting proxy detects incoming requests directed to secure endpoints. It establishes an authentic HTTPS connection with the upstream web server on behalf of the client but degrades the downstream connection back to the client browser into an unencrypted HTTP link. 
* **Result:** If the end-user inputs credentials on the unencrypted page, the authentication string is transmitted over the wire in plain text.

#### B. DNS Spoofing & Phishing Clones
* **Mechanism:** The attacker responds to local Domain Name System (DNS) queries with fraudulent IP entries. When a target device requests an external URL, the request is resolved to a localized web server hosting a precise, visual duplicate of the target login form interface.
* **Result:** The user interacts directly with an attacker-controlled application server, causing credentials to be saved explicitly to local application text logs.

---

### Step 5: Sifting and Decoding the PCAP File
Because live network feeds generate substantial amounts of background traffic (e.g., system updates, telemetry, API pings), advanced syntactic filters are deployed within packet analysis suites like Wireshark or `tcpdump` to locate authentication metrics.

#### Filtering Logic
Analysts apply deterministic criteria string operations to isolate target transport streams:

* `http.request.method == "POST"`: Isolates specific instances where a web form submission (such as entering a username/password field) occurs.
* `tcp.port == 21 || tcp.port == 23 || tcp.port == 110`: Filters explicitly for legacy, unencrypted management protocols running cleartext payloads (FTP, Telnet, POP3).

#### Payload Analysis Output
When an unencrypted protocol or stripped connection is successfully isolated, the data layers are read directly from the application layer stream:

```text
■ Transmission Control Protocol (TCP)
■ Hypertext Transfer Protocol (HTTP)
    ▼ HTML Form URL Encoded: application/x-www-form-urlencoded
        Form Item: "txtUsername" = "victim@email.com"
        Form Item: "txtPassword" = "SuperSecretPassword123"