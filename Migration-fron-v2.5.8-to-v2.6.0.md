# Migration Guide

## MsgPerformActionByAdmin

## FROM: (v2.5.8)

```typescript
interface MsgPerformActionByAdmin {
  creator: string;
  nft_schema_code: string;
  tokenId: string;
  action: string;
  ref_id: string;
}
```

## TO: (v2.6.0)

```typescript
interface ActionParameter {
  name: string;
  value: string;
}

interface MsgPerformActionByAdmin {
  creator: string;
  nft_schema_code: string;
  tokenId: string;
  action: string;
  ref_id: string;
  parameters: ActionParameter[];
}
```

## How to migrate

## FROM: (v2.5.8)

```typescript
const msg = await rpcClient.msgPerformActionByAdmin({
  creator: address,
  nft_schema_code: "buakaw99",
  tokenId: "2",
  action: "use10percentdiscount",
  ref_id: "1",
});
```

## To: (v2.6.0) :

```typescript
const msg = await rpcClient.msgPerformActionByAdmin({
  creator: address,
  nft_schema_code: "buakaw99",
  tokenId: "2",
  action: "use10percentdiscount",
  ref_id: "1",
  parameters: [],
});
```

### in order to add new action to schema you have to add parameters to the action and set the value to empty array or you can set new parameters

file: new-action.json

## FROM: (v2.5.8)

```json
{
  "name": "new_action",
  "desc": "booooooost",
  "disable": false,
  "when": "meta.GetBoolean('checked_in') == true",
  "then": ["meta.SetNumber('points', meta.GetNumber('points') + 10000)"]
}
```

## To: (v2.6.0) :

```json
{
  "name": "new_action",
  "desc": "booooooost",
  "disable": false,
  "params": [],
  "when": "meta.GetBoolean('started') == true",
  "then": ["meta.SetNumber('points', meta.GetNumber('points') + 10000)"]
}
```

or

```json
{
  "name": "new_action",
  "desc": "booooooost",
  "disable": false,
  "params": [
    {
      "name": "param1",
      "desc": "Param1",
      "data_type": "number",
      "required": true,
      "default_value": "10"
    }
  ],
  "when": "meta.GetBoolean('started') == true",
  "then": [
    "meta.SetNumber('points', meta.GetNumber('points') - params['param1'].GetNumber())"
  ]
}
```

## New Features
- Build in function
    - meta.TransferNumber => transfer number from one key to another
    - meta.SetDisplayArribute => set display attribute (typo will fix in next version and set to 'SetDisplayAttribute'')
    - meta.GetBlockHeight => get current block height
    - meta.GetUTCBlockTimestamp => get current block timestamp
    - meta.GetBlockTimestampByZone => get current block timestamp by zone
    - meta.BlockTimeUTCBefore => check block time  and return true/false
    - meta.BlockTimeUTCAfter => check block time after and return true/false
    - meta.BlockTimeBeforeByZone => check block time before by zone and return true/false
    - meta.BlockTimeAfterByZone => check block time after by zone and return true/false 

For more information please check [here](https://sixnetwork.gitbook.io/nft-gen-2-tech-doc/vKXrggFftKDGPdc967vp/)