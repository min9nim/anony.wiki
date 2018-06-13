몽고디비에서 가져온 다큐먼트 내용 중 일부를 지우고 클라이언트로 내려주고자 할 경우, 아래와 같이 다큐먼트의 복사본을 만들어서 처리하려고 하면 난리남
```javascript
function maskPost(post){
    return Object.assign({}, post, {
        uuid: undefined,
        _id: undefined,
        __v: undefined,
        private: undefined
    });
}
```

post 객체는 내부에 엄청나게 많은 이상한? 필드 정보를 가지고 있기 때문에 정상적으로 clone이 되지 않는다(아마도 getter, setter 때문인 듯. 그래서 이전에 delete 를 이용한 속성 삭제도 잘 안되었던 것 같음)

따라서 반드시 아래와 같이 처리해야 한다.
```javascript
function maskPost(post){
    post.uuid = undefined;
    post._id = undefined;
    post.__v = undefined;
    post.private = undefined;
    return post;
}
```

<br>

실제 내부 속성을 아래와 같이 확인해 보았음,
```javascript
function maskPost(post){
    post.uuid = undefined;
    post._id = undefined;
    post.__v = undefined;
    post.private = undefined;
    for(var i in post){
        console.log(i + ", ");
    }
    return post;
}
```
출력 결과,
```
$__,
isNew,
errors,
_doc,
$init,
private,
db,
discriminators,
key,
title,
writer,
content,
date,
uuid,
_id,
__v,
id,
schema,
collection,
$__save,
$__validate,
$__remove,
$__init,
$isMongooseModelPrototype,
$__handleSave,
save,
$__delta,
$__version,
increment,
$__where,
remove,
model,
on,
once,
emit,
listeners,
removeListener,
setMaxListeners,
removeAllListeners,
addListener,
$__buildDoc,
toBSON,
init,
update,
$session,
$set,
set,
$__shouldModify,
$__set,
getValue,
setValue,
get,
$__path,
markModified,
unmarkModified,
$ignore,
modifiedPaths,
isModified,
$isDefault,
$isDeleted,
isDirectModified,
isInit,
isSelected,
isDirectSelected,
validate,
validateSync,
invalidate,
$markValid,
$isValid,
$__reset,
$__dirty,
$__setSchema,
$__getArrayPathsToValidate,
$__getAllSubdocs,
$__handleReject,
$toObject,
toObject,
toJSON,
inspect,
toString,
equals,
populate,
execPopulate,
populated,
depopulate,
$__fullPath,
```