## Contents

1. <a href="#Servlet">Servlet</a>
    1. <a href="#Servlet-ClientRequests">Client Requests</a>
1. <a href="#Reactive">Reactive</a>
    1. <a href="#Reactive-ClientRequests">Client Requests</a>

<!------------------------------------------------------>

<a name="Servlet">

## Servlet

<!------------------------------------------------------>

<a name="Servlet-ClientRequests">

### Client Requests

For the algorithm to be useful, it needs to receive requests from the client, insert them as entries in its registry, replicate that entries, apply them to its state machine, and finally respond properly to the client. This can be done in two ways since there is the possibility of the algorithm being integrated into a program, or running independently on a separate server.

### Independent Server

When the algorithm is running on a separate server, a request from a client (the client is the application) can be made to the algorithm as an HTTP request to any of the servers in the cluster and not specifically to the leader. If a non-leader server receives a request from the client, it will redirect the request to the leader, returning a 307 code (Temporary Redirect).

```http
POST /raft/request HTTP/1.1
Host: localhost:8002
Content-Type: application/json

"Some random command to apply!"
```

### Embedded Server

<!------------------------------------------------------>
<!------------------------------------------------------>

<a name="Reactive">

## Reactive

<!------------------------------------------------------>

<a name="Reactive-ClientRequests">

### Client Requests

<!------------------------------------------------------>
