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

```JSON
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
