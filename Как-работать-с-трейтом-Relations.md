Задача этого [трейта](https://github.com/pozitronik/yii2-core-tools/blob/master/src/traits/Relations.php) - обеспечивать связность двух ActiveRecord-моделей с отношением "многие ко многим" или "один ко многим". Он позволяет сделать одну модель атрибутом другой, не описывая их взаимодействие.

Для примера опишем сущности "магазин" и "покупатель". Один и тот же покупатель может приходить в разные магазины, а в один магазин могут приходить разные покупатели.

```php
/**
 * @property int $id
 * @property string $name
 */
class Customers extends ActiveRecord {
/*...*/
}
```

```php
/**
 * @property int $id
 * @property string $name
 */
class Stores extends ActiveRecord {
/**.../
}
```

Мы хотим, чтобы у Customer sпоявился атрибут $relatedStores, возвращающий все посещённые магазины, а у Stores, соответственно, атрибут $relatedCustomers, возвращающий всех его покупателей. Эти атрибуты не должны быть read-only, т.е. код

```php
$customer = Customers::findOne($customerId);
$customer->relatedStores = Stores::findOne($storeId);
```
должен делать именно то, что написано.
Именно этим и занимается трейт.

Для обслуживания понадобится таблица, хранящая связь **customers.id**<=>**stores.id**. Для создания таких типовых миграций можно использовать класс миграции [RelationMigration](https://github.com/pozitronik/yii2-core-tools/blob/master/src/models/RelationMigration.php):

```php
class m000000_000000_relation_customers_stores extends RelationMigration {
	public string $table_name = 'relation_customers_to_stores';
	public string $first_key = 'customer_id';
	public string $second_key = 'store_id';
}
```

и ActiveRecord-класс с подключённым в нём трейтом:
```php
/**
 * @property int $id
 * @property int $customer_id Ключ пользователя
 * @property int $store_id Ключ магазина
 */
class RelationCustomersToStores extends ActiveRecord {
	use Relations;

	/**
	 * {@inheritdoc}
	 */
	public static function tableName():string {
		return 'relation_customers_to_stores';
	}

	/**
	 * {@inheritdoc}
	 */
	public function rules():array {
		return [
			[['customer_id', 'store_id'], 'required'],
			[['customer_id', 'store_id'], 'integer'],
			[['customer_id', 'store_id'], 'unique', 'targetAttribute' => ['customer_id', 'store_id']],
		];
	}

}
```

Теперь в основных моделях можно описать связи с этой таблицей и, через неё, нужные нам атрибуты:

```php
/**
 * @property int $id
 * @property string $name
 * @property RelationCustomersToStores $relationCustomersToStores Мы не будем использовать этот атрибут напрямую, но он понадобится нам для связи.
 * Если использовать viaTable, то можно обойтись и без этого атрибута.
 * @property Stores[] $relatedStores Все магазины покупателя
 */
class Customers extends ActiveRecord {

	/**
	 * @inheritDoc
	 */
	public function rules() {
		return [
			/*Маркируем related-атрибуты safe-валидатором, чтобы при сохранении вызывался сеттер атрибута*/
			[['relatedStores'], 'safe']
		];
	}

	/**
	 * @return ActiveQuery
	 */
	public function getRelationCustomersToStores():ActiveQuery {
		return $this->hasMany(RelationCustomersToStores::class, ['customer_id' => 'id']);
	}

	/**
	 * @return ActiveQuery
	 */
	public function getRelatedStores():ActiveQuery {
		return $this->hasMany(Stores::class, ['id' => 'store_id'])->via('relationCustomersToStores');
	}

	/**
	 * @param mixed $stores
	 */
	public function setRelatedStores($stores):void {
		RelationCustomersToStores::linkModels($this, $stores);
	}
}
```

```php
/**
 * @property int $id
 * @property string $name
 * @property RelationCustomersToStores $relationCustomersToStores Мы не будем использовать этот атрибут напрямую, но он понадобится нам для связи.
 * Если использовать viaTable, то можно обойтись и без этого атрибута.
 * @property Customers[] $relatedCustomers Все покупатели в этом магазине
 */
class Stores extends ActiveRecord {

	/**
	 * @inheritDoc
	 */
	public function rules() {
		return [
			/*Маркируем related-атрибуты safe-валидатором, чтобы при сохранении вызывался сеттер атрибута*/
			[['relatedCustomers'], 'safe']
		];
	}

	/**
	 * @return ActiveQuery
	 */
	public function getRelationCustomersToStores():ActiveQuery {
		return $this->hasMany(RelationCustomersToStores::class, ['store_id' => 'id']);
	}

	/**
	 * @return ActiveQuery
	 */
	public function getRelatedCustomers():ActiveQuery {
		return $this->hasMany(Customers::class, ['id' => 'customer_id'])->via('relationCustomersToStores');
	}

	/**
	 * @param mixed $customers
	 */
	public function setRelatedCustomers($customers):void {
		/*
		 * Поскольку направление связи у нас установлено от продавца к магазину, то третьим параметром
		 * указывается обратное направление. 
		 */
		RelationCustomersToStores::linkModels($this, $customers, true);
	}
}
```

Нужно обратить внимание на сеттеры ```setRelatedStores()``` и ```setRelatedCustomers()```. Вызов linkModels() указывает, какую связь надо установить. При этом:
- входящий параметр может быть любого удобоваримого типа. Атрибут может получить как экземпляр модели, так и её ключ (строкой или числом), напрямую, или в массиве. Это позволяет использовать в шаблонах код, вроде
```php
<?= $form->field($customerModel, 'relatedStores')->widget(Select2::class, [//<= при сохранении формы присвоение пойдёт в атрибут
	'data' => ArrayHelper::map(Stores::find()->all(), 'id', 'name'),
	'value' => ArrayHelper::getColumn($customerModel->relatedStores, 'id')
]) ?>
```
- ситуация со связыванием ещё не сохранённых моделей будет отработана корректно, связь установится только после сохранения.
- при редактировании связей сохраняться в промежуточной таблице будет только их изменение, т.е. лишней нагрузки на БД не создаётся.