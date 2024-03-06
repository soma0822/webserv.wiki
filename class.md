### class
```mermaid
classDiagram
  Server ..> IOTaskManager: uses
  Server ..> ConfigParser: uses
  Server -- Accept: creates
  IOTaskManager --* Accept
  IOTaskManager --* ReadRequest
  IOTaskManager --* WriteResponse
  Accept ..|> IOTask
  ReadRequest ..|> IOTask
  WriteResponse ..|> IOTask
  ReadRequest ..> RequestParser: creates
  ReadRequest ..> RequestHandler: uses
  RequestHandler ..> HTTPRequest
  RequestHandler ..> HTTPResponse: creates
  class Server {
    +Run() void
  }
  class IOTaskManager {
    -vector<IOTask> tasks_
    +Add()
    +Remove()
  }
  class IOTask {
    +Execute() = 0
  }
  class Accept {
  }
  class ReadRequest {
  }
  class WriteResponse {
  }
  class RequestParser {
    +ParseRequest(str row_request) HTTPRequest **
  }
  class HTTPRequest {
  }
  class RequestHandler {
    +Handle(IConfig config, const HTTPRequest *request, const str &port): HTTPResponse **
  }
  class HTTPResponse {
  }

  ConfigParser --> Config: creates
  ConfigParser --> ServerParser: uses
  ServerParser --> LocationParser: uses
  ServerParser --> ServerContext: creates
  LocationParser --> LocationContext: creates
  class Config {
  }
  class ConfigParser {
  }
  class ServerParser {
  }
  class LocationParser {
  }
  class ServerContext {
  }
  class LocationContext {
  }
```