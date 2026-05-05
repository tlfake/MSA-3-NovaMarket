# Обновленная архитектура NovaMarket для истории покупок

## Контекст решения

Во втором задании добавлен сценарий просмотра истории покупок. Требование к интерфейсам - быстрый отклик, поэтому история заказов не собирается синхронно из `Order Service`, `Payment Service`, `Delivery Service`, `Catalog Service` и `Review Service` на каждый запрос пользователя. Вместо этого добавлен отдельный `Order History Query Service`, который подписывается на события и хранит готовую read-модель для экранов списка и деталей заказа.

## Контейнерная диаграмма C2

```mermaid
C4Container
title NovaMarket. Updated container diagram for purchase history (C2)

Person(buyer, "Покупатель", "Просматривает каталог, оформляет заказы, смотрит историю покупок")
Person(seller, "Продавец", "Получает оплаченные заказы и отслеживает подготовку")

System_Ext(paymentGateway, "Платежный шлюз", "Списание, возврат и фискальный чек")
System_Ext(logisticsProvider, "Логистический провайдер", "Заявки на доставку, трек-номер и статусы")

System_Boundary(novaMarket, "NovaMarket") {
  Container(mobileApp, "Mobile App", "iOS / Android", "Покупательский клиент")
  Container(sellerCabinet, "Seller Cabinet", "Web UI", "Интерфейс продавца")
  Container(apiGateway, "API Gateway", "NGINX", "TLS, маршрутизация REST API, rate limit")

  Container(authService, "Auth Service", "Service + DB", "Пользователи, продавцы, роли")
  Container(catalogService, "Catalog Service", "Service + DB", "Карточки товаров, цены, фото, категории")
  Container(reviewService, "Review Service", "Service + DB", "Отзывы, оценки и агрегированный рейтинг")
  Container(cartService, "Cart Service", "Service + DB", "Корзина и команда повторного заказа")
  Container(orderService, "Order Service", "Service + DB", "Заказы, жизненный цикл заказа, события статусов")
  Container(orderHistoryService, "Order History Query Service", "Service + Read DB", "Денормализованная история покупок для быстрых экранов чтения")
  Container(sellerService, "Seller Service", "Service + DB", "Рабочий список заказов продавца")
  Container(inventoryService, "Inventory Service", "Service + DB", "Остатки, резервы, снятие резерва")
  Container(paymentService, "Payment Service", "Service + DB", "Платежи, привязанные карты, возвраты, чеки")
  Container(deliveryService, "Delivery Service", "Service + DB", "Доставка, ETA, трек-номер, статусы отправления")
  Container(notificationService, "Notification Service", "Service", "Push/email/SMS-уведомления")
  Container(eventBroker, "Event Broker", "Kafka / RabbitMQ", "Доменные события, retry, DLQ")
}

Rel(buyer, mobileApp, "Использует")
Rel(seller, sellerCabinet, "Использует")

Rel(mobileApp, apiGateway, "Команды и запросы покупателя", "HTTPS/REST")
Rel(sellerCabinet, apiGateway, "Запросы продавца", "HTTPS/REST")

Rel(apiGateway, authService, "Проверка токенов и ролей", "REST")
Rel(apiGateway, catalogService, "Каталог и карточка товара", "REST")
Rel(apiGateway, reviewService, "Оставить отзыв", "REST")
Rel(apiGateway, cartService, "Корзина и повторить заказ", "REST")
Rel(apiGateway, orderService, "Оформление заказа и текущий статус", "REST")
Rel(apiGateway, orderHistoryService, "История покупок и детали заказа", "REST")
Rel(apiGateway, paymentService, "Скачать чек", "REST")
Rel(apiGateway, sellerService, "Заказы продавца", "REST")

Rel(catalogService, eventBroker, "ProductUpdated, PriceChanged, OrderItemsValidated", "publish")
Rel(reviewService, eventBroker, "ReviewCreated, ProductRatingChanged", "publish")
Rel(cartService, eventBroker, "CartChanged", "publish")
Rel(orderService, eventBroker, "OrderCreated, OrderPaid, OrderReadyForDelivery, OrderCancelled", "publish")
Rel(inventoryService, eventBroker, "StockReserved, StockReleased, StockReservationFailed", "publish")
Rel(paymentService, eventBroker, "PaymentSucceeded, PaymentFailed, RefundSucceeded, ReceiptIssued", "publish")
Rel(deliveryService, eventBroker, "DeliveryCreated, DeliveryCreationFailed, ShipmentStatusChanged", "publish")

Rel(eventBroker, orderHistoryService, "OrderCreated, OrderPaid, OrderReadyForDelivery, OrderCancelled, PaymentSucceeded, RefundSucceeded, ReceiptIssued, DeliveryCreated, ShipmentStatusChanged, ReviewCreated", "consume")
Rel(eventBroker, catalogService, "StockLevelChanged, ProductRatingChanged", "consume")
Rel(eventBroker, orderService, "PaymentSucceeded, PaymentFailed, DeliveryCreated, DeliveryCreationFailed, RefundSucceeded, ShipmentStatusChanged", "consume")
Rel(eventBroker, inventoryService, "OrderItemsValidated, PaymentFailed, RefundSucceeded", "consume")
Rel(eventBroker, paymentService, "StockReserved, DeliveryCreationFailed", "consume")
Rel(eventBroker, deliveryService, "PaymentSucceeded", "consume")
Rel(eventBroker, sellerService, "OrderReadyForDelivery, OrderCancelled, ShipmentStatusChanged", "consume")
Rel(eventBroker, notificationService, "OrderPaid, OrderReadyForDelivery, OrderCancelled, PaymentFailed, ShipmentStatusChanged", "consume")

Rel(paymentService, paymentGateway, "Списать, вернуть деньги, получить чек", "HTTPS/API")
Rel(deliveryService, logisticsProvider, "Создать доставку и получить обновления", "HTTPS/API")

UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

## Read-модель истории заказов

`Order History Query Service` хранит данные, которые нужны мобильному приложению без дополнительных синхронных вызовов в доменные сервисы.

| Поле read-модели | Источник |
| --- | --- |
| `orderId`, `buyerId`, `createdAt`, `finalStatus` | `OrderCreated`, `OrderPaid`, `OrderCancelled`, `ShipmentStatusChanged` |
| Состав заказа: `productId`, название, количество, цена на момент покупки | `OrderCreated` с immutable-снимком строк заказа |
| Итоговая сумма, способ оплаты, `paymentId` | `PaymentSucceeded`, `PaymentFailed`, `RefundSucceeded` |
| Способ доставки, адрес, ETA, трек-номер | `DeliveryCreated`, `ShipmentStatusChanged` |
| `receiptId` или `receiptUrl` | `ReceiptIssued` |
| Доступность действий `downloadReceipt`, `leaveReview`, `orderAgain` | Рассчитывается read-сервисом по статусу заказа, наличию нужных идентификаторов и событиям `ReviewCreated` |

## Поток чтения и команд

| Действие пользователя | Маршрут | Поведение |
| --- | --- | --- |
| Открыть список покупок | `GET /me/order-history` | API Gateway обращается только к `Order History Query Service`; ответ содержит краткие карточки заказов. |
| Открыть детали заказа | `GET /me/order-history/{orderId}` | Read-сервис возвращает состав, суммы, доставку, оплату, финальный статус и доступные действия. |
| Скачать чек | `GET /payments/{paymentId}/receipt` | Gateway маршрутизирует запрос в `Payment Service`, который проверяет владельца и отдает чек или ссылку. |
| Оставить отзыв | `POST /products/{productId}/reviews` | Команда идет в `Review Service`; после публикации `ReviewCreated` рейтинг обновится асинхронно. |
| Заказать снова | `POST /cart/reorder` | Команда идет в `Cart Service`; текущие цены и наличие будут проверены заново при оформлении нового заказа. |

## Ключевые свойства

| Свойство | Как достигается |
| --- | --- |
| Быстрый отклик | Один запрос к read-сервису вместо API Composition по нескольким сервисам. Read DB индексируется по `buyerId`, `createdAt` и `orderId`. |
| Корректная история | В заказе хранится снимок названий, количества и цен на момент покупки; изменения каталога не переписывают прошлые покупки. |
| Масштабирование чтения | `Order History Query Service` можно масштабировать отдельно от write-сервисов и вынести read DB в реплики. |
| Допустимая задержка обновления | История является eventually consistent; после нового события read-модель обновляется асинхронно. |
| Надежная доставка событий | Обработчики используют inbox/idempotency и сохраняют позицию обработанного события. Ошибочные события уходят в DLQ для разбора. |
