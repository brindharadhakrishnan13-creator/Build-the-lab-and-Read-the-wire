# HTTP Plaintext Credential Analysis

## Objective
To investigate how login credentials are transmitted over unencrypted HTTP.

## Lab Environment
- Client: Kali Linux
- Target: Metasploitable 2
- Target IP: 192.168.56.102
- Application: DVWA
- Protocol: HTTP
- Port: 80

## Methodology
1. Started Wireshark on eth0.
2. Applied an HTTP traffic display filter.
3. Accessed DVWA using a browser.
4. Submitted test credentials.
5. Identified the HTTP POST login request.
6. Used Follow TCP Stream to inspect the communication.

## Observations
- An HTTP POST request to /dvwa/login.php was captured.
- Login form fields were visible in the TCP stream.
- The server returned an HTTP 302 redirect.
- The subsequent DVWA page indicated a successful login.

## Security Finding
The login information was transmitted without transport encryption. The captured request demonstrated that HTTP credentials could be read from the network traffic.

## Conclusion
This exercise demonstrated the importance of HTTPS and TLS in protecting sensitive information during transmission.

## Evidence
- Wireshark packet capture (stored privately).
- Redacted screenshot of HTTP POST request.
- Redacted TCP Stream screenshot.
