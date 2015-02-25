# Gears-GC-Games wiki Draft

Friendly Link:
[Gears-GC-Android Wiki](https://github.com/bottlezz/Gears-GC-Android/wiki)

## JavaScript Api
I think the design should be like pthread. Since the devs are using the platform but can't access or modify the server code, so the server is more like the OS, while the client app is more like a process.
Hence, to simulate pthread, which means doing [IPC](http://en.wikipedia.org/wiki/Inter-process_communication) , hence we need broadcasting and maybe peer to peer communication, and also shared memory.

### Shared memory
我认为我们的shared memory 和 pthread 不同之处在于base system 以及 use case， 首先是base system，我们的share memory在web server上，并且是用variable来存储的。而 pthread 的system 是 OS，是一个memory block，并非变量，developer 则需要声明memory的长度。从usage 来讲，我并不认为pthread 很好读懂，是需要learn的。what dev really need， 只是一个共享的变量，而我们需要design的就是 w/r operation。 而javascript 给了我们很好的example，object 和 array 两个type就可以很好的 handle 所有变量所需要的数据结构。
#### Object



object的读写很简单，write的时候是overwrite，read则是read。in terms of api 简单的usage可以是：

`server.setObject(objectName:str,objectVlaue:object);`
  
或者是

`server.getObject(objectName:str);`


#### Array 

Need Luna's advice here。java用什么来写array或者vector

Api 应该是：

`server.createList(listName:str);`

`server.getList(listName:str);`

`server.addToList(listName:str, value:object)`

***

新的想法 要不要叫GCObject，然后作为一个class

`var sharedObject= new GCObject()'

然后sharedObject可以作为全局变量，并且是singleton. 问题是，想不到怎么做unique indexing。当然GCObject('key')可以解决问题，但是这样就不像通常的class用法了。

有个方法用来拿到自己报的变量名字，用变量名字，作为全局变量在server的key就好了。此方法比较hack，不知道会不会fail。
```javascript
function getVarName(v) {
    for (var key in window) {
        if (window[key] === v)
            return key;
    }
  }
```

想了一下，这样可能不太好写api，下面我再分析and写新的api。
***
### GearsGC
首先要连接到web socket server，需要一个GearsGC Object，就是以前的 gamecenter，姑且命名为Gearsgc。
此处将参考socketio来修改订正。
```javascript
server = new Gearsgc();
server.connect();
```

Gearsgc 是个class，其method api 分为两个部分，一部分是控制shared memory的，一部分是webserver keep trace connection的。因为GearsGC兼具了webserver和 game server 两部分，所以可以相对分开来structure api。

## Global Variable (Pthread，IPC 向的api）
### Object
Object Type 是GearsgcObj。因为需要server crate一块memory，所以需要通过Gearsgc来create这样的object。
```javascript
GearsgcObj{
  value;
  lastUpdateBy;
  lastUpdateTime;
  save();
  setValue(value:obj){
    value=value;
    this.save();
  }
  getValue();
}
```
set:

```javascript
//carete object
var globalvar= server.registerObject(key:str,autoSync:bool(default true));
//set
globalvar.setVlaue(value:obj);
//or
globalvar.value=someObject;
globalvar.save();

```

get:
```javascript
//if autoSync == true
myvalue = globalvar.value;
//else if autoSync == fale;
myvalue = globalvar.getValue();
```

### List


```jvascript
Gearsgclist{
  add(item:Obj)//push back
  indexOf(item:Obj);
  get(index:int);
  removeByIndex(index:int);
  removeByValue(value:Obj);
  update(index:int,value:obj);
  clear();
  top();
  size();
  //potential
  removeRange(start:int,end:int);
}

```
create:
```javascript
var globalList= server.registerList(key:str,autoSync:bool(default true));//return gearsgcList
```

add:
```javascript
globalList.add(item:Obj);
```
find:
```javascript

```

Redefine GcObject:
```javascript
GcObject(Key){
  val(item:obj); //getter and setter, leave item null will be getter;
  checkIn(); //submit data to server;
  checkOut(func: CallBack); // fetch data and update local, could assign a call back function
  this.key=key;
  this.value=null;
  this.autoSync=0; // when false , have to do checkOut manually.
  return this;
}
```


## Web Server （web server, http session 向的api）
