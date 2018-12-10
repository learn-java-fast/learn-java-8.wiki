`List<Integer> coolItemIds = new List<Integer>();`

`for(Item item : getItems())`

`{`

    `if(item.isCool())`

    `{`

        `int itemId = item.getId();`

        `coolItemIds.add(item`);`

    `}`

`}`




























Iterable<Item> items = getItems();

Iterable<Item> coolItems = items.filter(item -> item.isCool());

Iterable<Integer> coolItemIds = coolItems.map(item -> item.getId());