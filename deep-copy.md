```
// const arr = [1,2,3,4,5]

// let arr2 = [].concat(arr);
// arr2.push(6666);

// console.log(arr2);
// console.log(arr)

// const obj = {name:'saba', password:'123'};

// let obj1 = obj; // address in same memory
// let clon = Object.assign({}, obj);
// obj1.name = 'Samiiiiii';

// console.log(obj);
// console.log(obj1);
// console.log(clon);

const obj = {name:'saba', password:'123', add:{str:'dayal', pin:234}};

//let obj1 = Object.assign({},obj) //shalow copy;
//let obj1 = {...obj}
let obj1 = JSON.parse(JSON.stringify(obj)); // deep copy
obj1.name='Wasi';
obj1.add.pin=4321;

console.log(obj);
console.log(obj1);
```