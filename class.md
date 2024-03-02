### class
```mermaid
classDiagram
  IOTaskManager --* Accept
  IOTaskManager --* ReadRequest
  IOTaskManager --* WriteResponse
  Accept --|> IOTask
  ReadRequest --|> IOTask
  WriteResponse --|> IOTask
  ReadRequest ..> RequestParser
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
  class HTTPResponse {
  }
```