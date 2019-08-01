IndexDB 是一个运行在浏览器上的非关系型数据库.

理论上来说，IndexDB 是没有存储上限的（一般来说不会小于 250M）。它不仅可以存储字符串，还可以存储二进制数据.

1.打开/创建一个 IndexDB 数据库（当该数据库不存在时，open 方法会直接创建一个名为 xiaoceDB 新数据库）。

  // 后面的回调中，我们可以通过event.target.result拿到数据库实例

  let db

  // 参数1位数据库名，参数2为版本号

  const request = window.indexedDB.open("xiaoceDB", 1)

  // 使用IndexDB失败时的监听函数

  request.onerror = function(event) {
     console.log('无法使用IndexDB')
   }

  // 成功

  request.onsuccess  = function(event){
    // 此处就可以获取到db实例
    db = event.target.result
    console.log("你打开了IndexDB")
  }

创建一个 object store（object store 对标到数据库中的“表”单位）。

// onupgradeneeded事件会在初始化数据库/版本发生更新时被调用，我们在它的监听函数中创建object store

request.onupgradeneeded = function(event){

  let objectStore

  // 如果同名表未被创建过，则新建test表

  if (!db.objectStoreNames.contains('test')) {

    objectStore = db.createObjectStore('test', { keyPath: 'id' })

  }

}  


构建一个事务来执行一些数据库操作，像增加或提取数据等。

  // 创建事务，指定表格名称和读写权限

  const transaction = db.transaction(["test"],"readwrite")

  // 拿到Object Store对象

  const objectStore = transaction.objectStore("test")

  // 向表格写入数据

  objectStore.add({id: 1, name: 'xiuyan'})

通过监听正确类型的事件以等待操作完成。

  // 操作成功时的监听函数

  transaction.oncomplete = function(event) {

    console.log("操作成功")

  }

  // 操作失败时的监听函数

  transaction.onerror = function(event) {

    console.log("这里有一个Error")

  }

  
IndexDB 的应用场景

在 IndexDB 中，我们可以创建多个数据库，一个数据库中创建多张表，一张表中存储多条数据——这足以 hold 住复杂的结构性数据。IndexDB 可以看做是 LocalStorage 的一个升级，当数据的复杂度和规模上升到了 LocalStorage 无法解决的程度，可以请出 IndexDB 来帮忙。

Demo 地址

https://github.com/qingqinggit/web-store

