# Архитектура приложения NovaMarket

## Контекст решения

MVP стартует с мобильного приложения для покупателей, кабинета продавца, API Gateway на NGINX и набора микросервисов с собственными хранилищами. Для событийного взаимодействия используется брокер сообщений. События публикуются через outbox, а обработчики используют inbox/idempotency, чтобы повторная доставка событий не ломала Saga.

## Контейнерная диаграмма C2

```mermaid
C4Container
title NovaMarket. Container diagram (C2)

Person(buyer, "Покупатель", "Смотрит каталог, оформляет заказ и отслеживает доставку")
Person(seller, "Продавец", "Получает новые оплаченные заказы и видит статусы подготовки")

System_Ext(paymentGateway, "Платежный шлюз", "Авторизация, списание и возврат платежей")
System_Ext(logisticsProvider, "Логистический провайдер", "Создание доставки, трек-номер и статусы отправления")

System_Boundary(novaMarket, "NovaMarket") {
  Container(mobileApp, "Mobile App", "iOS / Android", "Клиентский канал покупателей")
  Container(sellerCabinet, "Seller Cabinet", "Web UI", "Кабинет продавца для обработки оплаченных заказов")
  Container(apiGateway, "API Gateway", "NGINX", "Единая точка входа, TLS, маршрутизация REST API")
  Container(authService, "Auth Service", "Service + DB", "Пользователи, продавцы, токены и роли")
  Container(catalogService, "Catalog Service", "Service + DB", "Карточки товаров, категории, цены, фото и описание")
  Container(reviewService, "Review Service", "Service + DB", "Отзывы покупателей и агрегированный рейтинг товара")
  Container(cartService, "Cart Service", "Service + DB", "Корзина покупателя до оформления заказа")
  Container(orderService, "Order Service", "Service + DB", "Заказы, статус заказа и старт Saga оформления")
  Container(sellerService, "Seller Service", "Service + DB", "Заказы продавца и задачи на подготовку товаров")
  Container(inventoryService, "Inventory Service", "Service + DB", "Остатки, проверка доступности и резервирование товаров")
  Container(paymentService, "Payment Service", "Service + DB", "Платежи, привязанные карты, списания и возвраты")
  Container(deliveryService, "Delivery Service", "Service + DB", "Заявки на доставку, трек-номер и ETA")
  Container(notificationService, "Notification Service", "Service", "Push/email/SMS-уведомления покупателям и продавцам")
  Container(eventBroker, "Event Broker", "Kafka / RabbitMQ", "Топики доменных событий и событий компенсации")
}

Rel(buyer, mobileApp, "Использует")
Rel(seller, sellerCabinet, "Использует")

Rel(mobileApp, apiGateway, "Команды и запросы покупателя", "HTTPS/REST")
Rel(sellerCabinet, apiGateway, "Команды и запросы продавца", "HTTPS/REST")

Rel(apiGateway, authService, "Проверка токенов и ролей", "REST")
Rel(apiGateway, catalogService, "Каталог, фильтры, карточка товара", "REST")
Rel(apiGateway, reviewService, "Отзывы и рейтинг", "REST")
Rel(apiGateway, cartService, "Добавление и изменение корзины", "REST")
Rel(apiGateway, orderService, "Оформление заказа и просмотр статуса", "REST")
Rel(apiGateway, sellerService, "Заказы продавца и статусы подготовки", "REST")

Rel(catalogService, eventBroker, "ProductUpdated, PriceChanged, OrderItemsValidated, OrderItemsValidationFailed", "publish")
Rel(reviewService, eventBroker, "ReviewCreated, ProductRatingChanged", "publish")
Rel(cartService, eventBroker, "CartChanged", "publish")
Rel(orderService, eventBroker, "OrderCreated, OrderPaid, OrderReadyForDelivery, OrderCancelled", "publish")
Rel(inventoryService, eventBroker, "StockReserved, StockReservationFailed, StockReleased, StockLevelChanged", "publish")
Rel(paymentService, eventBroker, "PaymentRequested, PaymentSucceeded, PaymentFailed, RefundRequested, RefundSucceeded, RefundFailed", "publish")
Rel(deliveryService, eventBroker, "DeliveryCreated, DeliveryCreationFailed, ShipmentStatusChanged", "publish")
Rel(eventBroker, catalogService, "OrderCreated, StockLevelChanged, ProductRatingChanged", "consume")
Rel(eventBroker, orderService, "OrderItemsValidated, StockReserved, PaymentSucceeded, PaymentFailed, DeliveryCreated, failure/compensation events", "consume")
Rel(eventBroker, inventoryService, "OrderItemsValidated, PaymentFailed, RefundSucceeded", "consume")
Rel(eventBroker, paymentService, "StockReserved, DeliveryCreationFailed", "consume")
Rel(eventBroker, deliveryService, "PaymentSucceeded", "consume")
Rel(eventBroker, sellerService, "OrderReadyForDelivery, ShipmentStatusChanged, OrderCancelled", "consume")
Rel(eventBroker, notificationService, "OrderPaid, OrderReadyForDelivery, OrderCancelled, PaymentFailed, ShipmentStatusChanged", "consume")

Rel(paymentService, paymentGateway, "Списать или вернуть деньги", "HTTPS/API")
Rel(deliveryService, logisticsProvider, "Создать доставку и получить статусы", "HTTPS/API")

UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

## Микросервисы и зоны ответственности

| Микросервис | Назначение | Основные события |
| --- | --- | --- |
| Auth Service | Аутентификация покупателей и продавцов, роли доступа. | Не участвует в Saga оформления заказа. |
| Catalog Service | Карточки товаров, категории, текущие цены, описание, фото. Поддерживает актуальность каталога через события остатков и рейтинга. | `ProductUpdated`, `PriceChanged`; consumes `StockLevelChanged`, `ProductRatingChanged`, `OrderCreated`. |
| Review Service | Хранит отзывы, пересчитывает рейтинг товара. | `ReviewCreated`, `ProductRatingChanged`. |
| Cart Service | Хранит корзины покупателей до оформления заказа. | `CartChanged`; передает состав корзины в команду создания заказа. |
| Order Service | Создает заказ, хранит статус, публикует стартовое событие Saga и реагирует на результаты других сервисов. | `OrderCreated`, `OrderPaid`, `OrderReadyForDelivery`, `OrderCancelled`; consumes payment, inventory and delivery events. |
| Seller Service | Хранит заказы продавца и список товаров, которые нужно подготовить к отправке. | Consumes `OrderReadyForDelivery`, `ShipmentStatusChanged`, `OrderCancelled`. |
| Inventory Service | Проверяет доступность товаров, резервирует и освобождает остатки. | `StockReserved`, `StockReservationFailed`, `StockReleased`, `StockLevelChanged`; consumes `OrderItemsValidated`, `PaymentFailed`, `RefundSucceeded`. |
| Payment Service | Запускает оплату, хранит платежные попытки, работает с привязанными картами и возвратами. | `PaymentRequested`, `PaymentSucceeded`, `PaymentFailed`, `RefundSucceeded`, `RefundFailed`; consumes `StockReserved`, `DeliveryCreationFailed`. |
| Delivery Service | Создает заявку на доставку, получает трек-номер и обновления от логистики. | `DeliveryCreated`, `DeliveryCreationFailed`, `ShipmentStatusChanged`; consumes `PaymentSucceeded`. |
| Notification Service | Уведомляет покупателя о статусах и продавца о заказе, который нужно подготовить. | Consumes `OrderPaid`, `OrderReadyForDelivery`, `OrderCancelled`, `PaymentFailed`, `ShipmentStatusChanged`. |

## Ключевые проектные решения

| Решение | Обоснование |
| --- | --- |
| Брокер событий как центральный транспорт | Несколько сервисов потребляют одни и те же события: например, `OrderReadyForDelivery` нужен заказам, продавцу и уведомлениям. Это упрощает подключение будущих сервисов рекомендаций, аналитики и антифрода. |
| Собственное хранилище на сервис | Сервисы масштабируются и эволюционируют независимо. Для пользовательских экранов используются локальные read-модели, обновляемые событиями. |
| Saga-хореография вместо оркестратора | Для MVP меньше инфраструктурной сложности, а границы ответственности остаются в доменных сервисах. Компенсации оформлены отдельными событиями. |
| Синхронные REST-запросы только для пользовательских команд и чтения | Действия пользователя должны получить быстрый ответ, а длительные этапы оформления заказа продолжаются асинхронно через события. |
