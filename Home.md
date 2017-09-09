/**
* LFU 核心代码
* @author Renlong Zhang
* @language Java
* @Reason 1. 算法是编程中很重要的一部分
*         2. 通过这一小段代码展示我的coding style
*         3. cache在很多系统中有着很重要的作用，LFU是基础且很重要的一种 cache strategy
*
*/

public class LFUCache {
    // @param capacity, an integer
    public LFUCache(int capacity) {
        this.capacity = capacity;
        map = new HashMap<>();

        head = new Node(-1, -1, 0);
        tail = new Node(-1, -1, Integer.MAX_VALUE);

        head.next = tail;
        tail.pre = head;
    }

    // @param key, an integer
    // @param value, an integer
    // @return nothing
    public void set(int key, int value) {
        if (!map.containsKey(key)) {
            Node node = new Node(key, value, 1);
            map.put(key, node);

            if (capacity > 0) {
                capacity--;
            } else {
                map.remove(head.next.key);
                deleteNode(head.next);
            }

            insert(node);
        } else {
            Node node = map.get(key);
            node.val = value;
            node.freq++;

            deleteNode(node);
            insert(node);
        }
    }

    // @param value, an integer
    // @return integer
    public int get(int key) {
        if (!map.containsKey(key)) {
            return -1;
        } else {
            Node node = map.get(key);
            node.freq++;

            deleteNode(node);
            insert(node);

            return node.val;
        }
    }
    
   /**
   * Delete a node to the linked hashmap.
   */
    private void deleteNode(Node node) {
        node.pre.next = node.next;
        node.next.pre = node.pre;
    }
    
   /**
   * Insert a node to the linked hashmap.
   */
    private void insert(Node node) {
        Node temp = tail;
        while (temp.freq > node.freq) {
            temp = temp.pre;
        }

        node.pre = temp;
        node.next = temp.next;
        temp.next = node;
        node.next.pre = node;
    }
    
    private int capacity;
    private Map<Integer, Node> map;
    private Node head, tail;
    
   /**
   * This class represent a storing node.
   */
    private class Node {
        int key, val, freq;
        Node pre, next;
        
        Node(int key, int val, int freq) {
            this.key = key;
            this.val = val;
            this.freq = freq;
            pre = next = null;
        }
    }
}