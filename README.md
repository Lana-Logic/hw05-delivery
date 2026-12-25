```
# hw05-delivery 
## case when order amount is small and big distance and does not qualify for free delivery

// delivery.js
// This program calculates delivery fees.
// Rules: Free delivery for members or orders of $50 or more.
// Otherwise, delivery costs $3 + $0.50 per kilometer.
// data
const orderTotal = 20;
const distanceKm = 10;
const isMember = false;
// calculation
let deliveryFee= 3+(0.5*distanceKm);
// decision
let freeDelivery= false;
if (orderTotal >= 50 || isMember) {
  freeDelivery= true;
}
else {
    freeDelivery= false;
}
// result
if (freeDelivery) {
    console.log (`Delivery fee is $0`);
}
else {
console.log (`Delivery fee is $${deliveryFee}`);
}
Delivery fee is $8


### case when customer is a member

// delivery.js
// This program calculates delivery fees.
// Rules: Free delivery for members or orders of $50 or more.
// Otherwise, delivery costs $3 + $0.50 per kilometer.
// data
const orderTotal = 42;
const distanceKm = 6;
const isMember = true;
// calculation
let deliveryFee= 3+(0.5*distanceKm);
// decision
let freeDelivery= false;
if (orderTotal >= 50 || isMember) {
  freeDelivery= true;
}
else {
    freeDelivery= false;
}
// result
if (freeDelivery) {
    console.log (`Delivery fee is $0`);
}
else {
console.log (`Delivery fee is $${deliveryFee}`);
}

Delivery fee is $0


#### Case when order amount is high and qualifies for free delivery
// delivery.js
// This program calculates delivery fees.
// Rules: Free delivery for members or orders of $50 or more.
// Otherwise, delivery costs $3 + $0.50 per kilometer.
// data
const orderTotal = 53;
const distanceKm = 6;
const isMember = false;
// calculation
let deliveryFee= 3+(0.5*distanceKm);
// decision
let freeDelivery= false;
if (orderTotal >= 50 || isMember) {
  freeDelivery= true;
}
else {
    freeDelivery= false;
}
// result
if (freeDelivery) {
    console.log (`Delivery fee is $0`);
}
else {
console.log (`Delivery fee is $${deliveryFee}`);
}

Delivery fee is $0

#####Error explanation
/*Logic Error.Initially, I used the `>` operator instead of `>=` 
when checking whether an order qualified for free delivery. 
This meant that an order of exactly $50 would not receive free delivery.I replaced `>` with `>=` so that orders of $50 
or more qualify for free delivery.
*/
```

``````
