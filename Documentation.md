# dsc.db
<div style="display: inline-block"><br>
<img alt="npm" src="https://img.shields.io/npm/v/dsc.db?style=flat-square">
<img alt="npm" src="https://img.shields.io/npm/dt/dsc.db?style=flat-square">
<img alt="Discord" src="https://img.shields.io/discord/782722663549763585?style=flat-square">
</div>
<br>

```
npm i dsc.db
```

> *Recomended Node.js 16.6.0*

dsc.db / Database



## Class: Database

### Constructors

- [constructor](#constructor)

### Properties

- [connection](#connection)
- [options](#options)
- [schema](#schema)

### Accessors

- [state](#state)

### Methods

- [add](#add)
- [all](#all)
- [delete](#delete)
- [deleteAll](#deleteall)
- [div](#div)
- [ensure](#ensure)
- [exists](#exists)
- [fetch](#fetch)
- [fetchAll](#fetchall)
- [get](#get)
- [has](#has)
- [pull](#pull)
- [push](#push)
- [raw](#raw)
- [set](#set)
- [subtract](#subtract)

## Constructors

### constructor

• **new Database**(`options`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`Options`](#Options) |


## Properties

### connection

• **connection**: `Connection`

#### Inherited from

[Base](Base.Base-1.md).[connection](Base.Base-1.md#connection)

___

### options

• **options**: [`Options`](../interfaces/Database.Options.md)

#### Inherited from

[Base](Base.Base-1.md).[options](Base.Base-1.md#options)


___

## Accessors

### state

• `get` **state**(): [`ReadyState`](../modules/Base.md#readystate)

#### Returns

[`ReadyState`](../modules/Base.md#readystate)

## Methods

### add

▸ **add**(`key`, `value`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `string` |
| `value` | `number` |

#### Returns

`Promise`<`any`\>

___

### all

▸ **all**(`limit?`): `Promise`<[`Data`](../interfaces/Database.Data.md)[]\>

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `limit` | `number` | `0` |

#### Returns

`Promise`<[`Data`](../interfaces/Database.Data.md)[]\>

___

### delete

▸ **delete**(`key`): `Promise`<`boolean`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `string` |

#### Returns

`Promise`<`boolean`\>

___

### deleteAll

▸ **deleteAll**(): `Promise`<`boolean`\>

#### Returns

`Promise`<`boolean`\>

___

### div

▸ **div**(`key`, `value`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `string` |
| `value` | `number` |

#### Returns

`Promise`<`any`\>

___

### ensure

▸ **ensure**(`key`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `string` |

#### Returns

`Promise`<`any`\>

___

### exists

▸ **exists**(`key`): `Promise`<`boolean`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `string` |

#### Returns

`Promise`<`boolean`\>

___

### fetch

▸ **fetch**(`key`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `string` |

#### Returns

`Promise`<`any`\>

___

### fetchAll

▸ **fetchAll**(`limit?`): `Promise`<`Map`<`string`, `any`\>\>

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `limit` | `number` | `0` |

#### Returns

`Promise`<`Map`<`string`, `any`\>\>

___

### get

▸ **get**(`key`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `string` |

#### Returns

`Promise`<`any`\>

___

### has

▸ **has**(`key`): `Promise`<`boolean`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `string` |

#### Returns

`Promise`<`boolean`\>

___

### pull

▸ **pull**(`key`, `value`, `multiple?`): `Promise`<`any`\>

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `key` | `string` | `undefined` |
| `value` | `any` | `undefined` |
| `multiple` | `boolean` | `true` |

#### Returns

`Promise`<`any`\>

___

### push

▸ **push**(`key`, `value`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `string` |
| `value` | `any` |

#### Returns

`Promise`<`any`\>

___

### raw

▸ **raw**(`params`): `Promise`<[`Data`](../interfaces/Database.Data.md)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | `any` |

#### Returns

`Promise`<[`Data`](../interfaces/Database.Data.md)[]\>

___

### set

▸ **set**(`key`, `value`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `string` |
| `value` | `any` |

#### Returns

`Promise`<`any`\>

___

### subtract

▸ **subtract**(`key`, `value`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `string` |
| `value` | `number` |

#### Returns

`Promise`<`any`\>

___

# Interfaces

### Options

#### collection

• **collection**: `string`

#### mongoPass

• **mongoPass**: `string`


#### mongoURL

• **mongoURL**: `string`


#### mongoUser

• **mongoUser**: `string`

#### connectionOptions

• `Optional` **connectionOptions**: `ConnectOptions`


#### defaultData
Will be used on *Database.ensure* method

• `Optional` **defaultData**: `any`
