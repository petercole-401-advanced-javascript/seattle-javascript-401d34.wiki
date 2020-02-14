[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 05 Linked Lists
([source 1](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/singly_linked_list.html))
([source 2.1](https://medium.com/basecs/whats-a-linked-list-anyway-part-1-d8b7e6508b9d))
([source 2.2](https://medium.com/basecs/whats-a-linked-list-anyway-part-2-131d96f71996))

## What it looks like
#### Set Up Classes
```javascript
class Node{ // set up your node creation
  constructor(value, next){
  this.value = value;
  this.next = next;
  }
}

class LinkedList{  // create list
  constructor(head){
  this.head = head;
  }
  append(node) {  // and add a node at the end
    let current = this.head;
    while (current.next !== null){
      current = current.next;
    }
    current.next = node;
  }
}
```
#### Fibonacci
```javascript
class LinkedList {
  constructor(head){
  this.head = head;
  }
  makeFibonacci(){
    let current = 0;
    let next = 1;
    let temp;
    while (true){
      temp = current;
      current = next;
      next += temp;
      this.append(new Node(next, null));
    }
  }
}
```
```javascript
class LinkedList{
  constructor(head){
  this.head = head;
  }
  append(node){
    let current = this.head;
    let prev = null;
    while (current.next !== null){
      prev = current;
      current = current.next;
    }
    this.append(new Node((current.value + prev.value), null);
    current.next = node;
  }
}
```
![link-list](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/images/LinkedList1.PNG "linked list visual")

- __Linked List__ is a sequence of nodes, in which each node references the next one
  - Use Case: Tail Recursion, Solving Fibonacci sequence
- __Singly__ is where each node has only one reference, `Singly` linked, and references the `Next` node
- __Doubly__ is where each node has two references, its a a `Doubly` linked list, pointing `Next` and `Previous`
- __Nodes__ are the individual items/links that live in a linked list, contains the data for each link
- __Next__ is a property called `Next` in each node, references the next node
- __Head__ is a reference type of type `Node` to the first node in a linked list
- __Current__ is a `Current` reference of type `Node` that is currently being looked at, traditionally used when traversing through a full linked list, and we typically reset the current to the head to guarantee we are starting from the beginning of the linked list

## Traversal

- Can't use `foreach` or `for` loops, need to use `while` loops and `Next` to appropriately extract data and check for `null`, which will throw `NullReferenceException` if found
- `Current` keeps us up to date on where we are in the list

## Creating

- `Add(new)`, `AddBefore(new, existing)` and `AddAfter(new, existing)`

## Reading

-  `Includes(value)` to check for null, `Print()` with `OUTPUT` (see [source 1](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/singly_linked_list.html))

## Illustration from [source 2.1](https://medium.com/basecs/whats-a-linked-list-anyway-part-1-d8b7e6508b9d)
![node-vis](https://miro.medium.com/max/3753/1*K0_eV07tJtKQSVGKfP18bw.jpeg "node-visual")

## Illustrations from [source 2.2](https://medium.com/basecs/whats-a-linked-list-anyway-part-2-131d96f71996)
![big-o](https://miro.medium.com/max/3331/1*FC0XX0-9Vx7yCS0dTS2Zrw.jpeg "big o visual")
![linked-list-insertions](https://miro.medium.com/max/3692/1*Jy5tjwrMdtpGl2ceq4f94A.jpeg "linked list insertions")
![arrays-linked-list](https://miro.medium.com/max/3692/1*cUehR5S18XSoVLaPNfNzlA.jpeg "arrays linked list")