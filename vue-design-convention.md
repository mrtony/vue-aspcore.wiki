vue design convention

* 使用`computed` over `watch`
* 若component需要fetch資料, 在life-cycle的`created`去處理.

* 使用v-if或v-show? (以performance為考量)
  - run-time中會較頻繁的變更: 使用`v-show`
  - 只在`mounted`時會依條件顯示內容: 使用`v-if`