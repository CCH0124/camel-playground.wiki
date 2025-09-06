將探討了訊息路由這個 Camel 最基本也最重要的功能，並引導我們如何以各種方式建立和管理路由規則。

本章詳細介紹了 Camel 中的訊息路由概念，並透過 Rider Auto Parts 的虛構案例來貫穿。主要內容涵蓋以下幾個面向：

#### 1. 訊息路由概觀 (Overview of Routing)
在 Camel 中，*路由是一個更為通用的概念，它被定義為訊息一步一步的移動過程*。這個過程始於一個作為 `Consumer` 的端點（Endpoint），它從外部服務接收訊息、輪詢系統獲取訊息，甚至自己創建訊息。接著，這個訊息流會通過一個或多個處理節點（Processing Node），這些節點可以是企業整合模式（Enterprise Integration Patterns, EIPs）、處理器（Processor）、攔截器（Interceptor）或自定義的組件。最終，訊息會被傳送到一個作為 `Producer` 的目標端點。一個路由可能包含多個處理組件來修改訊息或將其傳送到其他位置，也可能沒有，形成一個簡單的管道（pipeline）。

#### 2. 理解端點 (Understanding Endpoints)
端點是 Camel 中抽象地表示系統可以發送或接收訊息的通道末端。這是 Camel 連接不同系統的關鍵。

*   **端點 URI (Endpoint URI):** Camel 使用 URI 來配置端點，例如 `file:data/inbox?delay=5000`。一個端點 URI 包含三個部分：
    1.  **Scheme:** 表示處理該端點類型的 Camel 組件。例如，`file` 方案會選擇 `FileComponent`。
    2.  **Context Path (上下文路徑):** 提供組件所需的額外資訊。例如，`data/inbox` 告訴 `FileComponent` 起始資料夾。
    3.  **Options (選項):** 提供配置組件行為的鍵值對。例如，`delay=5000` 表示每 5 秒輪詢檔案。
*   **FTP 端點 (FTP Endpoint):** 用於從 FTP 伺服器消費（Consume）或發送（Send）檔案。URI 範例：`ftp://rider.com/orders?username=rider&password=secret`。
*   **JMS 端點 (JMS Endpoint):** 用於與 Java Message Service 佇列或主題互動。URI 範例：`jms:queue:incomingOrders`。JMS 組件通常會提供預設值，例如預設發送到佇列而不是主題(topic)。

#### 3. 創建路由 (Creating Routes)
Camel 提供了兩種主要的 DSL (Domain Specific Language) 來定義路由規則：Java DSL 和 XML DSL。

*   **Java DSL (Java-based Domain Specific Language):**
    *   **RouteBuilder:** 路由是透過繼承抽象類別 `org.apache.camel.builder.RouteBuilder` 並實現其 `configure` 方法來定義的。一個 `RouteBuilder` 可以創建多個路由。
    *   **`from()` 和 `to()` 方法:** 路由通常從 `from()` 方法開始，指定訊息的來源端點，然後使用 `to()` 方法指定訊息的目標端點。例如：`from("file:data/inbox?noop=true").to("file:data/outbox");`。
    *   **Processor:** 可以透過 `process()` 方法在路由中插入自定義的邏輯。`Processor` 介面只有一個 `process(Exchange exchange)` 方法，允許完全訪問和操作訊息交換（Exchange）。所有的 EIPs 在 Camel 中都作為 `Processor` 實現。
    ```java
    public class MqttRouter extends RouteBuilder {
        @Override
        public void configure() throws Exception {
        }
    }
    ```
*   **DSL 選擇考量 (Choosing Which DSL):** 選擇 Java DSL 或 XML DSL 主要取決於個人偏好。Java DSL 提供自動完成和完整的 Java 語言能力，而 XML DSL 則適合喜歡 XML 配置或系統管理員。

#### 4. Endpoints Revisited

探討更進階的端點配置方式，讓路由更具彈性和動態性。

*   **發送到動態端點 (`toD()`)：**
    *   傳統的 `to()` 方法在 Camel 啟動時評估 URI，是靜態的。
    *   `toD()` 方法允許端點 URI 在**運行時**根據訊息內容動態生成。
    *   通常結合 Camel 的 **Simple 語言**，使用 `${}` 佔位符從訊息 Header 或 Body 中提取值。例如：`.toD("jms:queue:${header.myDest}");`。
*   **在端點 URI 中使用屬性佔位符：**
    *   將端點 URI 的部分或全部外部化，以便在不同環境中輕鬆配置。
    *   **Camel 的 Properties Component：**
        *   內建於 `camel-core`，無需 Spring。
        *   支援所有 DSL (Java DSL, Spring XML, Blueprint OSGi XML)。
        *   使用 `{{key}}` 語法引用屬性，例如。
        *   可透過 Spring bean 或 `<propertyPlaceholder>` 元素配置 `PropertiesComponent`。
    *   **Spring 的屬性佔位符：**
        *   使用 `${key}` 語法。
        *   **比較：** Camel 的 `PropertiesComponent` 更強大和靈活，不限於 Spring，且佔位符可出現在路由定義的任何位置。
    ```java
        @Override
    public void configure() throws Exception {
        from("file:src/data?noop=true")
            .to("jms:{{myDest}}");                                             
        from("jms:incomingOrders")
            .to("mock:incomingOrders");                
    }
    ```
*   **在端點 URI 中使用原始值：**
    *   用於在 URI 中包含特殊字元而無需編碼，例如 FTP 密碼。這樣可以提高可讀性，儘管安全性考量通常應避免直接暴露密碼 
*   **在端點 URI 中引用 Registry Bean：**
    *   當端點選項值需要一個物件實例時，可以使用 `#` 語法引用 Camel Registry（類似 Spring IoC 容器）中註冊的 Bean。
    *   **範例：** 定義一個檔案過濾器 Bean (例如 `OrderFileFilter`)，將其綁定到 Registry (`registry.bind("myFilter", ...)`)，然後在端點 URI 中引用：`from("ftp://...?filter=#myFilter")`。


#### 5. 路由與 EIPs (Routing and EIPs)
Camel 實現了許多企業整合模式 (EIPs)，本章介紹了其中一些基礎且常用的模式。

*   **基於內容的路由 (Content-Based Router, CBR):**
    *   **`choice()` / `<choice>`:** 用於根據訊息內容進行條件性路由。
    *   **`when()` / `<when>`:** 定義一個條件和對應的路由路徑。條件通常使用 `Predicate` 或 `Simple` 語言表達式。
    *   **`otherwise()` / `<otherwise>`:** 定義當所有 `when` 條件都不匹配時的預設路由路徑。
    *   **`end()` / `</choice>`:** 結束 `choice` 區塊，允許訊息流在 CBR 之後繼續路由。
    *   **`stop()` / `<stop/>`:** 停止訊息在當前路由路徑中的進一步處理。
    *   **Simple 語言:** Camel 自帶的輕量級表達式語言，常用於條件判斷和訊息轉換。例如 `${header.CamelFileName} ends with '.xml'`。
*   **訊息過濾器 (Message Filter):**
    *   **`filter()` / `<filter>`:** 根據一個 `Predicate` 或表達式來過濾訊息，只允許滿足條件的訊息繼續路由。例如，可以使用 XPath 表達式來過濾 XML 訊息。
*   **多播 (Multicast):**
    *   **`multicast()` / `<multicast>`:** 將訊息的副本發送到多個預先知道且靜態的目的地。
    *   **`stopOnException()`:** 配置多播時，如果一個目的地處理失敗，是否停止向其他目的地發送。
*   **收件人列表 (Recipient List):**
    *   **`recipientList()` / `<recipientList>`:** 根據訊息內容動態生成目的地列表，並將訊息副本發送給這些目的地。與 `multicast` 的主要區別在於目的地是動態的。
    *   **表達式:** 目的地列表通常由一個表達式生成，該表達式返回一個可迭代的值。
    *   **`@RecipientList` Annotation:** 可以在 Java Bean 方法上使用此註解，讓 Camel 自動從方法返回值生成收件人列表。
*   **探測 (Wire Tap):**
    *   **`wireTap()` / `<wireTap>`:** 將訊息的副本發送到一個次要通道進行異步處理或監控（例如審計），而原始訊息繼續在主路由中流動。它使用 `InOnly` MEP，因此不會等待回應。

#### 5. 總結與最佳實踐 (Summary and Best Practices)
本章強調了訊息路由是 Camel 最重要的功能之一。透過 Java DSL 或 XML DSL，開發者可以清晰簡潔地定義路由規則，並利用 EIPs 解決常見的整合問題。

*   **訊息路由的核心:** Camel 是一個主要用於路由訊息的框架，能連接多種傳輸協議和 API。
*   **DSL 的應用:** Java DSL 提供程式碼自動完成和 Java 語言的強大功能；XML DSL 則允許不寫 Java 程式碼來定義路由規則。
*   **EIPs 的運用:** 掌握 EIPs 的實作（如 Content-Based Router、Message Filter、Multicast、Recipient List 和 Wire Tap）對於構建有用的 Camel 應用至關重要。

這個章節為 Camel 的核心功能奠定了基礎，後續章節會在此基礎上探討資料轉換、Bean 的使用、更複雜的 EIPs 等。