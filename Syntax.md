
General
=======

In POCA is everything a expression, there are no statements. i.e. something like 

    var a = block { var b = 1; for(reg c = 0; c < 16; c++){ b += c + c}; b; };

and

    var a = if(b < 1){1}else if(b < 4){2}else{3};

are valid POCA source codes.

Definitions
===========

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
a = 3.14159;                    // a is then inside in the current environment hash table
var b = 0x10000;                // b is then inside in the current environment hash table
register c = 0b10101;           // c is then assigned to a VM-register 
reg d = 0b10101;                // reg is a syndrom for register
let e = 0o77777;                // let is also a syndrom for register
const f = "This is a constant";  

var (g, h) = (0, 1);
(g, h) = (h, g);

function bla(){
  return [1, 2, 3]:
}

let (x, y, z) = bla();


~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Arrays/Vectors
==============

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
let va = [1, 2, 3];              
let vb = [4, 5, 6];
let vc = (va ~ vb) ~ [7, 8, 9];  // ~ is the concatenation operator for arrays, strings, etc.
let vd = vc[0 .. 4];             // range slice copy   

va.push(21);
va.push(42);
va.push(1337);

for(let i = 0; i < va.size(); i++){
  puts(va[i]);
}

foreach(let arrayElement in vd){
  puts(arrayElement);
}
         
while(!va.empty()){
  va.pop();
}

function Bla(){
  return [1, 2, 3];
}

let (a, b, c) = Bla();

puts(a, " ", b, " ", c);

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Hashs/Protoyping
================

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

let aHash = {
              bla: "bla!", 
              bluh: "bluh?"
            };

foreach(let hashElement; aHash){
  puts(hashElement);
}

function oa(){
  return {};
}

var x = {a: 12, y:() => puts(@a)};
let y = {prototype: x, b: 34};
let z = {prototype: y, c: 56};
const p = {b: 42, "c": 41}; 

puts(x.a);
puts(y.a);
puts(z.a);
puts();

y.a=13;

puts(x.a);
puts(y.a);
puts(z.a);
puts();

z.a=14;

puts(x.a);
puts(y.a);
puts(z.a);
puts();

x.y();
y.y();
z.y();

readLine();

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Functions/Lambdas
=================

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
function Test1(a, b){
  return (a + b) * 2;
} 

function Test2(reg a, reg b){
  return (a + b) * 2;
} 

function Test3(let a, let b){
  return (a + b) * 2;
} 

fastfunction Test4(reg a, reg b){
  return (a + b) * 2;
} 

fastfunction Test5(reg a, reg b){
  return (a + b) * 2;
} 

let u(x=(4)) -> x * x;

puts(u());

y(x) -> x * x;

puts(y(4));

let z=(x)=>x + x;

puts(z(4));

let w=function(x)(x * x) - x;

puts(w(4));

let a = function(x){
 return (x * x) - x;
}

puts(a(4));

let function b(x){
  return (x * x) - x;
}

puts(b(4));

f(x) -> x + 3;
function g(m, x) m(x) * m(x);
puts(g(f, 7));

function searchPrimes(reg from, reg to){
  let (dummy, primes, n, i, j, isPrime) = (0, 0, 0, 0, 0, 0);
  from = +from;
  to = +to;
  for(n = from; n<= to; ++n){
    i = ((n % 2) == 0) ? 2 : 3;
    j = n ** 0.5;
    isPrime = 1;
    while(i <= j){
      if((n % i) == 0){
        isPrime = 0;
        break;
      }
      i += 2;
    }
    primes += isPrime;
  }
  return primes;
}

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Threads
=======

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
var terminated = 0;

function thread1function(){
  while(!terminated){
    puts("Thread 1");
  }
}

var thread1 = new Thread(thread1function);

var thread2 = new Thread(function(){
  while(!terminated){
    puts("Thread 2");
  }
});

thread1.start();
readLine();

thread2.start();
readLine();

terminated = 1;

thread1.wait();
thread2.wait();
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Coroutines
==========

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

function testcoroutinefunction(i){
  while(1){                             
    Coroutine.yield(i += Coroutine.get());
  }
}

var testcoroutine = new Coroutine(testcoroutinefunction, 1000);
print("Go!\r\n");
print(testcoroutine.resume(100), "\r\n");
print(testcoroutine.resume(10), "\r\n");
print(testcoroutine.resume(1)," \r\n");
readLine();
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Classes
=======

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

var a = 12, b = 4;

class Test extends BaseClass {

  var a = 0;

  constructor(reg v){
    this.a = v + 1;
  }

  function init(reg v){
    this.a = v + 1;
  }

  function b(){
     puts(this.a);
  } 

}

class TestB extends Test {

  var x = 0;

  constructor(reg v){
    super(v * 2);
    this.x = v + 1;
  }

  function b(){
     super();    // calls previous Test.B
     super.b();  // also calls previous Test.B
     super.c();  // also previous Test.c
     this.a--;
     super.b();  // also calls previous Test.B     
     puts(this.x);
  } 

}

function Test.c(){
  puts(if(this.a == 247) "yeah" else "ups");
}

function Test::d(){
  puts((this.a == 247) ? "allright" : "fail!");
}

Test.e = function(){
  puts((this.a == 247) ? ":-)" : ":-(");
}

let bla = new Test(246);

puts(bla.a, " ", a, " ", b);

bla.b();
bla.c();
bla.d();
bla.e();

puts();

puts("Keys of object bla instance of class ",bla.className,":\n", block{
  let s = ""; 
  forkey(key;bla){
    s ~= key ~ " of type " ~ typeof(bla[key]) ~ "\n";
  }
  s
});

let blup = new TestB(123);

puts(blup.a , " ", blup.x, " " , (blup instanceof Test) ? "true" : "false");
blup.b();

puts(Test.className);
puts(bla.className);
puts(TestB.className);
puts(blup.className);

var piep = new blup.classType(42);

puts(piep.a);
 
readLine();
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Modules
=======

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
module TestModule {

  class TestClass {

    var a = 0;
     
    constructor(reg v){
      this.a = v;  
    }     
    
    function b(){
      puts(this.a);
    }
     
  }
  
  function TestClass::c(){
    puts(this.a * 2);
  }

}

module OtherTestModule {

  class TestClass {

    class TestClassInsideTestClass {
      
      module TestModuleInsideTestClassInsideTestClass {
      }
      
    }
    
    var a = 0;
     
    constructor(var v){
      this.a = v + v;  
    }
    
    function b(){ 
      puts(this.a);
    }
     
  }
  
  function TestClass.c(){
    puts(this.a * 2);
  }

}

var TestClassInstanceFromTestModule = new TestModule.TestClass(2);
TestClassInstanceFromTestModule.b();
TestClassInstanceFromTestModule.c();

puts();

var TestClassInstanceFromOtherTestModule = new OtherTestModule.TestClass(2);
TestClassInstanceFromOtherTestModule.b();
TestClassInstanceFromOtherTestModule.c();
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Hash events/Operator overloading
================================

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


var Vector = {
  create: function(reg vx=0, reg vy=0, reg vz=0){
    return setHashEvents({
                           prototype: this, 
                           x: vx,
                           y: vy,
                           z: vz
                         }, this);
  },
  __add: fastfunction(reg a, reg b){
    // Important hint: "this" can be null here (even in non-fastfunction functions), so doesn't use it here! :-)
    if((a instanceof Vector) && (b instanceof Vector)){
      return new Vector(a.x + b.x, a.y + b.y, a.z + b.z);
    }else{
      throw "No vector?";
    }
  },
  __sub: fastfunction(reg a, reg b){
    // Important hint: "this" can be null here (even in non-fastfunction functions), so doesn't use it here! :-)
    if((a instanceof Vector) && (b instanceof Vector)){
      return new Vector(a.x - b.x, a.y - b.y, a.z - b.z);
    }else{
      throw "No vector?";
    }
  },
  __mul:fastfunction(reg a, reg b){
    // Important hint: "this" can be null here (even in non-fastfunction functions), so doesn't use it here! :-)
    if((a instanceof Vector) && (b instanceof Vector)){
      return new Vector(a.x * b.x, a.y * b.y, a.z * b.z);
    }else{
      throw "No vector?";
    }
  },
  __div: fastfunction(reg a, reg b){
    // Important hint: "this" can be null here (even in non-fastfunction functions), so doesn't use it here! :-)
    if((a instanceof Vector) && (b instanceof Vector)){
      return new Vector(a.x / b.x, a.y / b.y, a.z / b.z);
    }else{
      throw "No vector?";
    }
  }
};

var va = new Vector(1, 2, 3);
var vb = new Vector(10, 20, 30);

var vc = va + vb;
puts(vc.x, " ", vc.y, " ", vc.z);

vc -= vb;
puts(vc.x, " ", vc.y, " ", vc.z);

vc *= vb;
puts(vc.x, " ", vc.y, " ", vc.z);

vc /= (va*vb);
puts(vc.x, " ", vc.y, " ", vc.z);

readLine();

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Preprocessor
============

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
#define STRINGIFY(x) #x
#define CONCAT(x,y) x##y

#ifdef __POCA__
  #define void function
  #define num let
#else
  #define num double
#endif

void main(){
  num a=CONCAT(1.0,5);
#ifdef __POCA__
  puts(a);
#else
  printf("%d\n",a);
#endif
}

#ifdef __POCA__
main();
readLine();
#endif
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Regular expressions
===================

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
var expr = "", lineRegExp = /^(.*)\\s*$/, match = [], i = 0, scope = {};
while(1){
  print((expr == "") ? "> " : "\\ ");
  if(match = lineRegExp.match(line = readLine()))  {  
    expr ~= match[0][1] ~ "\n";
    continue;
  }
  if((expr ~= line) == ""){
    break;
  } 
  try{
    print("< " ~ String.dump(eval(expr, "<eval>", [], null, scope)) ~ "\n");  
  }catch(err){
    for(i = err.size() - 1; i >= 0; i--){
      print(err[i] ~ " ");
    } 
    print("\n");  
  }
  expr = "";
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Exception handling
==================

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
try{
  print("Hallo ");
}catch(c){
  print("boese ");
}finally{
  print("Welt\r\n");
}

try{
  print("Hallo ");
  throw 123;
}catch(c){
  print("boese ");
}finally{
  print("Welt\r\n");
}

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

When
======


~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
let aValue = 5;
when(aValue){
  case(5 .. 10, 15 .. 17){
    puts("Hey! ", aValue);
    aValue++;
    retry;
  }
  case(18){
    puts("Hi! ", aValue);
    fallthrough;
  }
  case(19){
    puts("Hallo!");
  }
  else{
    puts("Ups!");
  }
}  
  
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Switch
======


~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
let aValue = 5;
switch(aValue){
  case 1:
  case 5:
  case 7:
  case 10:
    puts("Hey! ", aValue);
    break;
  case 18:
    puts("Hi! ", aValue);
  case 19:
    puts("Hallo!");
    break;
  default:
    puts("Ups!");
    break;
}  
  
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Class operator overloading
==========================

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

module ExtendedMath {

  class Vector {
    
    var x, y, z;
    
    constructor(arguments...){
      switch(arguments.size()){
        case 1:
          if(arguments[0] instanceof Vector){          
            (this.x, this.y, this.z) = (arguments[0].x, arguments[0].y, arguments[0].z);
          }else{
            (this.x, this.y, this.z) = (0, 0, 0);          
          }
          break;       
        case 3:
          (this.x, this.y, this.z) = arguments;
          break;
        default: 
          (this.x, this.y, this.z) = (0, 0, 0);          
          break;
      }
    }

    function __add(reg a, reg b){
      if((a instanceof Vector) && (b instanceof Vector)){
        return new Vector(a.x + b.x, a.y + b.y, a.z + b.z);
      }else{
        throw "No vector?";
      }
    }
    
    function __sub(reg a, reg b){
      if((a instanceof Vector) && (b instanceof Vector)){
        return new Vector(a.x - b.x, a.y - b.y, a.z - b.z);
      }else{
        throw "No vector?";
      }
    }
    
    function __mul(reg a, reg b){
      if((a instanceof Vector) && (b instanceof Vector)){
        return new Vector(a.x * b.x, a.y * b.y, a.z * b.z);
      }else{
        throw "No vector?";
      }
    }
    
    function __div(reg a, reg b){
      if((a instanceof Vector) && (b instanceof Vector)){
        return new Vector(a.x / b.x, a.y / b.y, a.z / b.z);
      }else{
        throw "No vector?";
      }
    }
    
    function dump(){
      puts(this.x, " ", this.y, " ", this.z);
    }    
    
  }

  function Vector::clone(){
    return new Vector(this.x, this.y, this.z); 
  }

  function Vector.clear(){
    (this.x, this.y, this.z) = (0, 0, 0); 
  }
  
  module OtherMath {
     
    class Matrix {
      var _00, _01, _02, _03;
      var _10, _11, _12, _13;
      var _20, _21, _22, _23;
      var _30, _31, _32, _33;
    }
    
    export Matrix;
    
  } 
  
  export Vector;
  
}

import Vector from ExtendedMath;
import Matrix from ExtendedMath.OtherMath;

var va = new Vector(1, 2, 3);
var vb = new Vector(10, 20, 30);

var vc = va + vb;
vc.dump();

vc -= vb;
vc.dump();

vc *= vb;
vc.dump();

vc /= (va * vb);
vc.dump();

var vd = vb.clone();
vd.dump();

vd.clear();
vd.dump();

readLine();

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

String interpolation
====================

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

var a = 123;
var b = 42;
var c = "bla \{a + b} blup"; // the more preferable POCA-style way
var d = `bla ${a + b} blup`; // and as in ECMAScript 2015

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

