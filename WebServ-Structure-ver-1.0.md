# WebServ Structure 1.0
- 작성일 : 2023-01-16 

```mermaid
flowchart TD
    a4-->|HTTP OUTPUT|client
    client-->|HTTP INPUT|a1
    config-->a3
    files-->a5
    subgraph client
    c((HTTP client))
    end
    subgraph server
    a3[initProcessor]-->|Server launched|a1 
    a1[ReqHandler]-->CoreController
      subgraph CoreController
         a5[MethodProcessor]
            subgraph processingPart
                a7[normal index.HTML]
                a8[CGI Program]
            end
         a6[MsgComposer]
        a5---processingPart---a6
      end
    a6-->a4[ResHandler]
    a9((Logger))
    a10((ErrorHandler))
    a10 ---|서버 전체에서는 어디서든 로깅 호출| a9
    end
    subgraph config
    cf[webserv.config]
    end
    subgraph files
    f[target.html]
    f2[CGI executable files]
    end
```

- InitProcessor
    - configure file 읽고 유효성 검사 
    - configure file 클래스 인스턴스 
    - Server init 
- ReqHandler 
    - listen
    - client 이벤트 발생 시 client HTTP 메시지를 수용한다. 
    - validation 검사를 통해 Client 와 커넥션을 맺을 지 검사한다. 
    - ResController 에서 처리 가능한 형태로 파싱을 마무리하고, 이를 전달한다. 
- CoreController 
    - MethodProcessor 
        - 메소드를 기준으로 나눠져서, 각각에 대한 적절한 처리를 진행한다.
        - CGI 처리 파트로 전달 및 반환값 받기
    - MsgComposer
        - 최종 정리된 entity 에서 최종 메시지를 합성함
        - HTTP response 제작
- ResHandler 
    - Client에게 전달 역할
    - 성공적인 전달 이후 logging 진행 
    - set cookies
- LogHandler
    - 로그 정보를 throw로 받거나, 최종 마무리와 함께 전달
    - 로깅 작업으로 파일 남김
    - 로깅을 바탕으로 Response Handling이 필요한 부분에서 작업 진행

```mermaid
---
title: Animal example
---
classDiagram
    note "From Duck till Zebra"
    Animal <|-- Duck
    note for Duck "can fly\ncan swim\ncan dive\ncan help in debugging"
    Animal <|-- Fish
    Animal <|-- Zebra
    Animal : +int age
    Animal : +String gender
    Animal: +isMammal()
    Animal: +mate()
    class Duck{
        +String beakColor
        +swim()
        +quack()
    }
    class Fish{
        -int sizeInFeet
        -canEat()
    }
    class Zebra{
        +bool is_wild
        +run()
    }
```