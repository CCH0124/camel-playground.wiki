## Routing and mediation engine

Camel 的核心功能是它的路由(Routing )和中介引擎(mediation engine)。路由引擎根據路由的配置選擇性轉發訊息。在 Camel 的例子中，路由是 `enterprise integration patterns` 和 `Domain-specific language` (DSL) 的組合來配置的。

## Extensive component library

Camel 提供很多個組件整合。這些組件使 Camel 能夠透過傳輸進行連接、使用 API 並理解資料格式。

## Enterprise integration patterns (EIPs)
Enterprise integration patterns（EIP） 不僅因為它們為給定問題提供了經過驗證的解決方案，而且還因為它們有助於定義和傳達問題本身。模式具有已知的流程定義，這使得溝通問題變得更加容易。 Camel 很大程度上是基於 EIP。Enterprise integration patterns 中所描述的模式和 Camel DSL 之間幾乎存在一對一的關係。

## Domain-specific language (DSL)
DSL 的目的是讓開發人員專注於整合問題而不是工具—程式語言。

## Payload-agnostic router
Camel 可以路由任何類型的有效負載，並不局限於 XML 等標準化格式有效負載。這種彈性表示著不必將有效負載轉換為規範格式以方便路由。

## Modular and pluggable architecture
Camel 具有模組化架構，允許將任何組件載入到 Camel 中，無論該組件是隨 Camel 一起提供的、來自第三方的還是自己客製化的。

## Plain Old Java Object (POJO) model
Java beans (or Plain Old Java Objects, POJOs) 在 Camel 中被視為重要的物件。Camel 致力於在整合專案中隨時隨地使用 bean。在許多地方，可以使用自己的自訂程式碼擴充 Camel 的內建功能。


## Easy configuration

為了直接在路由中設定端點，Camel 使用簡單直覺的 URI 設定。
```java
 from("file:data/inbox?recursive=true&include=.*txt$")...
```

## Automatic type converters
Camel 有內建的類型轉換器機制，附帶了多個轉換器。這樣不再需要配置類型轉換器規則來從 byte 陣列轉換為字串。如果需要轉換為 Camel 不支援的類型，可以建立自己的類型轉換器。

## Lightweight core ideal for microservices

Camel 的核心可以被認為是輕量級的，整個函示大小約為 4.9 MB，並且只有 1.3 MB 的運行時依賴項。這使得 Camel 可以輕鬆嵌入或部署在任何地方。例如 Spring application、Kubernetes。

## Cloud ready
除了 Camel 是雲端原生之外，Camel 還提供了許多用於與 SaaS 供應商連接的元件。

- Amazon DynamoDB, EC2, Kinesis, SimpleDB, SES, SNS, SQS, SWF, and S3
- Braintree (PayPal, Apple, Android Pay, and so on)
- Dropbox
- Facebook
- GitHub
- Google Big Query, Calendar, Drive, Mail, and Pub Sub
- HipChat
- LinkedIn 
- etc.

## Test kit

Camel 提供了一個測試套件，可以更輕鬆測試 Camel 應用程式。同樣的測試套件被廣泛用於測試 Camel 本身。此測試套件包含特定於測試的組件，例如可以協助模擬真實端點，它還允許設定 Camel 可以用來確定應用程式是否滿足要求或失敗的期望。

## Vibrant community 

Camel 有一個活躍的社群。

## Message Model

Camel 使用兩種抽象來建模訊息，

### Message

包含 Camel 中傳輸和路由資料的基本實體。

![](https://camel.apache.org/components/4.4.x/eips/_images/eip/MessageSolution.gif)

其中 Message 包含
- Body
- headers
- messageId
  - Message 的唯一 ID
- timestamp

[camel | message](https://camel.apache.org/components/4.4.x/eips/message.html)

### Exchange

用於訊息交換 Camel 的訊息。這種訊息交換有一條輸入訊息，以及一則作為回覆的輸出訊息。Exchange 是路由期間 Message 的容器。