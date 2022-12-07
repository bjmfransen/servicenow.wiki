## Show selected

In a list view, check the box for the records you want to see. 'Show select' will show them in a list view.
The global ui action contains the following code:

```javascript
function showSelected(){
	var selectedIds = g_list.getChecked();
	var query = g_list.getQuery(true, true, true);

	g_list.setFilterAndRefresh(query+'^sys_idIN'+selectedIds);
}
```

