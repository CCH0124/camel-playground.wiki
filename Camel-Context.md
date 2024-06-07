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

## ROUTING ENGINE

它完成了所有繁重的工作，確保訊息正確路由。其在幕後工作。

## ROUTES

定義路由最簡單的方法是作為處理器鏈。在訊息傳遞應用程式中使用路由器的原因有很多。透過將客戶端與伺服器、生產者與消費者解耦，路由可以執行以下操作：

- 動態決定客戶端將呼叫哪個伺服器
  - 根據訊息內容或其他因素，在運行時動態選擇合適的服務器進行調用
- 提供靈活的方式來添加額外的處理
  - Camel Route 可以輕鬆插入額外的處理步驟，例如日誌記錄、資料轉換等
- 允許客戶端和伺服器獨立開發
  - 客戶端和伺服器的開發可以相互獨立進行，提高開發效率
- 不同系統來促進更好的設計實踐
  - Camel Route 鼓勵將功能拆分到獨立的服務中，提升系統的可維護性和可擴充性
- 允許出於測試目的而使用 mock 方式來封裝伺服器的客戶端
  - 可使用 mock 進行測試，而無需依賴真實的服務

Camel 中的每條 Route 都有一個唯一的識別碼，可以用來記錄、偵錯、監視以及啟動和停止路由。Route 只有一個訊息輸入來源，它們有效的綁定到輸入端點。如下範例：

```java
 from("jms:queue:A").to("jms:queue:D");
 from("jms:queue:B").to("jms:queue:D");
 from("jms:queue:C").to("jms:queue:D");
```

## DOMAIN SPECIFIC LANGUAGE (DSL)

Camel 定義了 DSL 是為了將 processors 和 endpoints 連接在一起以形成路由。下面是一個範例：

```java
from("file:data/inbox")
    .filter().xpath("/order[not(@test)]")
        .to("jms:queue:order");
```
這邊定義一個使用來自檔案端點的檔案的路由，然後訊息被路由到 `filter()` EIP，過濾器將使用 `XPath` 來測試訊息是否不是測試訂單。如果訊息不是測試訂單，則會將其轉發到 JMS 端點，否則訊息將被丟棄。

YAML
```yaml
- from:
    uri: "file:data/inbox"
    steps:
      - filter:
          xpath: "/order[not(@test)]"
          steps:
            - to: "jms:queue:order"

```

## PROCESSORS

processor 是 Camel 的核心概念，代表能夠使用、建立或修改傳入 `exchange` 的節點。

下圖顯示了處理器之間的流程。在路由過程中，`exchange` 從一個 processor 流向另一個 processor；因此，可以將路由視為具有專用 processor 作為節點的圖，以及將一個 processor 的輸出連接到另一個 processor 輸入的線，processor 可以是 EIP 的實作、特定元件的生產者或自己的自訂建立。

![](https://camel.apache.org/manual/_images/images/message_flow_in_route.png)

在每個處理器步驟中，上一個步驟的輸出 (out) 訊息是下一個步驟的輸入 (in) 訊息。在許多情況下，processor 不會設定 out 訊息，因此在這種情況下，in 訊息將被重複使用。交換模式 (exchange pattern) 決定了路由結束後是否需要向路由的呼叫者發送回應。如果交換模式 (MEP) 為 InOnly，則不會發送回覆訊息；如果是 InOut，Camel 將取得最後一個步驟的輸出訊息並將其傳回。

## COMPONENT