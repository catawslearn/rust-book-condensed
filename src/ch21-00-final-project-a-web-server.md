# Final Project: Building a Multithreaded Web Server

The final project uses concepts from the last chapters and recaps earlier ones:
a web server that says “Hello!” and looks like Figure 21-1 in a browser. Plan:

1. Learn a bit about TCP and HTTP.
2. Listen for TCP connections on a socket.
3. Parse a small number of HTTP requests.
4. Create a proper HTTP response.
5. Improve the throughput of our server with a thread pool.

<img alt="Screenshot of a web browser visiting the address 127.0.0.1:8080 displaying a webpage with the text content “Hello! Hi from Rust”" src="img/trpl21-01.png" class="center" style="width: 50%;" />

<span class="caption">Figure 21-1: Our final shared project</span>

Two caveats:

- **This isn’t the best way to build a web server in Rust.** Production-ready
  crates on [crates.io](https://crates.io/) provide more complete web servers
  and thread pools. The goal here is learning. As a systems language, Rust lets
  you choose your level of abstraction and go lower than is possible or
  practical in other languages.
- **No async/await.** Building a thread pool is challenge enough without also
  building an async runtime. The chapter does point out where async could apply
  to the same problems. As Chapter 17 noted, many async runtimes use thread
  pools to manage their work.

The basic HTTP server and the thread pool are written by hand to show the ideas
and techniques behind the crates you may use later.
