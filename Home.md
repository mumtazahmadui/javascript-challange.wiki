```
// function pal (word) {
//   let len = word.length;
//   let half = Math.floor(len/2);

//   for(let i=0; i<half; i++){
//     if(word[i] !== word[len - i - 1]) {
//       return false
//     }
//     console.log([i])
//   }
//   return true
// }


// console.log(pal('madam'));

var stocks = [
  { symbols: "XFX", price: 240.22, volume: 23234},
  { symbols: "XYZ", price: 800, volume: 0987},
  { symbols: "MFA", price: 333.12, volume: 54333},
  { symbols: "FIR", price: 140.22, volume: 34565},
  { symbols: "SAM", price: 540.22, volume: 13234}
];

var filteredStockSymb = stocks.filter(function(s){
  //console.log(s);
  return s.price >= 250;
}).map(function (y){
  //console.log('inner', y)
  return y.price;
}).sort((b,a)=>a-b);

filteredStockSymb.forEach(function(ss){
  console.log(ss);
})




```