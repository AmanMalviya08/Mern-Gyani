# 7. Explain Prototypal Inheritance

## Overview

JavaScript uses **prototypal inheritance** (rather than classical class-based inheritance). Every object in JavaScript has an internal link (`[[Prototype]]`, accessible via `Object.getPrototypeOf(obj)` or `__proto__`) pointing to another object called its **prototype**.

When you access a property or method on an object:
1. JS checks if the property exists directly on the object (**own property**).
2. If not found, JS follows the `[[Prototype]]` link up the **prototype chain**.
3. This continues until the property is found or `Object.prototype` (whose prototype is `null`) is reached, returning `undefined`.

---

## `prototype` vs. `[[Prototype]]` (`__proto__`)
- **`Function.prototype`**: An object property on constructor functions (`Person.prototype`) that becomes the `[[Prototype]]` of instances created with `new Person()`.
- **`obj.[[Prototype]]` (`Object.getPrototypeOf(obj)`)**: The actual prototype link on an instance pointing to its parent prototype object.

---

## ES6 `class` Syntax
ES6 `class` and `extends` are **syntactic sugar** over prototypal inheritance—under the hood, they still wire up `prototype` chains and `[[Prototype]]` links.

---

## Code Examples

```javascript
// 1. Constructor Function + Prototype (Pre-ES6)
function Animal(name) {
  this.name = name;
}

Animal.prototype.speak = function () {
  return `${this.name} makes a sound.`;
};

function Dog(name, breed) {
  Animal.call(this, name); // Inherit own properties
  this.breed = breed;
}

// Link Dog.prototype -> Animal.prototype
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;

Dog.prototype.bark = function () {
  return `${this.name} (${this.breed}) barks!`;
};

const rex = new Dog("Rex", "German Shepherd");
console.log(rex.bark());  // "Rex (German Shepherd) barks!" (from Dog.prototype)
console.log(rex.speak()); // "Rex makes a sound." (from Animal.prototype)
console.log(rex.hasOwnProperty("name"));  // true
console.log(rex.hasOwnProperty("speak")); // false

// 2. Modern ES6 Class Equivalent
class Vehicle {
  constructor(brand) {
    this.brand = brand;
  }
  start() {
    return `${this.brand} started.`;
  }
}

class Car extends Vehicle {
  constructor(brand, model) {
    super(brand);
    this.model = model;
  }
  drive() {
    return `${this.brand} ${this.model} is driving.`;
  }
}

const myCar = new Car("Toyota", "Corolla");
console.log(myCar.start()); // "Toyota started."
console.log(Object.getPrototypeOf(myCar) === Car.prototype); // true
console.log(Object.getPrototypeOf(Car.prototype) === Vehicle.prototype); // true

// 3. Object.create() directly
const baseConfig = {
  env: "production",
  getInfo() {
    return `Env: ${this.env}`;
  },
};

const localConfig = Object.create(baseConfig);
localConfig.env = "development";
console.log(localConfig.getInfo()); // "Env: development"
```
