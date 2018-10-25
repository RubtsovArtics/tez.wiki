## Списки

На каждой странице категорий отелей/туров или странице с результатами поиска необходимо передавать информацию об отелях/турах, просматриваемых сейчас пользователем. Формат передаваемой информации на примере кода:


```html
var dataLayer dataLayer = = window window..dataLayer dataLayer || || [
	[]
];;
dataLayer dataLayer..push push(({
	{
		'event'
		'event': : 'ecommerceGeneral'
		'ecommerceGeneral', , 'eventAction'
		'eventAction': : 'impressions'
		'impressions', , 'ecommerce'
		'ecommerce': : {
			{
				'currencyCode'
				'currencyCode': : 'RUB'
				'RUB', , 'impressions'
				'impressions': : [
					[{
						{
							'id'
							'id': : '12345'
							'12345'
							'name'
							'name': : 'Товар 1'
							'Товар 1', , 'brand'
							'brand': : 'Бренд товара'
							'Бренд товара', , 'category'
							'category': : 'Название категории'
							'Название категории', , 'position'
							'position': : 1 1, , 'price'
							'price': : '12.34'
							'12.34'
						}
					}, , {
						{
							'id'
							'id': : '67890'
							'67890'
							'name'
							'name': : 'Товар 2'
							'Товар 2', , 'brand'
							'brand': : 'Бренд товара'
							'Бренд товара', , 'category'
							'category': : 'Название категории'
							'Название категории', , 'position'
							'position': : 2 2, , 'price'
							'price': : '56.78'
							'56.78'
						}
					}]
				]
			}
		}
	}
}));
```

Как указано в примере, массив товаров задается атрибутом `impressions` . В случае, если категория имеет несколько страниц, то на каждой странице нужно передавать только те отели/туры, которые видит пользователь на конкретной странице навигации. Параметр `position` продукта является необязательным.

## Карточка
На странице карточки отеля/тура необходимо передавать информацию о том товаре, для которого просматривается детальная информация. Формат передаваемой информации на примере кода:

```html
var
var dataLayer dataLayer = = window window..dataLayer dataLayer || || [
	[]
];;
dataLayer dataLayer..push push(({
	{
		'event'
		'event': : 'ecommerceGeneral'
		'ecommerceGeneral', , 'eventAction'
		'eventAction': : 'details'
		'details', , 'ecommerce'
		'ecommerce': : {
			{
				'detail'
				'detail': : {
					{
						'actionField'
						'actionField': : {
							{
								'list'
								'list': : 'Из поиска'
								'Из поиска'
							}
						}, , 'products'
						'products': : [
							[{
								{
									'id'
									'id': : '12345'
									'12345'
									'name'
									'name': : 'Товар 1'
									'Товар 1', , 'brand'
									'brand': : 'Бренд товара'
									'Бренд товара', , 'category'
									'category': : 'Название категории'
									'Название категории', , 'price'
									'price': : '12.34'
									'12.34'
								}
							}]
						]
					}
				}
			}
		}
	}
}));
```
Как указано в примере, для этого действия в массиве товаров должен передаваться ровно 1 товар. При наличии возможности идентификации того, откуда пользователь перешел на карточку тура/отеля (например, из страницы категории, из поиска по товарам или из избранного), эту информацию следует передавать с параметром actionField.list , как и указано в примере. Если возможности идентифицировать просмотр нет, то передавать actionField не обязательно.

## Процесс оформления

Для всей воронки оформления бронирования на каждом отдельном этапе необходимо передавать информацию об этапе и составе оформляемого тура. Формат передаваемой информации на примере кода:
```
var dataLayer dataLayer = = window window..dataLayer dataLayer || || [
	[]
];;
dataLayer dataLayer..push push(({
	{
		'event'
		'event': : 'ecommerceGeneral'
		'ecommerceGeneral', , 'eventAction'
		'eventAction': : 'checkout'
		'checkout', , 'ecommerce'
		'ecommerce': : {
			{
				'checkout'
				'checkout': : {
					{
						'actionField'
						'actionField': : {
							{
								'step'
								'step': : 1 1, , 'option'
								'option': : 'address'
								'address'
							}
						}, , 'products'
						'products': : [
							[{
								{
									'id'
									'id': : '12345'
									'12345'
									'name'
									'name': : 'Товар 1'
									'Товар 1', , 'brand'
									'brand': : 'Бренд товара'
									'Бренд товара', , 'category'
									'category': : 'Название категории'
									'Название категории', , 'quantity'
									'quantity': : 1 1, , 'price'
									'price': : '12.34'
									'12.34'
								}
							}, , {
								{
									'id'
									'id': : '67890'
									'67890'
									'name'
									'name': : 'Товар 2'
									'Товар 2', , 'brand'
									'brand': : 'Бренд товара'
									'Бренд товара', , 'category'
									'category': : 'Название категории'
									'Название категории', , 'quantity'
									'quantity': : 2 2, , 'price'
									'price': : '56.78'
									'56.78'
								}
							}]
						]
					}
				}
			}
		}
	}
}));
```