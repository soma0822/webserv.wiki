### class
```mermaid
classDiagram
  class IOTaskManager {
    -tasks: vector<IOTask>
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
  }
```