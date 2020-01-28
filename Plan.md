Using [Server-Sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events) so that the hardware library page receives updates in real-time.

## Structure of a `HardwareItem`

```js
{
  itemID, // number (1, 2, 3,...)
  itemName, // string
  itemURL, // string
  itemStock, // number: the total number of this item at the hackathon
  itemsLeft, // number: the number of this item still available to loan
  itemHasStock, // boolean: itemsLeft > 0

  // user-specific properties:
  reserved, // boolean: whether the user viewing the page has reserved this item
  taken, // boolean: whether the user has taken this item after reserving it
  reservationQuantity, // number: the number of this item reserved/loaned
  reservationToken, // string: the reservation code
  expiresIn, // number: time in minutes until reservation invalid
}
```


## Payloads
```js
{
  op, // number, the opcode (see below)
  d, // d, the data of the payload
}
```

### `ITEM_ADD`
When an item is added to the hardware library. Omitted properties can be inferred from the fact the item has just been added.

```
{
  op: 0,
  d: {
    itemID, itemName, itemURL, itemStock
  }
}
```

### `ITEM_DELETE`
When an item is deleted from the hardware library.

```
{
  op: 1,
  d: {
    itemID
  }
}
```

### `ITEM_UPDATE`
When an item in the hardware library is updated.

```
{
  op: 2,
  d: {
    itemID, itemName, itemURL, itemStock, itemsLeft, itemHasStock
  }
}
```