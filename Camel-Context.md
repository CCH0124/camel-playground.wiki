## Camel Context
CamelContext 是一個運行時系統。通常，應用程式中有一個 CamelContext 實例。


![](https://camel.apache.org/manual/_images/images/camel-context.png)

CamelContext 提供對許多有用服務的存取，其中最值得注意的是 components、type converters、a registry、endpoints、routes、data formats 和 languages。

| Service | Description |
|---|---|
|components|包含所使用的組件|
|endpoints|包含已使用的端點|
|routes|被使用的 route|
|type converters|包含載入的類型轉換器。 Camel 有一種機制，可手動或自動從一種類型轉換為另一種類型。|
|data formats|包含載入的資料格式|
|registry|包含一個允許尋找 bean 的註冊表|
|languages|包含載入的語言。 Camel 可使用多種語言來建立表達式，例如 XPath 語言|
