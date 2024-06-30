在 enterprise messaging systems 中，路由是從輸入佇列中取得訊息並根據一組條件將訊息傳送到多個輸出佇列之一的過程，如下圖所示。輸入和輸出佇列不知道它們之間的條件，條件邏輯與訊息消費者和生產者解耦。

![](https://camel.apache.org/components/4.4.x/eips/_images/eip/MessageRouter.gif)

路由(Route)它被定義為訊息的逐步傳遞，該訊息源自於充當消費者角色的端點。消費者可以從*外部服務接收訊息，在系統上輪詢訊息，甚至建立訊息本身*。
