## Building a Single-Threaded Web Server

First, a single-threaded server. The protocol details are beyond this book, but
here is the minimum you need:

- Web servers involve two main protocols: **HTTP** (_Hypertext Transfer
  Protocol_) and **TCP** (_Transmission Control Protocol_). Both are
  **request-response** protocols: a _client_ initiates requests, and a _server_
  listens and responds. The protocols define what requests and responses
  contain.
- **TCP** is the lower level. It describes how information gets from one server
  to another but not what the information is.
- **HTTP** builds on TCP and defines the contents of requests and responses. It
  can technically run over other protocols, but in the vast majority of cases it
  sends its data over TCP.
- This project works with the raw bytes of TCP and HTTP.

### Listening to the TCP Connection

`std::net` handles TCP. Create a project:

```console
$ cargo new hello
     Created binary (application) `hello` project
$ cd hello
```

This listens at `127.0.0.1:7878` for incoming TCP streams and prints
`Connection established!` for each:

<Listing number="21-1" file-name="src/main.rs" caption="Listening for incoming streams and printing a message when we receive a stream">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-01/src/main.rs}}
```

</Listing>

- **`TcpListener::bind("127.0.0.1:7878")`**. The part before the colon is an IP
  address meaning “this computer” (the same on every machine). `7878` is the
  port, chosen because HTTP isn’t normally accepted there, so it is unlikely to
  conflict with another web server you are running, and because 7878 spells
  _rust_ on a telephone keypad.
- `bind` works like `new` and returns a new `TcpListener`. It is called `bind`
  because, in networking, connecting to a port to listen on is called “binding
  to a port.”
- `bind` returns a `Result`, since binding can fail, for example when two
  instances of the program listen on the same port. For learning purposes,
  errors are `unwrap`ped to stop the program.
- **`incoming()`** returns an iterator of `TcpStream`s. A _stream_ is an open
  connection between client and server. A _connection_ is the whole process: the
  client connects, the server generates a response, and the server closes the
  connection. You read from the `TcpStream` to see what the client sent and
  write to it to respond. The `for` loop handles each connection in turn.
- The loop iterates over **connection attempts**, not connections. That is why
  each item can be an error. Attempts fail for many reasons, many of them
  OS-specific. For example, many OSes limit the number of simultaneous open
  connections, and attempts beyond that limit fail until some close. For now an
  error ends the program through `unwrap`; on success a message is printed.

Run `cargo run` and load _127.0.0.1:7878_ in a browser. The browser shows an
error such as “Connection reset” because the server sends nothing back, but the
terminal shows:

```text
     Running `target/debug/hello`
Connection established!
Connection established!
Connection established!
```

Why several messages for one request?

- The browser may request the page **and** other resources, such as the
  _favicon.ico_ icon shown in the tab.
- The browser may **retry**, since the server isn’t responding. `stream` is
  dropped at the end of each loop iteration, and its `drop` implementation
  closes the connection. Browsers sometimes treat a closed connection as
  temporary and retry.
- Browsers sometimes **open extra connections without sending requests**, so
  that later requests go faster. The server sees each connection whether or not
  a request arrives on it. Many Chrome-based browsers do this; private browsing
  or a different browser avoids it.

What matters is that the server got a handle to a TCP connection. Stop the
program with <kbd>ctrl</kbd>-<kbd>C</kbd> when you are done with each version,
and restart it with `cargo run` after every set of changes so you are running
the newest code.

### Reading the Request

To separate getting a connection from acting on it, a new `handle_connection`
function reads the TCP stream and prints what the browser sends:

<Listing number="21-2" file-name="src/main.rs" caption="Reading from the `TcpStream` and printing the data">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-02/src/main.rs}}
```

</Listing>

- `std::io::BufReader` and `std::io::prelude` bring in the traits and types for
  reading from and writing to the stream. `main` now passes each `stream` to
  `handle_connection`.
- `BufReader::new(&stream)` wraps a **reference** to the stream and adds
  buffering by managing the calls to `std::io::Read` methods for you.
- `http_request` collects the request’s lines; `Vec<_>` says to collect them into
  a vector.
- `BufReader` implements **`BufRead`**, which provides `lines()`: an iterator of
  `Result<String, std::io::Error>` that splits the stream at each newline byte.
  Each `Result` is `map`ped and `unwrap`ped to get the `String`. It is an error
  if the data isn’t valid UTF-8 or reading the stream failed. A production
  program should handle these errors more gracefully.
- The browser signals the end of an HTTP request with **two newlines in a
  row**, so `take_while` takes lines until it reaches an empty string.
- The lines are printed with pretty debug formatting (`{:#?}`).

The browser still shows an error page, but the terminal shows:

<!-- manual-regeneration
cd listings/ch21-web-server/listing-21-02
cargo run
make a request to 127.0.0.1:7878
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.42s
     Running `target/debug/hello`
Request: [
    "GET / HTTP/1.1",
    "Host: 127.0.0.1:7878",
    "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:99.0) Gecko/20100101 Firefox/99.0",
    "Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8",
    "Accept-Language: en-US,en;q=0.5",
    "Accept-Encoding: gzip, deflate, br",
    "DNT: 1",
    "Connection: keep-alive",
    "Upgrade-Insecure-Requests: 1",
    "Sec-Fetch-Dest: document",
    "Sec-Fetch-Mode: navigate",
    "Sec-Fetch-Site: none",
    "Sec-Fetch-User: ?1",
    "Cache-Control: max-age=0",
]
```

The output varies by browser. The path after `GET` on the first line explains
the repeated connections: if they all request _/_, the browser is fetching _/_
repeatedly because it gets no response.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-closer-look-at-an-http-request"></a>
<a id="looking-closer-at-an-http-request"></a>

### Looking More Closely at an HTTP Request

HTTP is text-based. A request has this format:

```text
Method Request-URI HTTP-Version CRLF
headers CRLF
message-body
```

- The first line is the **request line**, describing what the client wants.
  - **Method**, such as `GET` or `POST`: how the client is making the request.
    `GET` asks for information.
  - **Request URI**, here _/_ (_uniform resource identifier_). A URI is almost,
    but not quite, a _URL_ (_uniform resource locator_). The difference doesn’t
    matter here; the HTTP spec says URI, so read it as URL.
  - **HTTP version**, then **CRLF** (_carriage return_ and _line feed_, terms
    from typewriter days), also written `\r\n`. The CRLF separates the request
    line from the rest of the request. Printed, a CRLF shows up as a new line,
    not as `\r\n`.
- Here the method is `GET`, the URI is _/_, and the version is `HTTP/1.1`.
- The lines from `Host:` on are **headers**. `GET` requests have **no body**.

Try a different browser or address, such as _127.0.0.1:7878/test_, to see how
the request changes.

### Writing a Response

A response has this format:

```text
HTTP-Version Status-Code Reason-Phrase CRLF
headers CRLF
message-body
```

The first line is the **status line**: the HTTP version, a numeric **status
code** summarizing the result, and a **reason phrase** describing the code in
text. After the CRLF come any headers, another CRLF, and the body. A tiny
successful response, HTTP 1.1, status 200 (the standard success code), reason
OK, with no headers and no body:

```text
HTTP/1.1 200 OK\r\n\r\n
```

Replace the request-printing `println!` with:

<Listing number="21-3" file-name="src/main.rs" caption="Writing a tiny successful HTTP response to the stream">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-03/src/main.rs:here}}
```

</Listing>

`response.as_bytes()` converts the string to bytes. `stream.write_all` takes a
`&[u8]` and sends those bytes straight down the connection. It can fail, so the
result is `unwrap`ped; a real application would handle the error. Only Cargo’s
output appears in the terminal now, and loading _127.0.0.1:7878_ shows a
**blank page** instead of an error. That is a hand-coded HTTP request and
response.

### Returning Real HTML

Create _hello.html_ in the project root (**not** in _src_). Any HTML works;
for example:

<Listing number="21-4" file-name="hello.html" caption="A sample HTML file to return in a response">

```html
{{#include ../listings/ch21-web-server/listing-21-05/hello.html}}
```

</Listing>

This minimal HTML5 document has a heading and some text. Change
`handle_connection` to read the file, add it to the response as the body, and
send it:

<Listing number="21-5" file-name="src/main.rs" caption="Sending the contents of *hello.html* as the body of the response">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-05/src/main.rs:here}}
```

</Listing>

- `fs` is added to the `use` statement. Reading the file into a string is as in
  Listing 12-4.
- `format!` adds the contents as the body of the success response.
- A **`Content-Length`** header set to the body’s size, here the size of
  `hello.html`, makes it a valid HTTP response.

`cargo run` and load _127.0.0.1:7878_: the HTML renders. But the request data in
`http_request` is ignored and the file is sent unconditionally, so even
_127.0.0.1:7878/something-else_ gets it. Most web servers don’t work that way;
the response should depend on the request, with the HTML only for a well-formed
request to _/_.

### Validating the Request and Selectively Responding

Return the HTML only when the browser requests _/_, and an error otherwise.
Compare the request with what a request for _/_ looks like, and branch:

<Listing number="21-6" file-name="src/main.rs" caption="Handling requests to */* differently from other requests">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-06/src/main.rs:here}}
```

</Listing>

- Only the **first line** is needed, so `next()` takes the first item from the
  iterator instead of reading everything into a vector. The first `unwrap`
  handles the `Option` and stops the program if the iterator is empty. The
  second handles the `Result`, like the `unwrap` in the `map` of Listing 21-2.
- If `request_line` equals the request line of a GET for _/_, the `if` block
  returns the HTML file. Anything else is another request, which the `else`
  block will handle shortly.

_127.0.0.1:7878_ now returns _hello.html_. Other requests, such as
_127.0.0.1:7878/something-else_, get a connection error like those from Listings
21-1 and 21-2. The `else` block should return status **404**, meaning the
requested content was not found, plus an HTML page telling the user:

<Listing number="21-7" file-name="src/main.rs" caption="Responding with status code 404 and an error page if anything other than */* was requested">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-07/src/main.rs:here}}
```

</Listing>

The status line has code 404 and reason phrase `NOT FOUND`, and the body comes
from _404.html_, which goes next to _hello.html_ (any HTML works; for example):

<Listing number="21-8" file-name="404.html" caption="Sample content for the page to send back with any 404 response">

```html
{{#include ../listings/ch21-web-server/listing-21-07/404.html}}
```

</Listing>

Now _127.0.0.1:7878_ returns _hello.html_, and any other request, such as
_127.0.0.1:7878/foo_, returns _404.html_.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-touch-of-refactoring"></a>

### Refactoring

Both branches repeat the work of reading a file and writing it to the stream;
only the status line and filename differ. Make the `if`/`else` produce just
those two values, then do the rest unconditionally:

<Listing number="21-9" file-name="src/main.rs" caption="Refactoring the `if` and `else` blocks to contain only the code that differs between the two cases">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-09/src/main.rs:here}}
```

</Listing>

The `if` and `else` blocks now return a `(status_line, filename)` tuple, which a
`let` pattern destructures (Chapter 19). The formerly duplicated code is outside
the branches and uses those variables. That makes the difference between the
cases easy to see, and leaves one place to change file reading and response
writing. The behavior matches Listing 21-7.

The result is a simple web server in about 40 lines of Rust: one request gets a
page of content, and all others get a 404. It runs in a **single thread**, so it
serves one request at a time. Next: simulate slow requests to see why that is a
problem, then handle several requests at once.
