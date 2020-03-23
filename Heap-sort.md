Heap Sort
======
# Graph
    A data structure represented to (V, E). 
    V == non zero set, E == a relation of V to V
* ## Undirected graph
    In the ```graph (V, E)```, if ```(a, b) == (b, a)``` in E, then (V, E) is called ```undirected graph```.
    (a, b is element of V)
![dddd](https://lh3.googleusercontent.com/proxy/5iXVoiP-9cz1tP1t_OURnVwysMPKTiKe29Bvalze12a4Y14MUpr6F_4SwA-0C07wWl544_lemDlJbKjhMH8OQP1amxKqIQe7mRHcv4GRVyko-pcT3RYbMY4V-rwtbR6wrNzrrrj2GrUHnNX56mwfG0TEALxbFOEBE76swLWZ4fk)
* > ### Tree

        An undirected graph which is acyclic and connected
* > #### Binary tree
        1. rooted tree
        2. Parents nods can have at most 2 child node.
![dd](http://www.cs.cmu.edu/~adamchik/15-121/lectures/Trees/pix/full_complete.bmp)

# Heap Data Structure
     Array object that can be viewed as a nearly complete binary tree.
    * Each element of arrays corresponds to binary tree's elements.
    * Min-heap: Child node >= Parents node 
    * Max-heap: Child node =< Parents node
![dd](https://www.tutorialspoint.com/data_structures_algorithms/images/max_heap_example.jpg)
```Max-heap```
```
The root element is A[0]

int PARENT(int index){
    return (i -1) / 2;
}
int LEFT(int index){
    return 2 * i + 1;
}
int RIGHT(int index){
    return 2 * i + 2;
}

```
```
Top-Down Max Heapify operation

void Heapify(Heap heap, int index) { //Top to Down 
    int leftIndex = 2 * index + 1;
    int rightIndex = 2 * index + 2;
    int largest = index;
    if (leftIndex <= (heap->size) - 1 &&
        heap->arr[leftIndex] > heap->arr[index]) {
        largest = leftIndex;
    } // compare left node
    if (rightIndex <= (heap->size) - 1 &&
        heap->arr[rightIndex] > heap->arr[largest]) {
        largest = rightIndex;
    }// compare right node
    if (largest != index) {
        swap(&heap->arr[index], &heap->arr[largest]); // swap
        Heapify(heap, largest);   // reculsive action, untile last level 
    }
}
```
The complexity of one heapify operation is ```O(lg n)``` 
It is because the hight of heap is ```lg n```, if the size of heap is ```n```and there are ```N``` times of ```swap``` operation.(```N = the hight of heap```)
 
    