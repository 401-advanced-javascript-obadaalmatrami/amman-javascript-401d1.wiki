Read #10 stacks & Queues :

Data-structures-and-algorithms 
Stacks and Queues

Stack

LIFO

We can implement a stack with a dynamic array, appending or popping a stack / queue would take O(1) space-time since we can append and pop at the end of the array.

For example

// [1,2,3,_,...]

push(4)

// [1,2,3,4,_,...]

pop()

// [1,2,3,_,...]

Operation

details

initialise

O(n) space-time

copy

O(n) space-time

push (insert)

O(1) space-time

pop (remove)

O(1) space-time

peak

look at the top of the stack, O(1) space-time


Queues :

FIFO

Using a dynamic array would not work to achieve O(1) time removal of an element, since appending normally O(1) and popping from the beginning of the array would be O(n) time.

One approach to get O(1) time removal is to use a Linkedlist.

Where you would use either the head or tail to enqueue and dequeue.

For example, using the head to push and tail to pop.

//3->4->5->6

head = 3

tail = 6

dequeue()

//3->4->5

head = 3

tail = 5

enqueue(5)

//5->3->4->5

head = 5

tail = 5

Operation

details

initialise

O(n) space-time

copy

O(n) space-time

enqueue (insert)

O(1) Space-time

dequeue (remove)

O(1) space-time

peak

look at the next element to be removed O(1) space-time

