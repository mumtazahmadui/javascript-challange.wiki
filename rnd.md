```

//swaping iteration:

const arr = [5,4,6,1,16,3,-4,-2]

  for(let i=0; i<arr.length; i++){
    for(let j=i; j<arr.length-1; j++) {
     // console.log(arr[j+1]);
      if(arr[i] > arr[j+1]) {
        let temp = arr[i];
        arr[i] = arr[j+1];
        arr[j+1] = temp;
      }
    }
  }
  arr;
  

const arr = "Hemmmmo";

let b = arr.split('').reduce((x,y)=> {
  if(!x[y]){
    x[y]=0;
  }
  x[y]++;
  return x;
},{});


let x='';
let max=0;
let fin = [];
for(let i in b) {
  //console.log(b[i])

  if(b[i]>max){
    max=b[i];
    x=i;
  }
}

fin[x]=max;

console.log(fin)
console.log('key',x,'value',b[x]);

```