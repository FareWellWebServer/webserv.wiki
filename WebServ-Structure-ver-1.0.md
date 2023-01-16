
```mermaid
flowchart LR
    a4-->|HTTP OUTPUT|client
    client-->|HTTP INPUT|a1
    config-->a3
    files-->a5
    subgraph client
    c[HTTP client]
    end
    subgraph server
    a3[initProcessor]-->|Server launched|a1 
    a1[RequestHandler]-->ResponseController
      subgraph ResponseController
         a5[MethodProcessor]
         a6[MsgComposer]
      end
    ResponseController-->a4[ResponseHandler]
    end
    subgraph config
    cf[webserv.config]
    end
    subgraph files
    f[target.html]
    end
```