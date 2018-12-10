 List<Integer> coolItemIds = new List<Integer>();

 for(Item item : getItems())

 {
	
    if(item.isCool())
		
    {
		
        int itemId = item.getId();
		
        coolItemIds.add(item);
		
    }
	
}






























