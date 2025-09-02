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

## ROUTES(路由)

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

## PROCESSORS(處理器)

processor 是 Camel 的核心概念，代表能夠使用、建立或修改傳入 `exchange` 的節點。

下圖顯示了處理器之間的流程。在路由過程中，`exchange` 從一個 processor 流向另一個 processor；因此，可以將路由視為具有專用 processor 作為節點的圖，以及將一個 processor 的輸出連接到另一個 processor 輸入的線，processor 可以是 EIP 的實作、特定元件的生產者或自己的自訂建立。

![](https://camel.apache.org/manual/_images/images/message_flow_in_route.png)

在每個處理器步驟中，上一個步驟的輸出 (out) 訊息是下一個步驟的輸入 (in) 訊息。在許多情況下，processor 不會設定 out 訊息，因此在這種情況下，in 訊息將被重複使用。交換模式 (exchange pattern) 決定了路由結束後是否需要向路由的呼叫者發送回應。如果交換模式 (MEP) 為 InOnly，則不會發送回覆訊息；如果是 InOut，Camel 將取得最後一個步驟的輸出訊息並將其傳回。

## COMPONENT(組件)

Component 是 Camel 中的主要擴展點。從程式設計的角度來看，Component 相當簡單，它們與 URI 中使用的名稱相關聯，並且充當 endpoint 工廠。例如，FileComponent 由 URI 中的檔案引用，並建立 FileEndpoints，endpoint 可能是 Camel 中更基本的概念。

## ENDPOINT(端點)

endpoint 是 Camel 抽象，它對通道的末端進行建模，系統可以透過該通道發送或接收訊息。

![](https://camel.apache.org/manual/_images/images/MessageEndpointSolution.gif)

在 Camel 中，可以使用 URI 設定端點，例如 `file:data/inbox?delay=5000`，並且也可以透過這種方式引用端點。在運作時，Camel 會根據 URI 表示法尋找端點。下圖顯示了其工作原理。

![](https://camel.apache.org/manual/_images/images/endpoint-uri-syntax.png)

Scheme (1) 表示哪個 Camel 元件(範例是 file)處理該類型的端點。在這種情況下，檔案的方案選擇 `FileComponent`。然後，`FileComponent` 將充當工廠，根據 URI 的其餘部分建立 `FileEndpoint`。上下文路徑(Context path) data/inbox (2) 告訴 `FileComponent` 起始資料夾是 `data/inbox`。選項(Option)，delay=5000 (3) 表示應以 5 秒的間隔輪詢檔案。

下圖顯示了 endpoint 如何與 exchange、producer 和 consumer 一起工作。

![](https://camel.apache.org/manual/_images/images/endpoint-factory.png)

endpoint 充當工廠，用於創建能夠接收訊息並將訊息發送到特定端點的 producer 和 consumer。

## PRODUCER(生產者)
生產者是 Camel 抽象，指的是能夠向 endpoint 發送訊息的實體。當訊息傳送到 endpoint 時，生產者會處理取得與該特定端點相容的訊息資料的細節。

## CONSUMER(消費者)

- 消費者是接收來自外部系統產生的訊息的服務。它會將這些訊息封裝成 exchange(交換)，然後傳送到 Camel 進行處理。消費者是 Camel 路由中交換的來源，為了創建一個新的交換，消費者會使用包含要消耗的有效載荷 (payload) 的端點 (endpoint)。
- 處理器用於啟動 Camel 路由引擎對交換進行路由。它會處理交換中的消息，並可以根據需要修改訊息內容或將訊息路由到其他處理器。

Camel 有兩種消費者：event-driven consumers 和 polling consumers。這些消費者之間的差異很重要，因為有助於解決不同的問題。

### EVENT DRIVEN CONSUMER

event-driven consumer，如下圖:

![](https://camel.apache.org/manual/_images/images/EventDrivenConsumerSolution.gif)

這種消費者主要與客戶端/伺服器架構(client-server architectures) 和 Web 服務相關。在 EIP 領域中它也被稱為*非同步接收器*。事件驅動的使用者會偵聽特定的訊息傳遞通道，例如 TCP/IP port、JMS Queue、Amazon SQS queue、WebSocket 等。然後它等待客戶端向它發送訊息，當訊息到達時，消費者被喚醒並獲取訊息進行處理。

### POLLING CONSUMER / SCHEDULED POLLING CONSUMER

與 event-driven consumer 相比 Polling Consumer 主動從特定來源，例如 FTP 伺服器取得訊息。Polling Consumer 者在 EIP 術語中也稱為*同步接收者*，因為在處理當前訊息之前，它不會輪詢更多訊息。輪詢用戶的常見風格是計劃輪詢使用者，它按計劃的時間間隔進行輪詢，檔案、FTP 和電子郵件元件都使用 Scheduled Polling Consumer。

![](https://camel.apache.org/components/4.14.x/eips/_images/eip/PollingConsumerSolution.gif)

## Example

```java
public class App {
    public static void main(String[] args) throws Exception {
        CamelContext context = new DefaultCamelContext();
        context.addRoutes( 
            new RouteBuilder() {
                public void configure() throws Exception {
                    from("file:data/inbox?noop=true")
                    .to("file:data/outbox");
                };
            }
           
        );

        context.start();
        Thread.sleep(10000);
        context.stop();
    }
}
```

範例中，首先建立 `CamelContext`，即 Camel 執行期間(runtime)。接著，可以使用 `RouteBuilder` 和 Java DSL 新增路由邏輯(from ... to)。透過使用 DSL，乾淨簡潔讓 Camel 實例化 Component、endpoint、consumer、producer 等。所需要關注的就是路由。然而，在後台 Camel 正在存取 `FileComponent`，並將其用作工廠來創建端點及其生產者，相同的 `FileComponent` 也用於建立消費者端。