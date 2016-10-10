multiselect 사용시 체크 되어 있는 index 가져오기

```
var indexs = $(id).jqGrid('getGridParam', 'selarrrow');
$.each(indexs,function(){
 var rowData =  $(this).jqGrid('getRowData', rowid);
});

```