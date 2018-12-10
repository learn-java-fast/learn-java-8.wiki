	Iterable<Item> items = getItems();
	Iterable<Item> coolItems = items.filter(item -> item.isCool());
	Iterable<Integer> coolItemIds = coolItems.map(item -> item.getId());


