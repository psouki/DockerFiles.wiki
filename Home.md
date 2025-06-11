🔧 What the message means:

uWSGI listen queue of socket "127.0.0.1:8080" (fd: 10) full !!! (101/100)
This warning means:
•	uWSGI is bound to 127.0.0.1:8080, and it is receiving more requests than it can handle.
•	The listen queue (the socket backlog) is full — i.e., too many incoming connections are waiting to be accepted.
•	The value (101/100) means:
o	101 incoming connections were pending (trying to connect),
o	but the socket was configured to allow only 100 pending connections (i.e., the listen queue size).
So incoming connections got rejected or delayed, and if it persisted, your reverse proxy (e.g., Nginx or Apache) eventually gave up waiting, resulting in a 504 Gateway Timeout.

⚠️ Root causes to investigate:
Here’s what likely caused the issue:
1.	Too much traffic or a sudden spike in requests.
2.	uWSGI not having enough workers or threads to serve requests.
3.	Slow application logic (e.g., database or CKAN extensions taking too long).
4.	Reverse proxy timeout too low, or not matching the app’s response time.
5.	Socket listen queue size too small (defaults are often too conservative).

✅ How to fix and prevent it:
1. Increase uWSGI listen queue size
In your uwsgi.ini (or whatever config file you use):

listen = 2048  ; Or higher than 100
Then restart uWSGI. This prevents the backlog from filling too quickly.

2. Add more uWSGI workers and/or threads
In the same config:
processes = 4     ; Or higher depending on CPU cores
threads = 2       ; If your app is thread-safe
This ensures more concurrent handling of requests.

3. Raise reverse proxy timeouts (if needed)
In Nginx, for example:
nginx
proxy_connect_timeout 60s;
proxy_read_timeout 120s;
proxy_send_timeout 120s;
Adapt these to the worst-case response time of CKAN pages.

4. Monitor performance bottlenecks
Check:
•	Slow DB queries (via PostgreSQL logs)
•	Heavy CKAN extensions
•	Python memory usage
•	uWSGI CPU usage

5. Use an async worker (optional)
If CKAN and your extensions support it, consider using uWSGI gevent:
ini
CopyEdit
gevent = 100
http-websockets = true
But test carefully — CKAN is not always gevent-safe.

📌 Summary
The error:
uWSGI listen queue full !!!
Means: uWSGI is overwhelmed, and clients (including your proxy) can't even get a connection to your app.
Fixes:
•	Increase listen size.
•	Add more processes or threads.
•	Check for backend or code bottlenecks.
•	Match reverse proxy timeouts to app behavior.
•	Monitor proactively.
Would you like help tuning your specific config or reviewing your logs for more clues?

